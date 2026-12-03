---
url: https://jetpack-desktop.github.io/publishing/store-submission.md
description: >-
  Package validated workers into multi-arch OCI Image Layout bundles, push to
  registries, and sign catalog.signed.json with Ed25519.
---

# Store Submission & Catalog Signing

This guide covers packaging a validated worker as a multi-arch OCI Image Layout bundle, pushing it to an OCI registry (`ghcr.io`, Docker Hub, etc.), and signing `catalog.signed.json` as a JetPack platform operator.

## 1. Developer Workflow: Packaging & Pushing to OCI

### Step 1: Separate Local DevEnv (`app.dev.toml`) & Validate ProdEnv (`app.toml`)

If your application is already published in `SignedAppCatalog`, keep developing locally using `app.dev.toml` (`package.id = "com.dev.<slug>"`) and `npm run install:local` (`jetpack install-local . --env dev`). Never manually change `[package].id` inside `app.toml` to bypass `APP_SPOOFING_DETECTED`—keep your canonical catalog ID in `app.toml` and verify both environments before release:

```bash
jetpack env check ./workers/my-ocr-worker
jetpack validate ./workers/my-ocr-worker --env prod
# Equivalent daemon invocation:
jetpack-daemon --validate-manifest ./workers/my-ocr-worker/app.toml --env prod
```

### Step 2: Package an OCI Image Layout v1.0.0 Bundle

```bash
jetpack package ./workers/my-ocr-worker \
  --out ./dist/my-ocr-worker-oci \
  --oci-ref ghcr.io/your-org/my-ocr-worker:0.1.0 \
  --env prod
```

*(Equivalent `npm` script inside scaffolded projects: `npm run package`, or daemon invocation: `jetpack-daemon --package-app ./workers/my-ocr-worker --out ./dist/my-ocr-worker-oci --oci-ref ghcr.io/your-org/my-ocr-worker:0.1.0 --env prod`. `app.dev.toml`, `.env`, and `.env.*` are automatically stripped from the bundle.)*

Output bundle structure:

```text
dist/my-ocr-worker-oci/
├── oci-layout               # { "imageLayoutVersion": "1.0.0" }
├── index.json               # Root entry with org.opencontainers.image.ref.name tag annotation
└── blobs/sha256/
    ├── <layer_sha256>       # Deterministic .tar.gz with POSIX '/' paths, 0755 entrypoints
    ├── <config_sha256>      # OCI image config JSON with rootfs.diff_ids & io.jetpack.app.* labels
    ├── <manifest_sha256>... # Per-platform OciImageManifest blobs
    └── <index_sha256>       # Multi-arch OciImageIndex blob (when multiple architectures are declared)
```

The command prints `manifest_sha256`, the ready-to-run `oras cp --from-oci-layout` push command, `oras manifest fetch --descriptor` verification command, and a `CatalogAppEntry` JSON block to stdout.

### Step 3: Push to `ghcr.io` with `oras` & Verify Digest

Ensure your GHCR package visibility is set to **Public** (JetPack Store installs pull anonymously via `ghcr.io/token`), then push using the exact tag printed by `jetpack package`:

```bash
oras cp --from-oci-layout ./dist/my-ocr-worker-oci:0.1.0 ghcr.io/your-org/my-ocr-worker:0.1.0
oras manifest fetch --descriptor ghcr.io/your-org/my-ocr-worker:0.1.0
```

> **Important:** Confirm that the remote `digest` printed by `oras manifest fetch --descriptor` matches `manifest_sha256` from `jetpack package`. If your registry or push tool re-serializes the manifest or index, update `manifest_sha256` in `CatalogAppEntry` to match the exact remote digest before signing the catalog.

Verify end-to-end anonymous pull, SHA-256 verification, and Tar-Slip-safe unpacking from `ghcr.io`:

```bash
jetpack-daemon \
  --oci-remote-smoke-test ghcr.io/your-org/my-ocr-worker:0.1.0 \
  --expected-digest sha256:<64-hex>
```

For CI/CD automation, see [GitHub Actions Publishing to GHCR](/publishing/ghcr-workflow) (`examples/publish-app-ghcr.yml`).

### Step 4: Submit to the Public `jetpack-desktop/releases` Catalog (`catalog.json`)

JetPack fetches its verified catalog from the public **`jetpack-desktop/releases`** repository (`https://raw.githubusercontent.com/jetpack-desktop/releases/main/catalog.signed.json`), keeping only the immutable root `Ed25519` public key (`CATALOG_VERIFY_PUBKEY`) inside `jetpack-daemon`.

When publishing an app or releasing a new version:

1. Fork/branch **`jetpack-desktop/releases`** and edit `catalog.json` (never include private keys, tokens, or internal URLs).
2. Update the top-level entry (`version`, `oci_reference`, `manifest_sha256`, optional `install_size_bytes`, `platform_install_sizes`) **and keep every previous verified release inside `versions`** so existing users on older versions remain verified (`is_verified = true`, offered a 1-click **`Update vX.Y.Z`** badge rather than `Unverified`):

```json
{
  "app_id": "dev.codingbro.ai-photo-studio",
  "name": "AI Photo Studio",
  "version": "0.2.1",
  "oci_reference": "ghcr.io/your-org/ai-photo-studio:0.2.1",
  "manifest_sha256": "sha256:<new-64-hex>",
  "versions": [
    {
      "version": "0.2.1",
      "oci_reference": "ghcr.io/your-org/ai-photo-studio:0.2.1",
      "manifest_sha256": "sha256:<new-64-hex>"
    },
    {
      "version": "0.2.0",
      "oci_reference": "ghcr.io/your-org/ai-photo-studio:0.2.0",
      "manifest_sha256": "sha256:<old-64-hex>"
    }
  ]
}
```

3. Validate locally with zero signing secrets before opening a Pull Request:

```bash
jetpack-daemon --validate-catalog ./catalog.json
```

4. Open a Pull Request against `jetpack-desktop/releases` `main`. Automated PR CI validates schema, semver, `sha256:` digests, and URL safety without touching signing keys. After merge, CI automatically signs and publishes `catalog.signed.json`.

***

## 2. Platform Operator Workflow: Key Hygiene, Releases CI & Signing

### Secret Hygiene & `.gitignore` Protections

Never commit private signing keys, PEM files, or seed material to source control. The repository `.gitignore` blocks:

```text
*.key
*.pem
*.secret
jetpack-root-signing*
```

Verify ignore rules before storing local test keys:

```bash
git check-ignore -v jetpack-root-signing.key test.pem catalog.secret
```

### Generating the Ed25519 Root Keypair

```bash
jetpack-daemon \
  --generate-catalog-keypair \
  --out-priv ~/.secrets/jetpack-root-signing.key
```

Security guarantees:

* **Atomic creation**: Uses `OpenOptions::create_new(true)` and refuses to overwrite existing files.
* **Strict file permissions**: Sets `0600` (`rw-------`) on macOS and Linux. On Windows, store the key under `%USERPROFILE%\.secrets\` with user-only NTFS ACLs (`icacls <path> /inheritance:r /grant:r "%USERNAME%:F"`).
* **Zero-exposure output**: The private seed is zeroized in memory (`zeroize::Zeroizing`) and never printed to stdout.

### Setting Up & Using `jetpack-desktop/releases` Catalog CI

A ready-to-use GitHub Actions workflow and initial catalog seed live in this repository:

* Workflow template: `docs/publishing/assets/releases-catalog.yml`
* Initial catalog seed: `docs/publishing/assets/catalog.initial.json`

Setup steps in **`jetpack-desktop/releases`**:

1. **Add Signing Secret**: Open `jetpack-desktop/releases` -> **Settings -> Secrets and variables -> Actions -> New repository secret**, create **`JETPACK_SIGNING_KEY`**, and paste the 64-character hex `Ed25519` seed matching `CATALOG_VERIFY_PUBKEY` in `crates/jetpack-daemon/src/catalog.rs`.
2. **Seed `catalog.json`**: Copy `docs/publishing/assets/catalog.initial.json` to `catalog.json` at the root of `jetpack-desktop/releases`.
3. **Install Workflow**: Copy `docs/publishing/assets/releases-catalog.yml` to `.github/workflows/catalog.yml` inside `jetpack-desktop/releases` (make sure **Workflow permissions** in repository **Settings -> Actions -> General** allow **Read and write permissions** so the post-merge `main` job can push `catalog.signed.json`).
4. **Initial Sign**: Run `Actions -> Sign & Publish Catalog -> Run workflow` (`workflow_dispatch`) once (or merge your initial PR) to generate and commit the first `catalog.signed.json`.
5. **Ongoing PR Flow**:
   * **Pull Requests (`pull_request`)**: Runs `validate-pr` with `contents: read` and zero access to secrets. It downloads `JetPack-linux-x64.tar.gz` from `jetpack-desktop/releases` latest release and runs `jetpack-daemon --validate-catalog catalog.json`.
   * **Post-Merge (`push` to `main`)**: Runs `sign-and-publish` using `secrets.JETPACK_SIGNING_KEY`, computes `version = max(prev_signed_version, draft_version) + 1`, signs into `catalog.signed.json` via `jetpack-daemon --sign-catalog catalog.signed.json --bump-version`, verifies a 128-hex signature + `--validate-catalog`, and commits `catalog.signed.json` to `jetpack-desktop/releases` (`[skip ci]`) without touching `jetpack-desktop/jetpack`.

### Rotating `CATALOG_VERIFY_PUBKEY`

1. Store the production seed in an offline hardware vault (YubiKey, 1Password, HashiCorp Vault, or AWS KMS/Secrets Manager) and update `JETPACK_SIGNING_KEY` in `jetpack-desktop/releases`.
2. Paste the printed `[u8; 32]` array literal into `CATALOG_VERIFY_PUBKEY` inside `crates/jetpack-daemon/src/catalog.rs`.
3. Rebuild JetPack (`make release-daemon`) and re-sign `catalog.signed.json` in `jetpack-desktop/releases` via `workflow_dispatch` (or locally with `--sign-catalog`).

### Signing `catalog.json` / `catalog.signed.json` Locally

Sign locally using `--key` or `JETPACK_SIGNING_KEY`:

```bash
# Validate a draft catalog without secrets
jetpack-daemon --validate-catalog ./catalog.json

# Option A: Sign using a local private seed file (64-char hex or raw 32-byte binary) and bump version
jetpack-daemon \
  --sign-catalog ./catalog.signed.json \
  --key ~/.secrets/jetpack-root-signing.key \
  --bump-version

# Option B: Sign using a masked secret environment variable
export JETPACK_SIGNING_KEY="$(cat ~/.secrets/jetpack-root-signing.key)"
jetpack-daemon --sign-catalog ./catalog.signed.json --bump-version
unset JETPACK_SIGNING_KEY
```

`--sign-catalog` validates all schema, version-history, digest, and URL invariants, optionally bumps `version` and `generated_at` (`--bump-version`), computes the canonical `Ed25519` signature over recursive sorted-key canonical JSON (`SignedAppCatalog::canonical_payload_bytes()`), writes `ed25519_signature` atomically, and immediately re-verifies the file from disk before exiting `0`.
