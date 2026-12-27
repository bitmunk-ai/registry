# AGENTS.md — Acorn Registry (`bitmunk-ai/registry`)

This repository hosts `acorns.bitmunk.ai`, the native Bitmunk Acorn Package Registry backed by Firestore REST v1 (`acorns-db`) and deployed as a daemonless `FROM scratch` static musl OCI image via `bmdock` on Cloud Run (`acorns-registry`, GCP project `elite-lantern-1g33w`, region `us-east1`).

## Mandatory Conventions

1. **Git Commit Identity**: Always commit as `David Tabachnikov <618947+nethunter@users.noreply.github.com>`.
2. **Git Commit Messages (7 Rules)**:
   - Blank line between subject and body.
   - Subject <= 50 chars, capitalized, imperative mood, no trailing period.
   - Body wrapped at 72 chars explaining *what* and *why*.
3. **Bitmunk Language Rules**:
   - Zero prose comments (`//` or `/* */`) in `.bm` and `acorn.bm` (`E_PROSE_COMMENT_BANNED`). Use `@intent("...")` and `@desc("...")`.
   - Strict `let` vs `var`, explicit `return`/`yield`, explicit `Map.new<Str, V>()`.
   - Mandatory non-tautological inline `test "..." { ... }` blocks calling every non-`main` function.
   - Architecture budgets: `max_file_lines: 500`, `max_fn_lines: 100`, `max_clone_stmts: 8`.
   - Keep publish tokens and GCP OAuth2 tokens strictly inside `Secret<Str>` and `Secret.expose`.
4. **Version Bump & Changelog Rule**: Bump `version` in `acorn.bm`, `"engine": "Bitmunk X.Y.Z"` in `src/router.bm` (and matching references in `src/ui_html.bm`, tests, and `README.md`), and add a dated Keep a Changelog section in `CHANGELOG.md` on every major change.

## Data Model & Collections

- `packages/<name>` — Latest metadata record including `repository`, `git_ref`, `subdir`, `tarball_url`, and 64-hex `merkle_sha256`.
- `package_versions/<name>__<version>` — Versioned snapshots served by `GET /v1/packages/<name>/<version>`.
- Both collections are server-only (`firestore.rules` denies all client access).

## Verification & Deployment

```bash
acorn install . --json
acorn verify . --json
acorn test . --json
```

Build and deploy the `FROM scratch` static musl image:

```bash
SHA="$(git rev-parse --short HEAD)"
IMG="us-east1-docker.pkg.dev/elite-lantern-1g33w/bitmunk/acorn-registry:${SHA}"
BMDOCK_TOKEN="$(gcloud auth print-access-token --quiet)" bitmunk build . --release --static --docker --push -t "$IMG"
gcloud run deploy acorns-registry --image="$IMG" --project=elite-lantern-1g33w --billing-project=elite-lantern-1g33w --region=us-east1 --allow-unauthenticated --quiet
```
