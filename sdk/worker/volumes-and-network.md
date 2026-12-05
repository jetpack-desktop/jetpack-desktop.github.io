---
url: https://jetpack-desktop.github.io/sdk/worker/volumes-and-network.md
description: >-
  User-directed host folder mounting via rfd and host-enforced outbound
  allowlist proxying via JETPACK_PROXY_ENDPOINT.
---

# Volumes & Userspace Networking

Sandboxed workers start with zero access to user files and zero direct access to the host network stack. JetPack provides two explicit, auditable mechanisms when a worker needs user folders or outbound APIs.

## 1. User-Directed Host Folders (`[volumes.<name>]`)

Never hardcode or request absolute host filesystem paths in `app.toml` or from browser JavaScript. Instead, declare logical volume names and access modes in `app.toml`:

```toml
[volumes.media_input]
mode = "read-only"

[volumes.media_output]
mode = "read-write"
```

### How Resolution & Persistence Work

1. **Native OS Picker (`rfd`)**: On first launch (`app.launch`), `jetpack-daemon` prompts the human user via the native OS folder picker (`Finder` / `Explorer` / `GTK Portal`) for each unconfigured volume. If the user cancels, launch aborts with `JetPackError::VolumeNotAuthorized`.
2. **Encrypted Store Caching (`ChaCha20-Poly1305`)**: Selected folders are persisted in `paired_clients.db` (`authorized_volumes(app_id, volume_name, access_mode, host_path, updated_at)`). Subsequent launches reuse the stored directory without re-prompting unless the folder was deleted/moved or the user/client requests a reset (`reset_volumes: true` or `"app.volumes.reset"`).
3. **Browser Privacy (`AppInfo`)**: The browser only receives `{ volume_name, folder_name, is_configured }` (e.g., `folder_name: "Clips"`). Full host paths are **never** sent over WebSockets.
4. **Zero Client Trust**: Any absolute host path passed by an untrusted browser in `AppLaunchRequest` is ignored/rejected.

### Accessing Mounted Volumes in Python Workers

Inside the sandbox, `jetpack-daemon` injects one environment variable per volume using the pattern `JETPACK_VOL_<UPPERCASE_NAME>`:

```python
import os
from pathlib import Path

input_dir = Path(os.environ["JETPACK_VOL_MEDIA_INPUT"])
output_dir = Path(os.environ["JETPACK_VOL_MEDIA_OUTPUT"])

# Read-only mount: reading succeeds; writing raises PermissionError / EPERM
files = sorted(p.name for p in input_dir.iterdir() if p.is_file())

# Read-write mount: writing processed artifacts succeeds
out_file = output_dir / "processed.mp4"
```

> **Note:** Volumes declared with `mode = "read-only"` are enforced as read-only by the OS kernel sandbox (`AppContainer` NTFS DACL, `Seatbelt`, or `bwrap --ro-bind` + `Landlock`), even if your user account owns the folder.

## 2. Outbound Networking via Userspace Proxy

Because workers run without direct network interfaces (`CLONE_NEWNET` on Linux, `(deny default)` on macOS, restricted capabilities on Windows), declare required remote endpoints in `[permissions].network_allowlist`:

```toml
[permissions]
model_cache = true
network_allowlist = [
  "preset:huggingface",
  # Expands to:
  # "huggingface.co:443", "*.huggingface.co:443", "hf.co:443", "*.hf.co:443", "*.xethub.hf.co:443"
]
```

### Using the Proxy in Python Workers

`jetpack-daemon` automatically injects `JETPACK_PROXY_ENDPOINT`, `HTTP_PROXY`, `HTTPS_PROXY`, `ALL_PROXY`, and `JETPACK_PROXY_TCP_TARGET` inside the sandboxed process environment, along with `JETPACK_PROXY_PIPE` (`\\.\pipe\jetpack-proxy-<job_id>` on Windows `AppContainer`) and `JETPACK_PROXY_UDS` (`<workspace>/proxy.sock` on Linux `bwrap --unshare-net`). On Windows and Linux, `PythonProvisioner` and `WindowsSandboxRunner` embed and self-repair the zero-dependency `jetpack_proxy_bridge.py` + `jetpack_proxy_bootstrap.pth` bootstrap inside `.venv` and existing standalone `site-packages` directories, and automatically default `HF_HUB_DISABLE_XET=1` and `HF_HUB_ENABLE_HF_TRANSFER=0` whenever the Named Pipe or UDS proxy bridge is active so compiled Rust HuggingFace extensions (`hf_xet`, `hf_transfer`) that bypass Python socket hooks fall back cleanly to Python HTTPS streaming. Standard libraries (`urllib`, `requests`, `httpx`, `pooch`, `rembg`, `huggingface_hub`) continue using standard `HTTP_PROXY` / `HTTPS_PROXY` URLs while all proxy sockets transparently traverse the sandbox Named Pipe or Unix Domain Socket. `jetpack_sdk.JetPackClient` also exposes `client.proxy_endpoint`:

```python
import urllib.request
from jetpack_sdk import JetPackClient

with JetPackClient() as client:
    proxy_url = client.proxy_endpoint
    if proxy_url:
        handler = urllib.request.ProxyHandler({
            "http": proxy_url,
            "https": proxy_url,
        })
        opener = urllib.request.build_opener(handler)
        with opener.open("https://huggingface.co/api/models") as resp:
            data = resp.read()
```

### Streaming Downloads, Redirect Chains, and Blocked-Host Diagnostics

* **Zero-buffering multi-GB streaming**: `UserspaceProxy` enforces a `30s` upstream connect timeout without capping active transfer duration, streams tunnels with fixed `256 KiB` directional buffers (`tokio::io::copy_bidirectional_with_sizes` paired with `256 KiB` Named Pipe kernel and Python `MemoryBIO` read buffers), and refreshes worker idle-activity heartbeats during active transfers so multi-gigabyte model downloads (Whisper, Flux, Stable Diffusion, RMBG, TTS) complete at full speed without tripping the idle reaper.
* **Redirect-chain protection**: Supports HTTP headers up to `64 KiB` (accommodating long presigned S3/LFS CDN redirect URLs and returning `431 Request Header Fields Too Large` on overflow) and enforces `Connection: close` on plain HTTP forwarding so every hop re-validates `network_allowlist`. Remember to include redirect CDN hosts (for example `"github.com:443"` alongside `"*.githubusercontent.com:443"` for GitHub release downloads).
* **Actionable diagnostics**: Requests to any `host:port` not matching `network_allowlist` (or targeting loopback daemon ports) are blocked immediately with `403 Forbidden`, include an `X-Jetpack-Blocked-Target: <host>:<port>` response header, and emit a `WARN` event in `<root>/logs/daemon.log` and the Developer Mode live terminal showing the exact domain/wildcard or `"preset:huggingface"` rule to add in `app.toml`. On Windows `AppContainer`, `worker.log` live tailing also flushes carriage-return (`\r`) lines immediately so `tqdm` download progress bars remain visible in real time.

## 3. Persistent AI Model Cache (`permissions.model_cache`)

Because per-job workspaces (`<root>/workspaces/job_<id>`) are ephemeral and app bundles (`<root>/apps/<app-id>/<version>`) are read-only and replaced on updates, heavy AI workers should opt into the shared persistent model cache in `app.toml`:

```toml
[permissions]
model_cache = true
network_allowlist = ["preset:huggingface"]
```

When `model_cache = true`:

* `jetpack-daemon` prepares `<root>/cache/models` (with `0o700` permissions on Unix) plus `huggingface/` and `torch/` subdirectories and mounts `<root>/cache/models` **read-write** into the OS sandbox (Seatbelt, AppContainer NTFS ACL, or `bwrap` + Landlock).
* The worker environment receives `JETPACK_MODEL_CACHE_DIR=<root>/cache/models`, `HF_HOME=<root>/cache/models/huggingface`, and `TORCH_HOME=<root>/cache/models/torch`. On Windows `AppContainer`, `jetpack_proxy_bootstrap.pth` automatically preserves parent NTFS DACL inheritance during `tempfile.TemporaryDirectory()` and `os.mkdir(..., 0o700)` calls (such as `huggingface_hub` symlink checks) inside cache and workspace folders.
* When `model_cache = false` (the default), `<root>/cache/models` remains inaccessible under the sandbox default-deny policy and these variables are not injected.

## 4. Isolated Persistent App Home (`JETPACK_APP_HOME` / `APP_HOME`)

Every installed application automatically receives its own private, persistent read-write data directory at `<appdata_root>/<app_id>` (`<root>/appdata/<app_id>` by default, `0o700` on Unix) without requiring any `[volumes.<name>]` declaration or native folder-picker prompt:

* **Provisioned automatically**: Created during installation (`app.pull`, `install-local`, core app seeding) and verified before every worker launch.
* **Per-app kernel isolation**: Each worker's OS sandbox grants read/write access only to its own `<appdata_root>/<app_id>` folder while keeping sibling `<appdata_root>/<other_app_id>` directories and `<appdata_root>` listings inaccessible.
* **Worker environment & Python SDK**: Inside the sandbox, `jetpack-daemon` unconditionally sets both `JETPACK_APP_HOME` and `APP_HOME` to `<appdata_root>/<app_id>`. In Python workers, `client.app_home` returns a `pathlib.Path` pointing directly to this directory:

```python
from jetpack_sdk import JetPackClient

with JetPackClient() as client:
    db_path = client.app_home / "state.sqlite3"
    db_path.parent.mkdir(parents=True, exist_ok=True)
```

* **User-configurable root folder**: Users can relocate `<appdata_root>` anytime under **My Hardware & Security -> App Data Folder** in Control Center (**"Choose Folder..."** invokes the daemon's main-thread native `rfd` picker; **"Reset to Default"** restores `<root>/appdata`). Uninstalling the JetPack daemon only removes internal JetPack state and leaves custom external `appdata_dir` folders untouched.
