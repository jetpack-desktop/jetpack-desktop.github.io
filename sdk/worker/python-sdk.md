---
url: https://jetpack-desktop.github.io/sdk/worker/python-sdk.md
description: >-
  Zero-dependency Python Worker SDK (jetpack_sdk), memoryview zero-copy framing,
  optional @opcode contract decorators, and hermetic uv GPU wheel provisioning.
---

# Python Worker SDK (`jetpack_sdk`) & GPU Wheels

JetPack provides a lightweight, zero-dependency Python SDK (`sdks/python/jetpack_sdk`, published as `jetpack-sdk` on PyPI) for building sandboxed AI, tensor, and media workers, paired with a hermetic `uv` + `python-build-standalone` provisioner inside `jetpack-daemon`.

## Installation

Install `jetpack-sdk` from PyPI for local worker development, testing, or `uv` lockfile generation:

```bash
# Using uv (recommended)
uv add jetpack-sdk

# Or using pip (zero mandatory runtime dependencies)
pip install jetpack-sdk

# Optional C-extension MsgPack acceleration
# Or upgrade an existing JetPack project (pyproject.toml, app.toml [python_env], scripts, and codegen):
jetpack update .
```

* **Zero Mandatory Dependencies**: `jetpack-sdk` works out-of-the-box with zero third-party packages using its built-in pure-Python MsgPack codec (`sdks/python/jetpack_sdk/framing.py`). Installing the optional `msgpack` extra accelerates large header encoding/decoding when desired.
* **Offline Daemon Embedding**: When `jetpack-daemon` provisions `[python_env]` inside an end-user sandbox (`crates/jetpack-daemon/src/python.rs`), it automatically materializes the embedded `jetpack-sdk` wheel/module into `<app_dir>/.venv` offline without requiring PyPI network access.
* **In-Place SDK Upgrades (`jetpack update`)**: Run `jetpack update .` (or `npm run sdk:update`) inside any scaffolded or existing project directory to upgrade `jetpack-sdk` in `pyproject.toml` and `app.toml` `[python_env].requirements`, refresh AI rules/skills, regenerate `jetpack-env.d.ts`, and sync dependencies (`uv sync` / `pip`).

## 1. Connecting via `JetPackClient`

When `jetpack-daemon` launches your worker inside its OS sandbox, it sets `JETPACK_IPC_ENDPOINT` to the job's Unix Domain Socket (`ipc.sock`) or Windows Named Pipe (`\\.\pipe\jetpack-worker-<job_id>`).

```python
from jetpack_sdk import FrameHeader, HybridFrame, JetPackClient

with JetPackClient() as client:
    while True:
        frame = client.read_frame()
        if frame is None:
            break  # Daemon closed IPC channel; exit cleanly

        header = frame.header
        if header.opcode == "compute.echo":
            # Reply preserving channel_id and correlation_id
            client.send_frame(
                opcode="compute.echo.ok",
                payload=frame.payload,
                channel_id=header.channel_id,
                correlation_id=header.correlation_id,
            )
```

### `JetPackClient` API (`sdks/python/jetpack_sdk/client.py`)

* `JetPackClient(endpoint: Optional[str] = None)`: Connects to `endpoint` or reads `JETPACK_IPC_ENDPOINT`. Supports context manager (`with JetPackClient() as client:`).
* `read_frame(timeout: Optional[float] = None) -> Optional[HybridFrame]`: Reads the next `[4B frame_len] + [4B header_len] + [MsgPack Header] + [Raw Payload]` frame; returns `None` on EOF.
* `send(frame: HybridFrame) -> None`: Serializes and writes a `HybridFrame`.
* `send_frame(opcode, payload=b"", channel_id=0, correlation_id=None, target_worker=None) -> None`: Convenience wrapper constructing `FrameHeader` + `HybridFrame`.
* `app_home -> Path`: Property returning the app's persistent isolated private data directory from `JETPACK_APP_HOME` (`<appdata_root>/<app_id>`), pre-mounted read-write on launch without any `rfd` prompt (raises `RuntimeError` if unset or empty).
* `language -> str`: Read-only property reading `JETPACK_LANG` (injected by `jetpack-daemon` from the user's Control Center language setting, overriding static manifest `execution.env`), normalized to its lowercase ASCII primary BCP-47 subtag (`"uk-UA"` → `"uk"`) with deterministic `"en"` fallback for unset or malformed values.
* `proxy_endpoint -> Optional[str]`: Property returning `JETPACK_PROXY_ENDPOINT` / `HTTP_PROXY` / `ALL_PROXY` when outbound network rules are granted.
* `@opcode(name, *, request=None, response=None, binary=False, stream=False)` (or `@client.opcode(...)`) and `get_opcode_metadata(fn)`: Optional zero-dependency decorator (`sdks/python/jetpack_sdk/decorators.py`) attaching `__jetpack_opcode__` metadata inspected by `jetpack codegen` to generate `JetPackOpcodeMap` TypeScript contracts.

## 2. Zero-Copy `memoryview` Buffer Processing

Avoid intermediate `bytes` copies or JSON encoding when processing tensors, audio chunks, or image frames. Wrap `frame.payload` directly in Python's `memoryview`:

```python
import array
import struct
from jetpack_sdk import JetPackClient


def handle_tensor_op(client: JetPackClient, frame) -> None:
    # Zero-copy view over the binary payload bytes
    mv = memoryview(frame.payload)

    # Example binary layout: [uint32 count][float32 * count]
    (count,) = struct.unpack_from("<I", mv, 0)
    floats_view = mv[4 : 4 + count * 4].cast("f")

    # Process in-place into an array/tensor buffer without string conversion
    scaled = array.array("f", (x * 2.0 for x in floats_view))
    out_bytes = memoryview(scaled).tobytes()

    client.send_frame(
        opcode="compute.tensor_result",
        payload=out_bytes,
        channel_id=frame.header.channel_id,
        correlation_id=frame.header.correlation_id,
    )
```

For NumPy or PyTorch workflows, `torch.frombuffer(memoryview(frame.payload), dtype=torch.float32)` maps directly onto the incoming frame buffer with zero copying on CPU before transferring to CUDA or MPS.

## 3. Hermetic `uv` Provisioning & Automatic GPU Wheel Selection

When an `app.toml` declares `[python_env]`, `jetpack-daemon` (`crates/jetpack-daemon/src/python.rs`) provisions `<app_dir>/.venv` **without ever touching host Python** (`/usr/bin/python3`, Homebrew, Conda, or Windows Registry Python):

* `env_clear()` strips inherited `PYTHONPATH`, `PYTHONHOME`, `VIRTUAL_ENV`, and `CONDA_PREFIX`.
* `UV_NO_CONFIG=1` and `UV_PYTHON_PREFERENCE=only-managed` restrict `uv` strictly to `<root>/runtimes/uv/` and `<root>/runtimes/python/` (`python-build-standalone`).
* `UV_CACHE_DIR=<root>/cache/uv` (mode `0700`) shares downloaded wheels across all apps using `UV_LINK_MODE=clone` (macOS APFS) or `UV_LINK_MODE=hardlink` (Linux/Windows).
* If `[python_env].uv_lock_sha256` is specified, `<app_dir>/uv.lock` is SHA-256 verified before invoking `uv --locked`.
* While bootstrapping portable `uv` via HTTP, `PythonProvisioner` inspects `reqwest::Response::content_length()` to stream byte-level `uv_bootstrap` progress (`downloaded_bytes`, `total_bytes`, `percent`) and emits `python_standalone` and `uv_sync` stage updates over `app.pull.progress` and `app.launch.progress`.
* Upon completion, `<app_dir>/.venv/.jetpack-provisioned.json` is written so subsequent launches skip redundant provisioning (**Fast Replay**). `PythonProvisioner` and `WindowsSandboxRunner` also embed and self-repair `jetpack_proxy_bridge.py` + `jetpack_proxy_bootstrap.pth` in `.venv` and existing standalone `site-packages` so proxy tunneling and Windows `AppContainer` `os.mkdir(..., 0o700)` / `tempfile.TemporaryDirectory()` DACL inheritance work transparently without touching worker code.

### Hardware-Aware Backend Resolution (`PythonComputeBackend`)

Combining `HardwareProfile` (`hardware-discovery` with discrete-first ranking and DXGI dedicated VRAM / NVML NVSMI fallback), `[hardware].accelerators`, and `[permissions].gpu_access`, the daemon evaluates every adapter in `HardwareProfile.gpus` and deterministically selects the highest-priority compatible discrete GPU (`!is_unified_memory`, `cuda` > `mps` > `rocm` > `cpu`, breaking ties by VRAM descending) rather than inspecting only `gpus[0]`:

| Host Hardware & Manifest | Selected Backend | Default PyTorch Wheel Index (or `[python_env.backend_indexes]`) |
| :--- | :--- | :--- |
| NVIDIA GPU (`NVML` / PCI `0x10DE`) + `"cuda"` + `gpu_access = true` | `cuda` | Auto-matched by host NVIDIA driver (`cu132` R595+, `cu130` R580–R594, `cu128` R570–R579, `cu126` R560–R569, `cu124` R528–R559, `cu118` `<R528`) with `--torch-backend=<variant>` and `--index-strategy unsafe-best-match` |
| Apple Silicon (`Metal`) + `"metal"` / `"mps"` / `"mlx"` + `gpu_access = true` | `mps` | Standard PyPI native `darwin/arm64` wheels |
| AMD GPU + `"rocm"` + `gpu_access = true` | `rocm` | `https://download.pytorch.org/whl/rocm6.1` (`--torch-backend=rocm6.1`, `--index-strategy unsafe-best-match`) |
| No matching GPU or `gpu_access = false` | `cpu` | `https://download.pytorch.org/whl/cpu` |

Key provisioning guarantees in `crates/jetpack-daemon/src/python.rs`:

* **Driver-Aware CUDA Selection, Downgrade & Live Probe Cascading**: Leave `[python_env.backend_indexes].cuda` unset unless you have a private mirror — JetPack automatically parses NVML, Vulkan, and Windows WDDM (`32.0.15.xxxx`) driver strings to pick the highest natively supported PyTorch CUDA index (`cu132` → `cu130` → `cu128` → `cu126` → `cu124` → `cu121` → `cu118`). Even if an app manifest explicitly pins an official `https://download.pytorch.org/whl/cu*` index newer than the host NVIDIA driver (for example `cu132` on driver `555.85`), JetPack automatically downgrades to the driver-compatible index (`cu124` first, with `cu126` fallback). `uv pip install` passes `--torch-backend=<variant>` so PyPI releases newer than a driver-compatible index (such as PyPI CPU-only `torch==2.15.0` vs `cu124` `torch==2.6.0+cu124`) never hijack CUDA resolution. After installation, `RealUvCommandRunner::verify_cuda_runtime` executes a live `torch.cuda.is_available()` + `torch.zeros(1, device="cuda")` probe inside `.venv` and automatically cascades to the next compatible CUDA wheel index if resolution or driver initialization fails.
* **Cross-Platform `uv.lock` CPU Remediation**: After verifying `uv_lock_sha256` and running `uv sync --locked`, if `compute_backend` is `cuda` or `rocm` on `windows/amd64` or `linux/amd64` and `uv.lock` pinned PyPI/CPU-only `torch`/`torchvision`/`torchaudio` wheels (`files.pythonhosted.org`, `pypi.org`, or `whl/cpu`), `PythonProvisioner` logs a warning and automatically runs a targeted `uv pip install --reinstall-package` against the active GPU index (`--torch-backend=<variant>`, `--index-strategy unsafe-best-match`), automatically retrying unpinned PyTorch versions if the locked version is unavailable on the driver-compatible CUDA index.
* **Post-Provisioning `.dist-info` Verification & Cache Upgrade**: Before writing `.jetpack-provisioned.json` (recording both `requested_gpu_wheel_index` and the succeeded `gpu_wheel_index`) and on cache hits, `PythonProvisioner` verifies `site-packages/torch-*.dist-info/METADATA` (and CUDA shared libraries) so CPU-only `torch` fails loudly instead of silently writing a `cuda` receipt. Prior `cpu` receipts, legacy receipts, or receipts targeting an incompatible CUDA wheel index are automatically invalidated and re-provisioned.
* **Injected GPU Environment Variables**: When `gpu_access = true`, `sandbox::inject_job_env` injects `JETPACK_COMPUTE_BACKEND`, `JETPACK_GPU_NAME`, `JETPACK_GPU_VENDOR`, `JETPACK_GPU_VRAM_MB`, `JETPACK_GPU_IS_DISCRETE`, and for CUDA defaults `CUDA_DEVICE_ORDER=PCI_BUS_ID` plus `CUDA_CACHE_PATH=<workspace>/.nv/ComputeCache`. When `gpu_access = false`, the sandbox strips all `JETPACK_GPU_*` variables and forces `JETPACK_COMPUTE_BACKEND=cpu` + `CUDA_VISIBLE_DEVICES=""`.

Prefer letting JetPack resolve `[python_env.backend_indexes]` automatically from host hardware; only set explicit overrides for private PyTorch mirrors or strict legacy ceilings:

```toml
[python_env]
python_version = "3.12"
requirements = ["jetpack-sdk", "torch>=2.4.0"]
uv_lock_sha256 = "428843fd0e0da23463920ba9aa0191a39f32a47b02e97a936c974ba996b4b98f"
isolated = true

# Optional: omit `backend_indexes` so JetPack picks driver-compatible CUDA/ROCm/CPU indexes automatically.
# Note: official download.pytorch.org/whl/cu* overrides newer than the host NVIDIA driver are auto-downgraded.
# [python_env.backend_indexes]
# rocm = "https://download.pytorch.org/whl/rocm6.1"
# cpu = "https://download.pytorch.org/whl/cpu"
```
