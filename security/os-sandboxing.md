---
url: https://jetpack-desktop.github.io/security/os-sandboxing.md
description: >-
  OS-native kernel sandboxing matrix across Windows AppContainer, macOS
  Seatbelt, and Linux Bubblewrap + Landlock with userspace network proxy.
---

# OS Kernel Sandboxing & Network Isolation

JetPack runs native host processes without virtual machines by confining every primary worker (`[execution]`) and companion service (`[services.<name>]`) inside an operating-system kernel sandbox. If no sandbox implementation exists for the host OS, worker launch fails with `JetPackError::SandboxError` before any process is spawned.

## Cross-Platform Kernel Sandbox Matrix

| Security Dimension | Windows (`windows/amd64`) | macOS (`darwin/arm64`) | Linux (`linux/amd64`) |
| :--- | :--- | :--- | :--- |
| **Kernel Mechanism** | **AppContainer** (`CreateAppContainerProfile`) + **Low Integrity SID** | **Apple Seatbelt** (`sandbox_init` with inline SBPL `(deny default)`) | Unprivileged **Bubblewrap (`bwrap`)** namespaces + **Landlock LSM** (`SYS_LANDLOCK_RESTRICT_SELF` via `sandbox-landlock-exec`) |
| **Process Tree Cleanup** | Win32 **Job Object** with `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE` | Process group `killpg` (`SIGKILL` after grace period) | Namespace / PID isolation + `killpg` cleanup |
| **Job Workspace Access** | Explicit NTFS DACL (`SetNamedSecurityInfoW`) granting Read/Write/Delete (`DELETE` + `FILE_DELETE_CHILD`) on `<root>/workspaces/job_<id>` | SBPL `file-read*` + `file-write*` limited to `<root>/workspaces/job_<id>` | `--bind` + Landlock RW rule on `<root>/workspaces/job_<id>` |
| **Isolated App Home** (`JETPACK_APP_HOME`) | Explicit NTFS DACL Read/Write/Delete scoped strictly to `<appdata_root>/<app_id>` (siblings denied) | SBPL `file-read*` + `file-write*` scoped strictly to `<appdata_root>/<app_id>` (`0o700`; siblings denied) | `--bind` + Landlock RW rule scoped strictly to `<appdata_root>/<app_id>` (`0o700`; siblings denied) |
| **Shared Runtimes Access** | Explicit NTFS DACL Read-Only on `<root>/runtimes/` | SBPL `file-read*` on `<root>/runtimes/` + system libs (`/System`, `/usr/lib`, `dyld`) | `--ro-bind` + Landlock RO rule on `<root>/runtimes/` |
| **Persistent Model Cache** (`permissions.model_cache = true`) | Explicit NTFS DACL Read/Write/Delete on `<root>/cache/models` (`SUB_CONTAINERS_AND_OBJECTS_INHERIT`) | SBPL `file-read*` + `file-write*` on `<root>/cache/models` (`0o700`) | `--bind` + Landlock RW rule on `<root>/cache/models` (`0o700`) |
| **User Files (`~/Documents`, etc.)** | **Denied by default** (Low Integrity AppContainer lacks user profile ACLs) | **Denied by default** (`EPERM` / `Operation not permitted`) | **Denied by default** (`pivot_root` + Landlock LSM) |
| **Direct Host Network** | **Denied by default** (no internetClient capability granted to AppContainer) | **Denied by default** (`(deny default)` blocks outbound sockets & Mach services) | **Denied by default** (`CLONE_NEWNET` creates isolated loopback-only netns) |
| **GPU Acceleration Gate** (`permissions.gpu_access = true`) | DirectML / CUDA device access permitted inside sandbox | Conditional `iokit-open` for Metal (`AGXDeviceUserClient`) and Apple Neural Engine / CoreML (`H11ANEInDirectPathClient`, `AppleNeuralEngineDeviceUserClient`), `ipc-posix-shm*`, and scoped `file-issue-extension` + CoreML-prefix `_CS_DARWIN_USER_TEMP_DIR` staging rules | Conditional `--dev-bind` for `/dev/dri` and `/dev/nvidia*` |
| **Cleanup on Exit** | Deletes per-job `AppContainer` profile + closes Job Object handle | Releases sandboxed child process & job workspace | Tears down `bwrap` mounts & kills process tree |

## Default-Deny Policy & `app.toml` Permissions

When `[permissions]` is omitted from `app.toml`, JetPack applies strict defaults:

```toml
[permissions]
filesystem_scopes = []
network_allowlist = []
gpu_access = false
model_cache = false
```

* **No absolute host paths**: Manifest validation rejects any path containing `..`, leading `/`, Windows drive prefixes, or `~` in `filesystem_scopes`.
* **No dynamic linker hijacking**: `[execution].env` and `[services.<name>].env` reject `LD_PRELOAD`, `LD_LIBRARY_PATH`, `LD_AUDIT`, `DYLD_INSERT_LIBRARIES`, `DYLD_LIBRARY_PATH`, `DYLD_FRAMEWORK_PATH`, `PYTHONINSPECT`, and `PYTHONPATH`.
* **Guaranteed VRAM/RAM reclamation**: When a user explicitly stops a worker, a WebSocket session disconnects, or `jetpack-daemon` shuts down, `WorkerLifecycleManager` sends a termination signal and forcefully reaps the entire process tree after `graceful_shutdown_secs` (`10s` default), releasing GPU VRAM immediately. Workers remain active until explicitly stopped by the user or session/daemon teardown.

## Local IPC & Userspace Network Proxy

Because sandboxed workers have **no direct access to host network interfaces**, outbound traffic is brokered exclusively by `jetpack-daemon`:

### 1. Kernel-Authenticated Local IPC

* **macOS & Linux**: Unix Domain Socket at `<root>/workspaces/job_<id>/ipc.sock` with strict `0o600` file permissions.
* **Windows**: Named Pipe `\\.\pipe\jetpack-worker-<job_id>` configured with an explicit DACL allowing only the current user SID and the job's dedicated AppContainer SID (`S-1-15-2-...`).

### 2. Userspace Network Proxy (`permissions.network_allowlist`)

`jetpack-daemon` runs an asynchronous userspace HTTP/CONNECT and SOCKS5 proxy exposed across three kernel-sandbox-compatible local transports without requiring admin privileges, `CheckNetIsolation` exemptions, or system CA installation:

1. **Cross-Platform Proxy Transports**:
   * **macOS (`Seatbelt`)**: Loopback TCP (`127.0.0.1:<port>`) via `JETPACK_PROXY_ENDPOINT` (`HTTP_PROXY` / `HTTPS_PROXY` / `ALL_PROXY`), plus Unix Domain Socket `<workspace>/proxy.sock` when available.
   * **Windows (`AppContainer`)**: Per-job Named Pipe `\\.\pipe\jetpack-proxy-<job_id>` configured with 256 KiB kernel buffers and secured with the same explicit AppContainer DACL and Low Integrity mandatory label (`S:(ML;;NW;;;LW)`) as worker IPC, exposed via `JETPACK_PROXY_PIPE` + `JETPACK_PROXY_TCP_TARGET`. Because AppContainer processes without `privateNetworkClientServer` / admin loopback exemptions time out connecting directly to `127.0.0.1:<port>`, `jetpack-daemon` automatically installs a zero-dependency Python bootstrap (`jetpack_proxy_bridge.py` + `jetpack_proxy_bootstrap.pth`) inside `.venv` and existing `python-build-standalone` `site-packages` directories that transparently routes sockets targeting `JETPACK_PROXY_TCP_TARGET` over overlapped Win32 Named Pipe I/O (256 KiB preallocated read buffers) + `ssl.MemoryBIO`.
   * **Windows `AppContainer` `tempfile` / `os.mkdir(..., 0o700)` Compatibility**: Independently of proxy configuration, CPython 3.12+ (`CVE-2024-4030`) turns `os.mkdir(..., 0o700)` on Windows into a protected `D:P(...)` DACL that omits the AppContainer SID. `WindowsSandboxRunner` sets `JETPACK_WINDOWS_SANDBOX=appcontainer` (paired with Win32 `TokenIsAppContainer` / `TokenRestrictedSids` verification in `jetpack_proxy_bridge.install_windows_sandbox_compat()`), remapping `0o700` to `0o777` exclusively inside Windows sandboxed tokens so `tempfile.TemporaryDirectory()`, `os.makedirs(..., mode=0o700)`, and `pathlib.Path.mkdir(mode=0o700)` inherit JetPack's per-job parent NTFS DACLs in `JETPACK_WORKSPACE`, `JETPACK_MODEL_CACHE_DIR`, and `JETPACK_APP_HOME`. In addition, `worker.log` live tailing flushes both `\n` and `\r` lines immediately so `tqdm` progress bars stream live into Developer Mode logs.
   * **Windows `AppContainer` Profile Isolation, CUDA Driver Prerequisites & GPU Telemetry Gating**: `WindowsSandboxRunner` redirects `USERPROFILE`, `HOME`, `LOCALAPPDATA` (`<workspace>\AppData\Local`), `APPDATA` (`<workspace>\AppData\Roaming`), and `XDG_CACHE_HOME` (`<workspace>\.cache`) inside the AppContainer-writable job workspace (preserving explicit overrides) so Direct3D/DirectML `D3DSCache`, NVIDIA `DXCache`/`ComputeCache`, and ML home caches (`~/.u2net`, `~/.triton`, `~/.torch`) avoid `WinError 5` against `C:\Users\<user>\*`. When `permissions.gpu_access = true` resolves to `cuda` (or an NVIDIA adapter), `WindowsSandboxRunner` performs a non-destructive read-only ACL preflight check (no elevation or ACL mutation) on `%SystemRoot%\System32\nvcuda.dll`, `%SystemRoot%\System32\DriverStore\FileRepository\nv*`, and `nvcuda64.dll` / `nvldumdx.dll` verifying that `ALL APPLICATION PACKAGES` (`S-1-15-2-1`) holds Read+Execute (`RX`) permissions, logging an actionable warning if a custom/modded driver installer stripped those rights. Inside every OS sandbox, `inject_job_env` propagates `JETPACK_COMPUTE_BACKEND`, `JETPACK_GPU_NAME`, `JETPACK_GPU_VENDOR`, `JETPACK_GPU_VRAM_MB`, `JETPACK_GPU_IS_DISCRETE`, `CUDA_DEVICE_ORDER=PCI_BUS_ID`, and `CUDA_CACHE_PATH=<workspace>/.nv/ComputeCache` when `gpu_access = true`, and forcibly strips spoofed `JETPACK_GPU_*` overrides while setting `JETPACK_COMPUTE_BACKEND=cpu` and `CUDA_VISIBLE_DEVICES=""` when `gpu_access = false`.
   * **macOS `Seatbelt` CoreML/ANE & Apple Framework Isolation**: `MacosSandboxRunner` isolates `HOME`, `CFFIXED_USER_HOME`, `TMPDIR`, `TEMP`, `TMP`, and `XDG_CACHE_HOME` inside `job.workspace` so Apple frameworks (`CoreFoundation`, `NSURLCache`/`NetworkStorageDB`) and Python libraries never probe `~/Library/Caches`. Because `CoreML` (`MLModel::compileModelAtURL:`, used by `onnxruntime` `CoreMLExecutionProvider`) calls `NSTemporaryDirectory()` (`confstr(_CS_DARWIN_USER_TEMP_DIR)`), `permissions.gpu_access = true` adds Apple Neural Engine IOKit user clients (`H11ANEInDirectPathClient`, `AppleNeuralEngineDeviceUserClient`), `ipc-posix-shm*`, and strictly prefix/subpath-scoped `file-issue-extension` and `_CS_DARWIN_USER_TEMP_DIR` rules (`TemporaryItems`, `onnxruntime-`, `com.apple.CoreML`, `com.apple.metal`, `com.apple.MetalPerformanceShadersGraph`, `com.apple.MTLCompilerService`, `com.apple.e5rt`, `Espresso`) while continuing to deny directory listings and unrelated host temp files.
   * **Linux (`bwrap --unshare-net`)**: Per-job Unix Domain Socket `<workspace>/proxy.sock` (`0o600`), exposed via `JETPACK_PROXY_UDS` + `JETPACK_PROXY_TCP_TARGET` so isolated network namespaces (`CLONE_NEWNET`) tunnel cleanly to `UserspaceProxy` via `AF_UNIX`.
   * **Native Downloader Fallback (`HF_HUB_DISABLE_XET` / `HF_HUB_ENABLE_HF_TRANSFER`)**: Whenever `JETPACK_PROXY_PIPE` or `JETPACK_PROXY_UDS` is active, both `jetpack-daemon` (`inject_proxy_transport_env_for_platform`) and `jetpack_proxy_bridge.install()` default `HF_HUB_DISABLE_XET=1` and `HF_HUB_ENABLE_HF_TRANSFER=0` (preserving explicit overrides) so compiled Rust HuggingFace downloaders (`hf_xet`, `hf_transfer`) that bypass Python `socket`/`ssl` hooks fall back cleanly to Python HTTPS streaming instead of stalling on unreachable loopback TCP.
2. **Allowlist & Preset Matching**: Every outbound `CONNECT`, plain HTTP, or SOCKS5 request checks the destination `host:port` against `permissions.network_allowlist` in `app.toml` (supports exact matches like `api.openai.com:443`, multi-label wildcard subdomains like `*.huggingface.co:443` / `*.xethub.hf.co:443`, bracketed IPv6 literals, and the `"preset:huggingface"` shorthand).
3. **Forbidden Rules**: Global wildcards (`*`, `*:*`, `0.0.0.0:*`), unknown `preset:*` tokens, and loopback daemon ports (`127.0.0.1:9470`) are rejected at manifest validation time (`crates/jetpack-common/src/manifest.rs`) or proxy evaluation time.
4. **Zero-Buffering Multi-GB Streaming**: Upstream `TcpStream::connect` uses a `30s` connect timeout while bidirectional tunnels stream with bounded `256 KiB` directional buffers (`copy_bidirectional_with_sizes`) and no overall transfer timeout so large AI model downloads complete uninterrupted. Request headers up to `64 KiB` are supported (`431 Request Header Fields Too Large` on overflow), and plain HTTP requests enforce `Connection: close` across hops.
5. **Blocking & Audit Logging**: Requests to unlisted domains are rejected immediately with `403 Forbidden` (including `X-Jetpack-Blocked-Target: <host>:<port>`) before opening any upstream TCP socket, and an actionable `WARN` event with exact `app.toml` allowlist suggestions is written to `daemon.log` and streamed to the Developer Mode terminal. Raw `connect()` syscalls bypassing the proxy fail at the kernel level (`ENETUNREACH`, `EPERM`, or `WSAEACCES`).
