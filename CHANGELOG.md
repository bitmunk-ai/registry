# Changelog

All notable changes to the Acorn Package Registry (`bitmunk-ai/registry`) are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.6.7] - 2027-01-02

### Added

- Added structured Cloud Logging request telemetry module (`src/telemetry.bm`) classifying callers from non-secret HTTP headers (`acorn_cli` / `bitmunk_cli`, AI agents including `claude`, `openai`, `perplexity`, `google_ai`, `cursor_ide`, generic CLI HTTP fetchers `curl`/`python`/`node`/`go`, browsers via `Sec-Fetch-Mode`/`Sec-Ch-Ua`/`Mozilla`, bots, and `unknown`).
- Wired single-line JSON stdout telemetry (`severity: "INFO"`, `event: "registry_request"`) into `GET /`, `GET /llms.txt`, `GET /v1/packages`, `GET /v1/packages/<name>`, `GET /v1/packages/<name>/<version>`, `POST /v1/verify`, and `POST /v1/packages` while skipping `/health` and static asset probes and never logging `Authorization` headers, publish tokens, `Secret<Str>` values, query parameters, or OAuth2 tokens.

### Changed

- Bumped registry manifest, `/health` engine string, UI footer, `/llms.txt`, and `README.md` to `0.6.7`.

## [0.6.5] - 2026-12-30

### Added

- Added Go-style `direct_spec` (`github.com/<owner>/<repo>[/<subdir>]@<version>`) to package JSON responses, `/llms.txt`, and the registry inspector UI so agents and developers can install directly from GitHub via `acorn add <direct_spec>` when `acorns.bitmunk.ai` is unreachable.

### Changed

- Bumped registry manifest, `/health` engine string, UI footer, `/llms.txt`, and `README.md` to `0.6.5`.

## [0.6.4] - 2026-12-30

### Fixed

- Pinned dependency versions in registry seed metadata (`bm_web_game` now declares `deps: ["bm_web_kit@0.6.0"]`; `web_primitives_poc` and `firestore_odm_service` also carry pinned `name@version` dependency specifiers), matching versioned `deps` emitted by `acorn publish` (`>= 0.6.4`).

### Changed

- Bumped registry manifest, `/health` engine string, UI footer, `/llms.txt`, and `README.md` to `0.6.4`.

## [0.6.1] - 2026-12-27

### Added

- Indexed `bm_web_game` `0.1.0` (`category: "game"`, `deps: ["bm_web_kit"]`, `git_ref: "bm_web_game-v0.1.0"`, `subdir: "packages/bm_web_game"`).
- Added `game` category filter option to the registry search UI.
- Preserved `bm_web_kit` `0.5.1` alongside `0.5.0` in `package_versions` historical seed snapshots.

### Changed

- Updated `bm_web_kit` latest seed and registry dependency to `0.6.0` (arcade game helpers extracted into `bm_web_game`).
- Updated `/health`, UI banners, `/llms.txt`, and core toolchain seed entries (`bitmunk`, `acorn`, `bitmunk-core`, `bmdock`, `ai_triage_engine`, `verified_triage_core`) to `0.6.1`.
- Removed `/llms.txt` from the primary human top navbar while keeping the route live and linked in the technical footer.

### Fixed

- Scoped Firestore single-document decoding in `parse_firestore_doc` to the `"fields"` object so the top-level document `"name"` no longer shadows `fields.name` on `GET /v1/packages/<name>/<version>` (shipped in `8eb60cb`).

## [0.6.0] - 2026-12-27

### Added

- Extracted `acorns.bitmunk.ai` from the Bitmunk monorepo into its own standalone repository (`bitmunk-ai/registry`) with remote GitHub/Git dependencies (`bm_json` `0.1.1`, `bm_web_kit` `0.5.1`).
- Extended `RegPkg` JSON API and Firestore schema with `git_ref`, `subdir`, and `tarball_url`.
- Added immutable versioned Firestore collection `package_versions` (`<name>__<version>`) and `GET /v1/packages/<name>/<version>` endpoint.
- Added HTTPS URL, relative `subdir` traversal (`..`), `git_ref`, and SHA-256 validation plus automatic GitHub `codeload.github.com` tarball URL synthesis in `POST /v1/packages`.
- Added JSON string array parsing for `capabilities` and `deps` on publish payloads emitted by `acorn publish`.
- Added GitHub Actions CI, `AGENTS.md`, `README.md`, and `.gitignore`.

### Changed

- Updated `/health` and UI/documentation banners to `Bitmunk 0.6.0`.
- Pointed seed entries for `bm_base64`, `bm_json`, `bm_nb3`, `bm_odm`, and `bm_web_kit` (`0.5.1` latest + `0.5.0` historical snapshot) to tagged archives in `https://github.com/bitmunk-ai/acorns`.
- Updated core toolchain seed entries (`bitmunk`, `acorn`, `bitmunk-core`, `bmdock`) to `0.6.0` on `https://github.com/bitmunk-ai/bitmunk`.
- Updated the package inspector UI to display `acorn add <name>@<version>`, `git_ref`, `subdir`, and safe HTTPS source/tarball links.
- Updated `firestore.rules` to explicitly document `package_versions` and remote Git metadata fields.

## [0.5.0] - 2026-12-27

### Added

- Initial native Bitmunk Acorn registry service serving `acorns.bitmunk.ai` on Cloud Run with Firestore REST v1 persistence and `Secret<Str>` publish authentication.
