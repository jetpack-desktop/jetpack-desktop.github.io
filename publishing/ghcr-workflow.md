---
url: https://jetpack-desktop.github.io/publishing/ghcr-workflow.md
description: >-
  Automated GitHub Actions workflow template for validating, packaging, pushing
  JetPack apps to ghcr.io via ORAS, and verifying manifest_sha256.
---

# GitHub Actions Publishing to GHCR

This guide shows how to automate publishing an individual JetPack worker application to **GitHub Container Registry (`ghcr.io`)** using `jetpack` / `jetpack-daemon` and `oras`, then verify the remote `manifest_sha256` digest required by `catalog.signed.json`.

A ready-to-copy workflow file is included in the repository at `examples/publish-app-ghcr.yml`.

## 1. Prerequisites

1. A repository containing a valid JetPack worker (`app.toml`, `worker.py` or native binary, and optional built `ui/` bundle).
2. GitHub Actions permissions with `packages: write` so ${{ secrets.GITHUB_TOKEN }} can push OCI manifests and blobs to `ghcr.io`.
3. **Public package visibility**: JetPack Store installs pull from `ghcr.io` using anonymous Bearer token exchange (`https://ghcr.io/token`). After the first push, open the package settings on GitHub (`https://github.com/users/<owner>/packages/container/<package>/settings` or your organization's Packages settings) and set visibility to **Public** so `jetpack-daemon` can pull it on end-user machines without credentials.

## 2. Workflow Walkthrough

1. **Log in to `ghcr.io` with `oras`**:
   ```bash
   echo "${{ secrets.GITHUB_TOKEN }}" | oras login ghcr.io -u "${{ github.actor }}" --password-stdin
   ```

2. **Validate, package, push, and verify in one `jetpack package` step**:

   ```bash
   jetpack package 0.1.0 . \
     --out ./dist/oci \
     --oci-ref ghcr.io/your-org/my-worker:0.1.0 \
     --launch-url https://your-org.com/my-worker \
     --force
   ```

   `jetpack package` propagates the target version across `app.toml`, `package.json`, and `pyproject.toml`, validates DevEnv/ProdEnv + i18n, builds the ORAS-compatible OCI Image Layout v1.0.0 bundle (`oci-layout`, `blobs/sha256/*`, and `index.json` with `"org.opencontainers.image.ref.name": "0.1.0"`), writes the ready-to-submit `CatalogAppEntry` into `publishing.json`, pushes via `oras cp --from-oci-layout`, and verifies `oras manifest fetch --descriptor` matches `manifest_sha256`.

   *(If you pass `--no-push`, `jetpack package` still creates `./dist/oci` and `./publishing.json` locally so a subsequent CI step can push with `oras cp` and compare `oras manifest fetch --descriptor` against `jq -r '.manifest_sha256' publishing.json`.)*

3. **Run the live end-to-end pull smoke test** (once the GHCR package is **Public**):
   ```bash
   jetpack-daemon \
     --oci-remote-smoke-test ghcr.io/your-org/my-worker:0.1.0 \
     --expected-digest "$(jq -r '.manifest_sha256' publishing.json)"
   ```
   This verifies anonymous `ghcr.io/token` Bearer negotiation, multi-arch platform selection, `307` CDN blob streaming, `SHA-256` CAS commit, and Tar-Slip-safe unpacking in an isolated temporary directory.

4. **Submit `publishing.json` to `jetpack-desktop/releases`**: Copy the `CatalogAppEntry` object from `publishing.json` (retaining older entries in `versions[]`) into a PR against `catalog.json` — see [Store Submission & Catalog Signing](/publishing/store-submission).

## 3. Complete Workflow Template (`examples/publish-app-ghcr.yml`)

```yaml
name: Publish JetPack App to GHCR

on:
  push:
    tags:
      - "v*"
  workflow_dispatch:

permissions:
  contents: read
  packages: write

jobs:
  package-and-publish-ghcr:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: oras-project/setup-oras@v1
        with:
          version: "1.2.2"
      - uses: dtolnay/rust-toolchain@stable

      - name: Install JetPack CLI & Daemon
        run: |
          cargo install --locked --git https://github.com/jetpack-desktop/jetpack.git jetpack-cli jetpack-daemon

      - name: Login to GHCR
        run: |
          echo "${{ secrets.GITHUB_TOKEN }}" | oras login ghcr.io -u "${{ github.actor }}" --password-stdin

      - name: Validate, Package, Push & Verify OCI Layout
        id: pkg
        run: |
          TAG="${GITHUB_REF_NAME#v}"
          OCI_REF="ghcr.io/$(echo "${GITHUB_REPOSITORY}" | tr '[:upper:]' '[:lower:]'):${TAG}"
          jetpack validate ./app.toml
          jetpack package "${TAG}" . \
            --out ./dist/oci \
            --oci-ref "${OCI_REF}" \
            --no-push \
            --force
          LOCAL_DIGEST="$(jq -r '.manifest_sha256' ./publishing.json)"
          oras cp --from-oci-layout "./dist/oci:${TAG}" "${OCI_REF}"
          REMOTE_DIGEST="$(oras manifest fetch --descriptor "${OCI_REF}" | jq -r '.digest')"
          test "${REMOTE_DIGEST}" = "${LOCAL_DIGEST}"
          echo "oci_ref=${OCI_REF}" >> "${GITHUB_OUTPUT}"
          echo "digest=${REMOTE_DIGEST}" >> "${GITHUB_OUTPUT}"
```

See also [CLI Tools Reference](/publishing/cli-tools) and [Store Submission & Catalog Signing](/publishing/store-submission).
