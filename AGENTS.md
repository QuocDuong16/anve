# AGENTS.md

Working agreements for coding agents and contributors in this repository.

## Before you start

```bash
mise install          # pinned toolchain (mise.toml + mise.lock)
make toolchain-check  # the pins in this repo agree with each other
```

`mise.toml` and `mise.lock` are the single source of truth for the Go
release, the JDK and the Gradle distribution. Never bump a version in only
one place — change `mise.toml`, run `mise install`, and commit the updated
`mise.lock`.

## Product context & source of truth

AnVề is a Family Safety & Location Sharing application for Android, backed by
a Go API and PostgreSQL/PostGIS — not a spyware or covert-tracking tool.

- Product vision, positioning and goals: `docs/product/overview.md`
- Functional scope and per-feature status: `docs/product/features.md`
- Milestone plan and verified status: `docs/product/roadmap.md`

Before developing a feature, check its product requirements and status in
those documents. Feature status uses the taxonomy defined in
`docs/product/overview.md` (Implemented / Verified / Planned / Proposed /
Not in scope) — never assume planned functionality is implemented, and never
present planned work as shipped. When a feature's scope changes, evaluate the
impact on the product documentation and on the privacy requirements in
`docs/product/privacy-and-safety.md` as part of the same change.

## Layout rules

- `apps/server` — the Go service. Business logic goes in `internal/`; the
  `cmd/` directory holds thin entrypoints only.
- `apps/android` — the Compose client. UI lives under `ui/`, grouped by
  feature.
- `packages/api-contracts` — the OpenAPI document. Change the contract
  before changing the handlers.
- `infra/migrations` — ordered SQL migrations, `<version>_<name>.up.sql`
  with a matching `.down.sql`. Migrations are append-only once merged.

## UI design workflow

Using the **Impeccable skill is mandatory** whenever designing or implementing
frontend/UI in this repository, including native Android Compose, web surfaces,
new screens, refinements and UI fixes. Read the installed skill's `SKILL.md`
and the applicable playbook before UI work; load its project context once per
session and follow the approved design workflow.

The user's build-path preference in `.impeccable/config.json` applies to
every UI screen, including native Android app screens, dialogs, onboarding
and settings, as well as landing pages and showcases. This explicit project
instruction overrides Impeccable's default restriction of comp-first to
landing pages and showcases.

When the configured path is `comp`, establish the user flow and relevant
loading, empty, error, offline and permission states, then create image
mockups before implementing a new screen or redesign. Present the mockups
for user review before implementation unless the user delegates that choice.
Keep related screens consistent and reuse approved comps for refinements;
update the comp when the layout or interaction changes materially.

Implement the approved design with native Compose components, accessible
controls and real text. Mockups are design references, not screenshots of a
working app. Verify the rendered implementation and interactions separately
on an emulator or device, following the evidence boundaries below.

## Make targets

Use the Makefile rather than raw commands; CI runs the same targets.

| Task                | Target                |
| ------------------- | --------------------- |
| Production stack    | `make docker-up`      |
| Stop production     | `make docker-down`    |
| Full local stack    | `make docker-up-dev`  |
| Stop local stack    | `make docker-down-dev`|
| Go format/tidy      | `make server-fix`     |
| Go checks           | `make server-check`   |
| Android build       | `make android-build`  |
| Android checks      | `make android-check`  |
| Everything          | `make quality-check`  |

## Android device and emulator tests

The current development environment has no connected Android device or
emulator (`adb devices -l` is empty). The `adb` executable may be installed,
but that alone is not a runnable test target. Do not claim instrumentation,
emulator, or device validation from local JVM tests or APK builds.

When a task needs `adb`-driven or instrumentation tests, run them through the
local manual targets or add the command to the single CI workflow in
`.github/workflows/ci.yml` and provision/start an Android emulator there.
Keep local JVM tests and builds on the Make targets above. Report CI
emulator evidence separately from physical-device validation; emulator CI does
not verify OEM behavior, real GPS, or battery use on a physical device.

Use GitHub Actions for validation that requires an environment unavailable
locally. Check the workflow results, logs and artifacts for the exact change
commit manually; the former automatic exact-commit push-workflow gate no
longer exists. A local build is not a substitute for hosted CI or emulator
execution.

## Conventions

- Go: `gofmt` clean, `go vet` clean, `golangci-lint` clean. Errors are
  wrapped with `%w` and wrapped context starts lowercase.
- Go tests use `testify` and table-driven subtests where they fit.
- Kotlin: official style, `ktlint`-compatible formatting, no wildcard
  imports. Composables are previewable.
- Comments explain *why*, not *what*. A comment that restates the code is
  noise.
- Commit messages are imperative and explain the intent, not the diff.

## Dependency and tool updates

Dependabot has been removed; dependency and tool updates are manual.

- Toolchain pins in `mise.toml` / `mise.lock`, Go modules, the Gradle/Android
  dependency graph and lockfiles are updated by hand. Android platform levels
  in `apps/android/gradle/libs.versions.toml` move in lockstep with the
  Android Gradle Plugin, never on their own.
- `make outdated` is a human helper for spotting outdated dependencies; it is
  not an automated update or a CI gate.
- Pin runtime images by digest. When moving a digest, update its tag and
  digest together.

## Definition of done

A change is done when `make quality-check` passes and the single `CI` workflow
(`.github/workflows/ci.yml`) is green. The GitHub ruleset `main protection`
still lists the old required check names; the owner must update it externally
to match the current workflow before branch protection reflects this setup.

<!-- SERENA:START -->

## Codebase navigation with Serena

Serena MCP is the primary tool for understanding and navigating this repository.

Before manually exploring source code:

1. Use Serena memories to recover stable project context when relevant.
2. Use Serena semantic tools to locate symbols, references, implementations, and file-level symbol overviews.
3. Use Serena to narrow the task to the smallest relevant set of symbols/files.
4. Read the actual source for the symbols being changed or where implementation details must be verified.
5. Treat source code as authoritative; Serena memories and indexes are navigation/context aids.

Prefer Serena for:
- symbol lookup
- references and callers
- implementations
- symbol/file overviews
- architecture exploration
- locating relevant tests
- semantic code navigation

Do not:
- scan the repository tree manually before trying Serena
- use grep/find/ripgrep for code-symbol discovery when Serena can answer it
- reread broad areas of the codebase that are already covered by Serena memories
- use OpenWiki or generated wiki documentation for codebase understanding

Fallback to normal file/search tools only when:
- Serena cannot resolve the target
- the target is non-code content not represented by the language server
- exact text search is specifically required
- Serena results appear stale or incomplete

When modifying code, always verify the relevant implementation in source before editing.

## Serena memories

- Read `mem:core` first when broader project context is needed.
- Follow referenced memories progressively; do not load all memories by default.
- Treat Serena memories as maintained project knowledge, not task logs or generated documentation.
- Store only stable, non-obvious knowledge that would otherwise require meaningful rediscovery from the codebase.
- Prefer updating an existing relevant memory over creating a new one.
- Create a new memory when durable project knowledge has no appropriate existing home.
- Do not store transient task details, exact dependency versions, or line-level implementation facts in memories.
- Source code remains authoritative if a memory and implementation disagree.

## Serena memory maintenance

After making a code or configuration change, explicitly review whether the completed work changes durable project knowledge.

Update Serena memories when the change:
- makes an existing memory inaccurate or incomplete
- introduces new stable architecture or component boundaries
- introduces or changes project-wide conventions
- changes build, test, development, deployment, or operational workflows
- changes authentication or authorization invariants
- introduces important integration behavior or cross-component contracts
- introduces persistent operational assumptions
- establishes other stable, non-obvious knowledge that future agents would otherwise need to rediscover

Do not update memories for:
- routine dependency/version bumps
- lockfile changes
- formatting or mechanical refactors
- isolated bug fixes whose behavior is obvious from the code
- one-off implementation details
- transient task state
- facts that can be trivially recovered from a single source file

Before considering a task complete:

1. Check whether any Serena memory used during the task is now inaccurate or incomplete.
2. Check whether the implementation introduced durable project knowledge not currently represented in Serena memories.
3. Update the relevant existing memory when appropriate.
4. Create a new memory only when the knowledge is durable and no existing memory is an appropriate home.
5. If no durable project knowledge changed, do not write a memory merely to record that the task occurred.

A task is not complete if it leaves relevant Serena memories materially inconsistent with the implemented code.

<!-- SERENA:END -->
