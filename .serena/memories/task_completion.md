# Task Completion

A change is done when `make quality-check` passes and the single `ci.yml` workflow is green. `quality-check` = toolchain-check + server-check + server-observability-smoke + android-check + android-release-config-check + release-tooling-check + contracts-lint + compose-lint.

## Scoped gates (pick by what you touched)

- Go-only change: `make server-check` — gofmt clean, `go mod tidy -diff`, `go vet`, golangci-lint, govulncheck, `go test ./...`, builds `cmd/api` and `cmd/migrate`. Migrator (`cmd/migrate`) or `infra/migrations` changes additionally require `make server-test-integration` (needs `make docker-up` running; the simplified CI no longer runs a PostGIS integration job; run this suite locally against the Docker stack).
- Android-only change: `make android-check` — `lintDebug`, `testDebugUnitTest`, `assembleDebug` (needs `ANDROID_HOME`; fails fast via `android-sdk-check` otherwise).
- API surface touched: update `packages/api-contracts/openapi.yaml` first, then `make contracts-lint`.
- Version pin touched (mise.toml / wrapper / libs.versions.toml): `make toolchain-check`.

## Formatting before commit

- Go: `make server-fix` (tidy + gofmt).
- Kotlin: ktlint-compatible formatting, no wildcard imports.

## CI notes

- One workflow: `.github/workflows/ci.yml` with jobs `quality` ("Quality gate (toolchain, Go, Android)") and `compose` ("Compose config and deployment images"). The quality job lints workflows (actionlint) and runs `make quality-check`; the compose job validates Compose config with dummy env and builds images without pushing or starting them.
- After finishing, review Serena memory accuracy per `AGENTS.md` (update only durable, non-obvious knowledge).

## Main branch protection

`main` is protected by a repository **ruleset** (GitHub Settings → Rules → "main protection", ruleset id 28458331), not classic branch protection. It targets the default branch and blocks deletion, force pushes and non-linear history; requires PRs with all threads resolved and extra approval for unattributed changes (0 required approving reviews); Its required check contexts still name the deleted workflows' jobs (Build and test, Migrations and store against PostgreSQL/PostGIS, Repository checks, Signed minified fixture startup, Emulator lifecycle journeys/invitations/photos/native UI, Android 8 photo processing compatibility); the owner must update the ruleset to "Quality gate (toolchain, Go, Android)" and "Compose config and deployment images", otherwise PRs to `main` stay blocked. Repository admins can bypass. Mirrors the "main protection" ruleset in the sibling opvaryn project.
