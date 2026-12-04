---
url: https://jetpack-desktop.github.io/publishing/cli-tools.md
description: >-
  Reference for the console jetpack developer CLI (init, update, env, i18n, mcp,
  codegen, validate, install-local, package) and jetpack-daemon runtime/signing
  flags.
---

# CLI Tools Reference

JetPack provides two complementary binaries, both built together by `make release-daemon` and included in every release bundle (`JetPack.app/Contents/MacOS/` on macOS, `JetPack-windows-x64.zip` on Windows, and `JetPack-linux-x64.tar.gz` on Linux):

* **`jetpack`** (`crates/jetpack-cli`) — Standalone console developer CLI for scaffolding AI-ready two-environment projects, upgrading project SDKs (`jetpack update`), validating DevEnv/ProdEnv manifests, running the local MCP server (`stdio`), generating TypeScript opcode contracts, and automating OCI packaging + ORAS publishing (`jetpack package`). Interactive CLI output uses cross-platform ANSI colors and `[OK]`/`[INFO]`/`[WARN]`/`[ERR]` badges (honoring `NO_COLOR`, `CLICOLOR=0`, `TERM=dumb`, and piped non-TTY streams), while `jetpack mcp` keeps `stdout` strictly pure JSON-RPC.
* **`jetpack-daemon`** (`crates/jetpack-daemon`) — Native system-tray orchestrator and catalog operator binary.

## Console Developer CLI (`jetpack`)

### `jetpack init <target_dir> [--app-id <id>] [--dev-app-id <id>] [--template <python|fullstack>]`

Scaffolds a ready-to-run two-environment JetPack project in `<target_dir>` with AI instructions (`AGENTS.md`, regular-file mirror `CLAUDE.md`, `.cursor/rules/jetpack.mdc`), Agent Skills (`.agents/skills/create-jetpack-worker/SKILL.md`, `.agents/skills/add-binary-opcode/SKILL.md`, `.agents/skills/add-translations/SKILL.md`, `.agents/skills/debug-pairing/SKILL.md`), DevEnv/ProdEnv manifests (`app.toml`, `app.dev.toml`, `.env.development`, `.env.production`), starter i18n (`locales/en.json` and `createI18n` in `fullstack`), and cross-platform `npm` scripts inside `package.json`. Refuses to overwrite an existing `app.toml`.

```bash
# Python worker starter (default)
jetpack init ./workers/my-ocr-worker --app-id com.acme.my-ocr-worker --template python

# Fullstack TypeScript (@jetpack-desktop/client) + Python worker starter with custom DevEnv ID
jetpack init ./apps/my-ai-app --app-id com.acme.my-ai-app --dev-app-id com.dev.my-ai-app --template fullstack
```

### `jetpack update [path] [--check] [--dry-run] [--skip-install] [--sdk-version <semver>]`

Upgrades and migrates an existing JetPack worker or fullstack project to the target SDK release cleanly without modifying user application logic (`worker.py` or `src/*.ts`):

* Upgrades `@jetpack-desktop/client` in `package.json` (`dependencies` / `devDependencies`), `jetpack-sdk` in `pyproject.toml`, and `jetpack-sdk` inside `app.toml` (`python_env.requirements`), preserving extras (such as `[msgpack]`), environment markers, and converting SemVer prereleases (e.g., `0.1.4-rc.2`) to valid PEP 440 syntax (`0.1.4rc2`) when writing Python manifests.
* **Strict no-downgrade & local pin protection**: Newer SemVer/PEP 440 pins (including `>=0.1.4rc2`, `==0.2.0`, `~=0.1.4`, `^0.1.4-rc.2`) and non-registry specifiers (`file:`, `link:`, `workspace:`, `git+`, `http://`, `https://`, `.tgz`, `@ file://...`) are never overwritten or downgraded—even when running from a `0.1.1` dev build or an older `--sdk-version`. When a newer or local pin is preserved, `jetpack update` emits an explicit `[WARN]` message and skips redundant `npm install` / `uv sync` invocations for that ecosystem.
* **Non-destructive `package.json` updates**: Preserves existing `package.json` top-level and nested key ordering (`preserve_order`) and preserves all existing non-empty user/project `scripts` (such as `"dev": "vite"`, `"build": "tsc --noEmit && vite build"`, or custom `--strict` flags on `codegen`/`i18n:check`). Missing or empty standard JetPack scripts are inserted automatically, and legacy pre-`jetpack update` `sdk:update` commands are migrated to `"jetpack update ."`.
* Non-destructively provisions missing DevEnv/ProdEnv files (`app.dev.toml`, `.env.development`, `.env.production`) without overwriting existing ones.
* Refreshes `AGENTS.md`, regular-file mirror `CLAUDE.md`, `.cursor/rules/jetpack.mdc`, and `.agents/skills/*/SKILL.md`.
* Automatically re-runs AST-based TypeScript opcode codegen (`src/jetpack-env.d.ts` or `jetpack-env.d.ts`) whenever `worker.py` exists.
* Runs `npm install` (when `package.json` has dependencies and no newer/local `@jetpack-desktop/client` pin is preserved) and `uv sync --upgrade-package jetpack-sdk` (with `pip` fallback, when no newer/local `jetpack-sdk` pin is preserved) unless `--skip-install`, `--check`, or `--dry-run` is set.
* `--check`: Checks whether any file updates or contract regenerations are pending and exits with code `2` (zero disk writes).
* `--dry-run`: Previews planned updates without writing files or running package installers.
* `--sdk-version <semver>`: Targets a specific SemVer release instead of the CLI's compiled SDK version.

```bash
jetpack update .
jetpack update ./apps/my-ai-app --check
jetpack update ./apps/my-ai-app --dry-run
```

### `jetpack env <init|check>`

Manages DevEnv (`app.dev.toml`, `.env.development`) and ProdEnv (`app.toml`, `.env.production`) overlays without touching `app.toml`:

* `jetpack env init [path] [--dev-app-id <id>] [--prod-app-id <id>] [--force]` — Generates `app.dev.toml`, `.env.development`, and `.env.production` for an existing project (refusing to overwrite existing files unless `--force` is passed).
* `jetpack env check [path]` — Resolves and validates both **ProdEnv** (`app.toml`) and **DevEnv** (`app.toml` + `app.dev.toml`), checks `.env.*` alignment, and verifies that DevEnv and ProdEnv resolve to distinct `package.id` values to prevent `APP_SPOOFING_DETECTED`.

```bash
jetpack env init ./workers/my-ocr-worker
jetpack env check ./workers/my-ocr-worker
```

### `jetpack i18n <init|add|check|sync>`

Manages flat JSON translation catalogs (`locales/*.json`) in pure Rust with English (`locales/en.json`) as the canonical base catalog:

* `jetpack i18n init [path] [--locales-dir <dir>] [--force]` — Creates starter `locales/en.json` (defaults `--locales-dir` to `locales`). Refuses to overwrite unless `--force` is passed.
* `jetpack i18n add <lang> [path] [--locales-dir <dir>] [--force]` — Validates and normalizes `<lang>` to its lowercase ASCII primary BCP-47 subtag (e.g. `uk-UA` → `uk`, rejecting `en`, path traversal, and invalid tags) and creates or tops up `locales/<lang>.json` from `locales/en.json`.
* `jetpack i18n check [path] [--locales-dir <dir>] [--strict]` — Validates valid flat `Record<string, string>` JSON, non-empty `en.json` values, orphan keys, and identical `{placeholder}` tokens across all secondary catalogs. Missing or empty keys in secondary locales emit warnings by default, or fail non-zero when `--strict` is passed.
* `jetpack i18n sync [path] [--locales-dir <dir>] [--prune]` — Synchronizes secondary `<lang>.json` catalogs against `en.json` in sorted key order, preserving existing non-empty translations and optionally removing orphan keys with `--prune`.

```bash
jetpack i18n init .
jetpack i18n add uk .
jetpack i18n check . --strict
jetpack i18n sync . --prune
```

### Unified Developer `npm` Scripts (`package.json`)

Every project scaffolded by `jetpack init`, `jetpack-daemon --init-app`, or migrated with `jetpack update` (both `python` and `fullstack` templates) includes a cross-platform `package.json` runnable identically on macOS, Linux, and Windows (`cmd.exe` / PowerShell):

| Script | Underlying Command | Purpose |
| :--- | :--- | :--- |
| `npm run sdk:install` | Cross-platform `uv sync` (or `pip install -e .`) + `npm install` (in `fullstack`) | Install Python and TypeScript SDK dependencies. |
| `npm run sdk:update` | `jetpack update .` | Upgrade JetPack SDKs, scripts, AI rules/skills, and opcode contracts in place. |
| `npm run validate` | `jetpack validate --env dev` | Validate merged DevEnv (`app.toml` + `app.dev.toml`). |
| `npm run validate:prod` | `jetpack validate --env prod` | Validate strict ProdEnv (`app.toml` only). |
| `npm run env:check` | `jetpack env check` | Verify DevEnv/ProdEnv parity and non-colliding `package.id`. |
| `npm run i18n:check` | `jetpack i18n check .` | Validate `locales/en.json` and secondary translation catalogs. |
| `npm run i18n:sync` | `jetpack i18n sync .` | Synchronize missing keys cleanly across `locales/*.json`. |
| `npm run codegen` | `jetpack codegen --worker worker.py --out ...` | Generate strict `JetPackOpcodeMap` TypeScript contracts. |
| `npm run typecheck` | `tsc --noEmit` *(fullstack template)* | Type-check frontend TypeScript against `JetPackOpcodeMap`. |
| `npm run install:local` | `jetpack install-local . --env dev` | Install DevEnv worker into local user-space CAS without spoofing collisions. |
| `npm run dev` | `jetpack validate --env dev && jetpack install-local . --env dev` *(+ `typecheck` in fullstack)* | Validate and refresh local DevEnv install during iteration. |
| `npm run build` | `jetpack validate --env prod` *(+ `typecheck` in fullstack)* | Verify production manifest and types before packaging. |
| `npm run package` | `jetpack validate --env prod && jetpack package . --out dist/oci --no-push` | Build a local ProdEnv OCI Image Layout v1.0.0 bundle and `publishing.json` preview (or pass `<version>` directly to `jetpack package` to bump, push via ORAS, and verify). |

### `jetpack mcp`

Starts the local Model Context Protocol (MCP) server (`rmcp`) over `stdio` transport (`stdin`/`stdout` JSON-RPC, all `tracing` diagnostics directed to `stderr`). Bridges AI coding agents with embedded/local documentation (`JETPACK_DOCS_DIR` override supported) and token-authenticated `jetpack-daemon` introspection (`pairing.ipc`).

Exposes 5 tools:

* `search_docs(query, max_results?)` — Searches embedded/local JetPack SDK, security, and `app.toml` docs.
* `get_daemon_status()` — Checks daemon health, version, `127.0.0.1` WebSocket reachability, paired origins, and running workers.
* `read_worker_logs(app_id, lines?)` — Tails live or offline `worker.log` / `daemon.log` lines and crash tracebacks with sensitive token/key redaction.
* `validate_manifest(path, env?)` — Validates `app.toml` against `AppManifest` (`env = "prod"`, default) or merges `app.dev.toml` (`env = "dev"`), returning `env`, optional `dev_overlay_path`, `models`, `services`, `volumes`, `runtimes`, `gpu_access`, and `model_cache`.
* `scaffold_app(target_dir, app_id?, dev_app_id?, template?)` — Scaffolds a two-environment `python` or `fullstack` project with DevEnv/ProdEnv files, `package.json` scripts, AI rules, and Agent Skills.

### `jetpack codegen [--worker <path>] [--out <path>] [--strict]`

Parses Python worker source files or directories in pure Rust (`rustpython-parser`, zero Python runtime required) to extract Pydantic `BaseModel`, `TypedDict`, `@dataclass`, `@opcode(...)` / `client.opcode(...)` handlers, and `if opcode == ...` / `match` branches into a strict TypeScript declaration file (`jetpack-env.d.ts` exporting `JetPackOpcodeMap`):

```bash
jetpack codegen --worker worker.py --out src/jetpack-env.d.ts --strict
```

* `--worker <path>`: Python file or directory to inspect (defaults to `worker.py`).
* `--out <path>`: Output TypeScript `.d.ts` file path (defaults to `jetpack-env.d.ts`).
* `--strict`: Exit non-zero if zero opcodes are discovered.

### `jetpack validate [path] [--env <prod|dev>]`

Validates `app.toml` (defaults to `app.toml` in the current directory, or `<dir>/app.toml` when a directory path is passed) using `#[serde(deny_unknown_fields)]` and semantic security checks. Pass `--env dev` to merge and validate `app.dev.toml` (default is `prod`):

```bash
jetpack validate ./workers/my-ocr-worker --env dev
jetpack validate ./workers/my-ocr-worker/app.toml --env prod
```

### `jetpack install-local [path] [--env <dev|prod>]`

Delegates to `jetpack-daemon --install-local-app <path> --env <dev|prod>` to package and install a local developer worker (including any built `ui/` static directory) directly into `<root>/blobs/sha256/` and `<root>/apps/<app-id>/<version>/` in unverified developer mode (`is_verified = false`, restricted to `127.0.0.1` / `localhost`). Defaults `path` to `.` and automatically selects `dev` when `app.dev.toml` is present (unless `--env prod` is explicitly passed).

### `jetpack package [<version>] [path] [--version <semver>] [--path <dir>] [--out <dir>] [--oci-ref <ref>] [--launch-url <url>] [--poster-url <url>] [--allowed-origin <origin>]... [--category <cat>] [--icon-svg <svg|path>] [--coming-soon] [--release-notes <md>] [--catalog <path|url>] [--no-push] [--force] [--allow-existing-version]`

End-to-end version-driven release pipeline for JetPack Store applications (also backwards-compatible with `jetpack package [path] --out <bundle_dir>`):

1. **Consistency & SemVer Bump Check**: Compares versions across `app.toml`, `package.json`, `pyproject.toml`, `--catalog` / cached or signed Store catalog, and `<project>/.jetpack/versions.json`. Fails immediately with a clear message if project files disagree (when no explicit target version is supplied) or if the target version is not strictly higher than already published versions.
2. **Formatting-Preserving Version Propagation**: Updates `package.version` in `app.toml` (preserving TOML comments and structure via `toml_edit`), `package.json`, `pyproject.toml`, and the OCI reference tag (`--oci-ref`).
3. **Pre-Publish Validation & Bundle Creation**: Runs manifest, DevEnv/ProdEnv parity, and `locales/*.json` i18n checks, then invokes `jetpack-daemon --package-app --json` to build an OCI Image Layout v1.0.0 bundle (default `./dist/oci`; excluding `app.dev.toml`, `.env*`, `publishing.json`, `.jetpack/`, AI files, build caches, and secrets).
4. **Store Submission Payload (`publishing.json`)**: Writes a complete, validated `CatalogAppEntry` (including `launch_url`, `poster_url`, `allowed_origins`, `category`, `icon_svg`, `coming_soon`, `platform_install_sizes`, and SemVer-sorted `versions[]` history) to `<project>/publishing.json`. `publishing.json` is strictly an **output artifact** to send to JetPack maintainers (e.g. via PR to `jetpack-desktop/releases`) so the release appears in the JetPack Store; CLI logic never reads it back.
5. **Automated ORAS Push & Digest Verification**: Unless `--no-push` is passed, invokes `oras cp --from-oci-layout <bundle>:<tag> <oci_ref>`, verifies the live remote digest via `oras manifest fetch --descriptor <oci_ref>` equals `manifest_sha256`, and only then records the release in `<project>/.jetpack/versions.json`.

```bash
# Release v0.2.0, propagate versions, validate, write publishing.json, push & verify via ORAS
jetpack package 0.2.0 ./apps/my-ai-app \
  --oci-ref ghcr.io/your-org/my-ai-app \
  --launch-url https://app.your-org.com \
  --poster-url https://app.your-org.com/poster.webp \
  --category ai-vision \
  --release-notes "Initial public release"

# Build locally without pushing to a registry (useful in CI before oras login or for dry local checks)
jetpack package 0.2.0 . --out ./dist/oci --oci-ref ghcr.io/your-org/my-ai-app:0.2.0 --no-push --force
```

***

## Daemon Developer & Publisher Flags (`jetpack-daemon`)

### `--init-app <target_dir>`

Scaffolds a ready-to-run starter Python worker project in `<target_dir>` using the same shared template builder as `jetpack init` (including `app.toml`, `app.dev.toml`, `.env.development`, `.env.production`, `package.json` developer scripts, `AGENTS.md`, `CLAUDE.md`, `.cursor/rules/jetpack.mdc`, and `.agents/skills/`, refusing to overwrite an existing `app.toml`):

```bash
jetpack-daemon --init-app ./workers/my-ocr-worker
```

Creates:

* `app.toml` — Validated ProdEnv starter manifest.
* `app.dev.toml` — Strict DevEnv partial overlay using a non-official `com.dev.<slug>` ID (`com.dev.my-ocr-worker-dev`).
* `.env.development` and `.env.production` — Frontend environment defaults (`VITE_JETPACK_ENV`, `VITE_JETPACK_APP_ID`, `VITE_JETPACK_DAEMON_PORT`).
* `package.json` — Cross-platform unified developer `npm` scripts (`validate`, `env:check`, `install:local`, `dev`, `package`, `sdk:install`, `sdk:update`).
* `worker.py` — Executable (`0755` on Unix) Python worker using `jetpack_sdk.JetPackClient`.
* `pyproject.toml` — Project metadata (`requires-python = ">=3.12"`, `jetpack-sdk` dependency).
* `README.md` — Project-specific validation, DevEnv/ProdEnv, local install, and packaging commands.
* `AGENTS.md`, `CLAUDE.md`, `.cursor/rules/jetpack.mdc`, and `.agents/skills/*` — AI agent instructions and workflows (automatically excluded from OCI packaging).

### `--validate-manifest <path> [--env <prod|dev>]`

Parses `app.toml` (and merges sibling `app.dev.toml` when `--env dev` is passed) with `#[serde(deny_unknown_fields)]` and runs all semantic and security checks:

```bash
jetpack-daemon --validate-manifest ./workers/my-ocr-worker/app.toml --env dev
```

### `--install-local-app <source_dir> [--env <dev|prod>]`

Validates, packages, and installs a local developer worker (plus any `ui/` bundle) directly into `<root>/blobs/sha256/` and `<root>/apps/<app-id>/<version>/` in unverified developer mode (`is_verified = false`):

```bash
jetpack-daemon --install-local-app ./workers/my-ocr-worker --env dev
```

* Automatically uses DevEnv (`app.dev.toml`, falling back to `derive_dev_app_id`) when `app.dev.toml` exists or `--env dev` is passed, preventing `APP_SPOOFING_DETECTED` collisions against already-published `SignedAppCatalog` apps.
* Still strictly blocks official `SignedAppCatalog` IDs (`APP_SPOOFING_DETECTED`) whenever the effective ID matches the signed catalog.
* Displays the app with an `Unverified` badge in Control Center (`[UNVERIFIED / LOCAL DEV]` in the system tray menu), automatically discovers `<root>/apps/<app-id>/<version>/ui/index.html` for `/apps/<app-id>/`, and restricts WebSocket origins to `127.0.0.1` / `localhost`.

### `--package-app <source_dir> --out <bundle_dir> [--oci-ref <ref>] [--env <prod|dev>] [Catalog Flags] [--json]`

Packages a validated worker directory (including optional `ui/` static assets served dynamically at `/apps/<app-id>/`) into an ORAS-compatible **OCI Image Layout v1.0.0** directory (`index.json` with `org.opencontainers.image.ref.name`, defaulting to `--env prod`) and outputs `manifest_sha256`, the `oras cp --from-oci-layout` push command, `oras manifest fetch --descriptor` digest check, and a complete `CatalogAppEntry` JSON payload (including `launch_url`, `poster_url`, `allowed_origins`, `category`, `icon_svg`, `coming_soon`, per-architecture `platform_install_sizes`, `install_size_bytes`, `install_size_approximate`, `models` disclosures from `app.toml`, and SemVer-sorted `versions[]` history):

Optional catalog flags supported by `--package-app`:

* `--launch-url <url>` / `--poster-url <url>` / `--allowed-origin <origin>` (repeatable; defaults to deriving the origin from `--launch-url` when omitted)
* `--category <media|ai-audio|ai-vision|utilities>` / `--icon-svg <svg_or_path>` / `--coming-soon`
* `--release-notes <text>` / `--versions-file <json_path>` (prior `CatalogAppVersionEntry` array)
* `--require-public-catalog-safety` (`--strict-catalog`) — Reject placeholder origins or non-HTTPS `launch_url`/`allowed_origins` in Store builds
* `--json` — Emit the structured `PackagedOciBundleOutput` JSON directly to `stdout`

```bash
jetpack-daemon \
  --package-app ./workers/my-ocr-worker \
  --out ./dist/my-ocr-worker-oci \
  --oci-ref ghcr.io/your-org/my-ocr-worker:0.1.0 \
  --launch-url https://ocr.your-org.com \
  --category ai-vision \
  --env prod
```

Automatically strips `app.dev.toml`, `.env`, `.env.*`, `publishing.json`, `.jetpack/`, `*.key`, `*.pem`, `*.secret`, `jetpack-root-signing*`, `node_modules/`, `target/`, `.git/`, `.venv/`, `__pycache__/`, and symlinks so local development overrides, Store submission payloads, version ledgers, build caches, secrets, and unsafe links cannot leak into published layers.

## Catalog Operator Commands

### `--generate-catalog-keypair --out-priv <path>`

Generates an `Ed25519` root keypair using `OsRng`:

```bash
jetpack-daemon --generate-catalog-keypair --out-priv ~/.secrets/jetpack-root-signing.key
```

* Writes the 32-byte seed (64 lowercase hex characters) atomically (`create_new(true)`) with mode `0600` on Unix.
* Prints only the public key hex and the Rust `CATALOG_VERIFY_PUBKEY` literal to stdout.

### `--validate-catalog <catalog_json_path>`

Validates a public draft (`catalog.json`, omitting `ed25519_signature`) or signed (`catalog.signed.json`) catalog **without** requiring any signing key (`JETPACK_SIGNING_KEY` or `--key`). Designed for external Pull Request CI in `jetpack-desktop/releases`:

```bash
jetpack-daemon --validate-catalog ./catalog.json
# Or via repository developer orchestrator:
cargo utils validate-catalog --catalog ./catalog.json
```

* Rejects duplicate `app_id`s, empty required fields, duplicate `version` or `manifest_sha256` entries inside `versions`, malformed `sha256:<64-hex>` digests, invalid semver version strings, unsafe `launch_url` / `poster_url` / `models[*].source` URLs, and suspected secret material.
* Exits `0` on valid catalogs and prints summary counts (`Version`, `Apps count`, `History entries`, `Signed`).

### `--sign-catalog <catalog_json_path> [--key <priv_key_path>] [--bump-version]`

Validates, optionally bumps `version` and `generated_at` (`--bump-version`), canonicalizes `SignedAppCatalog` (recursive sorted-key UTF-8 JSON excluding `ed25519_signature`), signs with `Ed25519` (reading `--key` or `JETPACK_SIGNING_KEY`), writes `ed25519_signature` atomically, and immediately re-verifies the file from disk:

```bash
jetpack-daemon --sign-catalog ./catalog.signed.json --key ~/.secrets/jetpack-root-signing.key --bump-version
```

## Runtime, Inspection & Diagnostic Flags

| Flag | Purpose |
| :--- | :--- |
| `--version, -V` | Print the compiled `jetpack-daemon` semantic version and exit cleanly. |
| `--headless` | Run `jetpack-daemon` without a desktop system tray icon (CI / server). |
| `--export-diagnostics [--out <path>]` | Collect a sanitized `.zip` diagnostic bundle (`diagnostics.json` + redacted `daemon.log` tail) and write it to `<path>` or `<root>/logs/jetpack-diagnostics-<timestamp>.zip`. |
| `--print-hardware-profile` | Probe CPU topology, RAM/unified memory, and GPUs (`NVML`, `Vulkan`, `DX12`, `Metal`). |
| `--list-paired-clients` | List approved origins and client UUIDs stored in `paired_clients.db`. |
| `--list-installed-apps` | Scan `<root>/apps/` and print discovered manifests and versions. |
| `--register-uri-scheme` | Register `jetpack://` and `corenode://` custom URL schemes in user space. |
| `--generate-test-pair-uri` | Print a deterministic test `jetpack://pair` URI and SHA-256 fingerprint. |
| `--test-ws-client` | Connect to a running daemon (`127.0.0.1:9470`) to verify PNA, handshake, and `system.echo` (supports `--send-json` and `--origin`). |
| `--ws-smoke-test` | Run offline end-to-end WebSocket security and `hardware.get_profile` smoke test. |
| `--oci-smoke-test` | Run offline OCI CAS, SHA-256 verification, and hardlink/APFS clone smoke test. |
| `--oci-remote-smoke-test <ref> [--expected-digest <sha256:...>]` | Pull a live public OCI reference (such as `ghcr.io/...`), verify manifest + blob SHA-256 digests, and safely unpack into an isolated temporary CAS root. |
| `--python-smoke-test` | Run offline hermetic `uv` + `python-build-standalone` provisioner smoke test. |
| `--sandbox-smoke-test` | Run offline OS native kernel sandbox (`AppContainer` / `Seatbelt` / `bwrap+Landlock`) smoke test. |
| `--worker-ipc-smoke-test` | Run offline sandboxed worker IPC, userspace proxy, and lifecycle cleanup smoke test. |
| `--full-e2e-smoke-test` | Run the full end-to-end orchestrator, sandbox, GPU worker, and WebSocket integration test. |
| `--background` | Hidden internal flag omitted from `--help`; passed by OS autostart entries (`LaunchAgents`, `HKCU\...\Run`, XDG `.desktop`) to suppress auto-opening the Control Center window at OS login. |
| `--cleanup-old-binary <path>` | Hidden internal post-update flag spawned by the self-updater; validates a `.old` suffix and removes the previous binary or `.app.old` bundle asynchronously (`10 × 200ms` retries). |
