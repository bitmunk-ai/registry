# Acorn Package Registry (`acorns.bitmunk.ai`)

Native Bitmunk HTTP registry service indexing SHA-256 Merkle-verified, capability-sandboxed Acorn packages hosted on GitHub and Git repositories.

- **Production URL**: https://acorns.bitmunk.ai
- **Engine**: Bitmunk `0.6.0` (`FROM scratch` static musl OCI image via `bmdock`)
- **Backend**: Cloud Run (`acorns-registry`, `us-east1`) + Firestore REST v1 (`acorns-db`)
- **Official Packages**: https://github.com/bitmunk-ai/acorns

## REST API

- `GET /health` — Service status, engine version (`Bitmunk 0.6.0`), backend source (`firestore` or `seed`), and package count.
- `GET /v1/packages` — List and filter packages (`?q=`, `?cat=`, `?cap=`, `?ai_free=1`).
- `GET /v1/packages/:name` — Fetch latest package metadata including `repository`, `git_ref`, `subdir`, `tarball_url`, and 64-hex `merkle_sha256`.
- `GET /v1/packages/:name/:version` — Fetch a versioned package snapshot from `package_versions` (for example `/v1/packages/bm_web_kit/0.5.0`).
- `POST /v1/verify` — Verify consumer `allow_uses` capability ceiling and optional expected `lock_hash`.
- `POST /v1/packages` — Publish or update a package version (requires `ACORN_PUBLISH_TOKEN`, HTTPS URLs, and relative `subdir` without `..`). Auto-synthesizes `https://codeload.github.com/<owner>/<repo>/tar.gz/refs/tags/<git_ref>` when `tarball_url` is omitted for GitHub repositories.
- `GET /llms.txt` — Machine-readable API and ecosystem index.

## Local Development & Verification

Dependencies (`bm_json` `0.1.1` and `bm_web_kit` `0.5.1`) resolve directly from tagged GitHub tarballs into `ACORN_STORE_DIR` (defaults to `~/.acorn/store/v1`).

```bash
acorn install . --json
acorn verify . --json
acorn test . --json
```

## Container Build & Deployment

```bash
SHA="$(git rev-parse --short HEAD)"
IMG="us-east1-docker.pkg.dev/elite-lantern-1g33w/bitmunk/acorn-registry:${SHA}"
BMDOCK_TOKEN="$(gcloud auth print-access-token --quiet)" bitmunk build . --release --static --docker --push -t "$IMG"
gcloud run deploy acorns-registry --image="$IMG" --project=elite-lantern-1g33w --billing-project=elite-lantern-1g33w --region=us-east1 --allow-unauthenticated --quiet
```

## Firestore Collections

- `packages/<name>` — Latest metadata record per package.
- `package_versions/<name>__<version>` — Versioned snapshots synced on startup and on every `POST /v1/packages`.
