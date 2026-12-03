---
url: https://jetpack-desktop.github.io/security/signed-catalog.md
description: >-
  Ed25519 SignedAppCatalog verification, SHA-256 OCI CAS digest enforcement, and
  local dev anti-spoofing guarantees.
---

# Signed Catalog & Anti-Spoofing

JetPack enforces a hard security boundary between **Verified App Store Catalog** applications and **Local Unverified Developer** applications (`crates/jetpack-daemon/src/catalog.rs`).

## 1. Embedded Platform Root Key (`CATALOG_VERIFY_PUBKEY`) — Key-Only Binary

`jetpack-daemon` compiles in **only** the platform's immutable 32-byte `Ed25519` verifying public key (`CATALOG_VERIFY_PUBKEY`). No signed catalog payload is embedded or hardcoded inside the daemon binary.

* Outside `#[cfg(test)]`, `CATALOG_VERIFY_PUBKEY` is strictly immutable and cannot be overridden by `daemon.toml`, environment variables, or WebSocket control-plane opcodes.
* Before trusting any catalog entry (remote or cached), `SignedAppCatalog::from_signed_json_and_verify` parses the JSON and computes deterministic canonical payload bytes (`SignedAppCatalog::canonical_payload_bytes()`): recursive sorted-key UTF-8 JSON over the parsed payload excluding `ed25519_signature`, prefixed by `SIGNED_CATALOG_DOMAIN_PREFIX`, then verifies `ed25519_signature` using `ed25519-dalek`.
* Because canonical signing operates recursively over all fields (including unknown optional metadata keys added in future catalog releases), **older JetPack binaries can verify and accept newly published catalog releases** from `jetpack-desktop/releases` without requiring a JetPack binary rebuild.
* Any tampering with `oci_reference`, `manifest_sha256`, `versions` (`CatalogAppVersionEntry`), `allowed_origins`, `launch_url`, `poster_url`, `coming_soon`, `version`, `min_vram_mb`, `install_size_bytes`, `platform_install_sizes`, `install_size_approximate`, or `models` (`CatalogModelEntry`)—or a signature produced by an untrusted keypair—fails immediately with `JetPackError::CatalogSignatureInvalid`.
* Every `CatalogAppEntry.versions` entry must have a valid non-empty semantic `version`, `oci_reference`, and 64-hex `sha256:` `manifest_sha256`, with zero duplicate versions or digests within the same `app_id`. Optional `poster_url` values must use `'self'`-relative paths (`/posters/...` without `..` or `//`) or `https://` URLs without userinfo, and `models[*].source` (when present) must be an `https://` URL (or loopback `http://`).
* When an authenticated client sends `"catalog.estimate_sizes"` (`OPCODE_CATALOG_ESTIMATE_SIZES`), `jetpack-daemon` resolves the host `TargetPlatform` (`windows/amd64`, `darwin/arm64`, `linux/amd64`), checks cached CAS blobs, shared runtimes, `uv`, and Python artifacts, falls back cleanly to signed `platform_install_sizes` / `install_size_bytes` baselines if offline, and reports remaining initial install download size separately from lazy runtime AI model footprints (`models_total_bytes`).

## 2. Startup Sync, Remote Catalog Refresh & Offline Cache Fallback

`DaemonConfig` (`<root>/config/daemon.toml`) configures an optional top-level `catalog_url` defaulting to `https://raw.githubusercontent.com/jetpack-desktop/releases/main/catalog.signed.json` (setting `catalog_url = ""` disables remote fetches cleanly for air-gapped setups). Non-empty URLs must use `https://` (or loopback `http://127.0.0.1` / `localhost` / `::1` for local testing). Existing `daemon.toml` files that still contain retired official default `catalog_url` values from older builds are migrated automatically to the current `DEFAULT_CATALOG_URL` on load while leaving custom URLs and `""` untouched.

Both during **non-blocking daemon startup** and whenever an authenticated client requests `"catalog.get"`:

1. **Bounded HTTPS Fetch**: The daemon asynchronously fetches `catalog.signed.json` with a strict **3-second** timeout and a 2 MiB response size cap via `reqwest` (`rustls-tls`).
2. **Signature & Anti-Rollback Check**: The remote payload must verify against `CATALOG_VERIFY_PUBKEY` and—if a valid `<root>/config/catalog.cached.json` already exists—must satisfy `remote.version >= cached.version`.
3. **Atomic Cache Persistence**: Validated catalogs are atomically written to `<root>/config/catalog.cached.json` (`0600` permissions on Unix).
4. **Transparent Fallback**: If the network is unreachable, times out, returns an error, or presents a tampered/rolled-back payload, the existing cache is **never** overwritten and the daemon transparently falls back to the last verified `<root>/config/catalog.cached.json`. On a cold offline startup where no verified cache exists yet, `"catalog.get"` returns a clean empty verified catalog (`version = 0`, `apps = []`) without failing.

## 3. Verified Network Pulls, `coming_soon` & Multi-Version Digest Pinning

When an authenticated client invokes `"app.pull"`:

1. **Catalog-Only Network Pulls**: The daemon resolves `app_id` or `oci_reference` exclusively against the active verified `SignedAppCatalog` (supporting both the promoted top-level entry and historical `CatalogAppEntry.versions` releases). Any request targeting an unlisted image returns `"app.error"` with code `UNVERIFIED_APP_BLOCKED` without contacting any remote registry.
2. **`coming_soon` Availability Enforcement**: Announced future catalog entries marked `coming_soon: true` (rendered in the Control Center Store with a non-interactive **Coming Soon** badge) are rejected on `"app.pull"` with `PROVISIONING_FAILED` before contacting any OCI registry.
3. **No Browser Privilege Escalation**: Even if `"settings.set"` toggles `developer_mode = true`, browser WebSocket sessions are **never** permitted to pull unverified OCI references from the network.
4. **Immutable Digest & Reference Pinning**: Client-supplied registry URLs, tags, or digest overrides are ignored. The daemon pulls strictly from the verified `oci_reference` and verifies that the resolved OCI manifest digest matches the pinned verified `manifest_sha256`.
5. **Inner Manifest App ID Verification**: After unpacking the OCI layer (with Tar-Slip path traversal checks), the daemon verifies that `app.toml`'s `[package].id` matches `CatalogAppEntry.app_id`. Mismatches are rejected with `APP_SPOOFING_DETECTED` or `PROVISIONING_FAILED` before materializing into `<root>/apps/`.

## 4. Multi-Version Provenance & Anti-Spoofing (`Verified`, `Update vX.Y.Z`, `Unverified`)

Every `CatalogAppEntry` carries a `versions` array preserving the SHA-256 `manifest_sha256` digests and `oci_reference` strings of previous verified releases:

* **Backwards-Compatible Offline Verification**: `is_app_verified_against_catalog` checks `(prov.oci_reference, prov.manifest_sha256)` in `.jetpack-provenance.json` against both the latest top-level entry **and** every historical entry in `entry.versions`. Publishing `v0.2.1` never invalidates or forces updates upon users already running verified `v0.2.0` or `v0.1.0`—even completely offline via `<root>/config/catalog.cached.json`.
* **1-Click Dashboard Updates**: When an installed app is verified (`is_verified = true`) and a newer non-`coming_soon` version is present in the active catalog, Control Center **My Apps & Activity** replaces the static `Verified` header badge with a clickable **`Update vX.Y.Z`** button (`.btn-app-update-badge`) that cleanly stops a `Running` worker if needed and pulls the update in one click.
* **Strict `Unverified` Boundary**: Custom workers installed via CLI (`jetpack-daemon --install-local-app <dir>`, blocked from colliding with official `SignedAppCatalog` `app_id`s via `APP_SPOOFING_DETECTED`) or folders with unlisted/tampered digests evaluate to `is_verified = false` and render the **`Unverified`** badge.

## 5. Per-Application WebSocket `Origin` Authorization

Having a paired WebSocket session does **not** grant a web origin access to every installed worker on the user's machine. Before `"app.launch"` or forwarding any `HybridFrame` with `target_worker` set, `jetpack-daemon` checks:

| App Provenance | Authorized WebSocket `Origin`s | Unauthorized Result |
| :--- | :--- | :--- |
| **Verified Catalog App** (`is_verified = true`) | Normalized origins listed in `CatalogAppEntry.allowed_origins` **OR** the embedded Control Center origin (`http://127.0.0.1:<port>`) | Rejected with `"app.error"` code `ORIGIN_NOT_AUTHORIZED_FOR_APP` |
| **Local Developer App** (`is_verified = false`) | Loopback HTTP origins only (`http://127.0.0.1[:port]`, `http://localhost[:port]`) | Rejected with `"app.error"` code `ORIGIN_NOT_AUTHORIZED_FOR_APP` |

Remote paired origins (e.g. `https://app.example.com`) can never launch or send IPC frames to unverified local-dev workers, nor can one catalog app's origin invoke another catalog app's worker unless explicitly authorized in `allowed_origins`.
