# Reuse Candidates

## Security Testing Ingestion Review (2026-09-14)

The [security skill ingestion review](security-skill-ingestion-review-2026-09-14.md)
compares Claude-Red with AI Central's existing coverage and the current Capsule
Corp, Session Chat, Sandtable, and Safelet boundaries. The first ingestion batch now
promotes state recovery, secret-boundary testing, race/TOCTOU, and protocol fuzzing
through the opt-in `security-testing` bundle. Recovery, secret and race workflows use
original AI Central text; only fuzzing adapts the selected MIT upstream skill.
Each has a portable evidence asset and installed license. Source provenance and
file inventories are checked; copy/link ownership behavior and bounded model cases
are verified. See [management and remaining candidates](security-skills.md).
Capability authorization, CI trust, dependency integrity and agent/isolation boundaries
remain scoped follow-ups. Historical collected material and general bundle defaults
are unchanged; unresolved derivative checklist provenance is not bypassed.

## Reusable CCE Ignore Policy

A read-only scan of local project manifests, ignore files, and existing outputs exposed gaps in
CCE 0.4.26's default exclusions: framework caches, Rush/Heft intermediates, Swift `.build` trees,
test output, and nested working copies. Promote a conservative baseline in
`templates/cce/default.cceignore`, with a non-overwriting local-copy installer and opt-in guided
setup. Keep generated contracts, declarations, fixtures, and ambiguous `lib`/`types`/`artifacts`
paths available. Real CCE matcher checks cover the version's root-dot normalization behavior;
explicit root aliases are guarded against existing source-path collisions. Record scope and
tailoring guidance in [CCE ignore policy](cce-ignore.md). Collected source material is unchanged.

## AI Central Worktree Context Hook

`templates/worktree/context-post-checkout.sh` invokes the existing allowlisted context seeder
from Git worktree creation, independently of the Codex app's setup trigger. The installer
`scripts/install-worktree-context-hook.sh` preserves other hook commands and composes with the
CCE block using a shared installer. Context seeding precedes indexing in either install order.
External relative skill links are anchored to the source location so nested worktrees preserve
their shared context. This promotes lifecycle wiring without changing collected source material.

## CCE Worktree Context

`templates/worktree/cce-guidance.md` promotes checkout-binding and filesystem-authority rules for
Code Context Engine. `scripts/seed-cce-worktree.sh` implements reuse of content-keyed embeddings
through SQLite backup, followed by worktree-specific indexing. It integrates with the existing
setup wrapper through `--cce`. Cache-only reuse avoids inconsistent copies of independently
updated source search stores and keeps session history isolated. The companion hook template and
installer order seeding ahead of CCE's stock background checkout indexing while preserving other
hook commands. See [CCE worktrees](cce-worktrees.md).

## Promote To Templates

These are broadly reusable with placeholders:

- Repository scope and priorities
- Safe refactor boundaries
- Contract-first files
- Local command map
- JavaScript/TypeScript strict typing, ESM, boundary validation, async ownership, dependency, security,
  performance, and verification rules
- Testing and quality gates
- Angular coding standards
- Kotlin/JVM Gradle/toolchain alignment, project-fit module boundaries, language design, structured
  concurrency, compatibility, optional external boundaries, and layered testing
- Rust architecture, typed failures, contract/codegen discipline, bounded untrusted input,
  deterministic concurrency, and layered verification
- POSIX-first repository scripting, explicit interfaces, safe destructive boundaries, cleanup,
  portability, and representative-environment testing
- Payload CMS rules
- Branch and PR metadata expectations
- OpenTofu lifecycle boundaries: exact tool/provider pins, committed cross-platform locks,
  credential-free static checks, runtime-only backend configuration, protected plan/apply,
  state recovery, least-privilege ingress, and explicit live-operation authority
- C#/.NET SDK and MSBuild reproducibility, nullable/analyzer enforcement, public API compatibility,
  async/cancellation ownership, dependency auditing, serialization safety, and layered verification
- ASP.NET Core, EF Core, Orleans, Aspire, OpenTelemetry, and gRPC specializations selected from
  concrete project/package signals and composed with the shared C#/.NET baseline

## Keep As Source Reference

These are valuable, but should not be installed verbatim into most projects:

- `trove` product-specific bookmark cleanup steering
- `footy-data-kit` football data pipeline details
- `wap-labs` WAP emulator architecture and layer map
- Project-specific infrastructure paths, provider/region choices, state keys, ticket gates,
  hostnames, cost thresholds, and incident ownership
- `paylet` and app-specific AGENTS content until reviewed for private domain details
- Cursor rules that embed Payload-specific examples when the target project is not Payload

## Promote As Skills

These look useful across multiple repositories:

- `find-bugs`
- `gha-security-review`
- `property-based-testing`
- `differential-review`
- `variant-analysis`
- `coverage-analysis`
- `harness-writing`
- `create-prd`
- `release-notes`
- `sprint-plan`
- `user-stories`

Promoted as a first-party core skill:

- `github-keychain-auth`: use the existing macOS Keychain-backed GitHub CLI credential across
  projects outside the sandbox so short-lived sandbox credential state cannot invalidate the flow,
  prevent stale token environment variables from overriding it, and prohibit exposing or
  transferring the credential itself.

Promoted as a first-party Node tooling skill:

- `inspect-node-package-api`: resolves the installed package version and public entry points,
  traces declaration re-exports, distinguishes conditional and subpath exports, and provides static
  runtime export hints without importing dependency code. It lives in the auto-detected `node`
  bundle and the broader opt-in `engineering` bundle. A local skill and deterministic helper were
  chosen over MCP because inspection is project-local and one-shot; persistent indexing or
  cross-project symbol queries would be the threshold for revisiting an MCP server.

Promoted as a first-party engineering audit skill:

- `round-based-code-audit`: freezes a configurable repository scope, runs complete passes through
  distinct correctness, security, architecture, maintainability, operations, testing, and
  documentation lenses, and retains every candidate in one evidence ledger. A separate adversarial
  validation pass rejects false positives and reconciles duplicate root causes before any GitHub
  issue is drafted. Exact issue previews, existing-label mapping, duplicate searches, sensitive
  vulnerability handling, and an immediate approval gate keep external publication deliberate. It
  lives in the opt-in `engineering` bundle rather than the universal `core` bundle because a full
  repository audit is an explicit, potentially expensive workflow.

Promoted as first-party workflow skills after the 2026-08-12 cross-repository workflow audit:

- `independent-review`: separates a maintainer-facing author explanation from a brand-new task's
  evidence-backed review of both the implementation and its plan, caps review loops at three
  instances by default, and requires human approval before a heavy pivot can split or materially
  rescope the work;
- `orchestrated-delivery`: keeps a lead task responsible for requirements, dispatch contracts,
  reconciliation, and parent-level verification across agents or chats;
- `spec-traceability`: connects requirements and decisions to tasks, tests, evidence, and status;
- `session-handoff`: persists repo-neutral continuation state without making chat history canonical;
- `research-to-decision`: turns bounded investigation into cited, decision-ready repository output;
- `repository-doc-drift`: checks canonical documentation against code, tests, configuration, and
  recent history before making minimal corrections.

These are intentionally compact and first-party because the imported library already covers most
execution mechanics; the reusable gap was the contract between planning, delegation, independent
review, retained truth, and final integration. They are grouped into `orchestration` and
`documentation` rather than expanding the universal `core` bundle.

Promoted for evidence-bound technical storytelling:

- `project-story-miner`: builds a claim ledger and project timeline from repository evidence before
  prose drafting begins;
- `technical-blog-writer`: turns that evidence into a readable technical journey while separating
  fact, inference, and author recollection;
- `humanizer`: a compact adaptation of `blader/humanizer` used only as an optional final prose audit,
  with factual and technical precision taking precedence over stylistic smoothing.

These are grouped in the opt-in `writing` bundle so editorial guidance does not affect routine
engineering work.

Suggested next review question: decide whether these should live as Codex skills in this repo, a personal plugin, or just source material copied into target projects.

## Gaps To Fill

- Extend the project detector for `rush.json`, `go.mod`, Swift packages/Xcode projects,
  `.github/workflows`, and active monorepo manifests without letting archived nested apps create
  false positives.
- A merge/update mode that preserves local project additions instead of overwriting generated files.
- A provenance manifest with source path, hash, and last collected date for every raw file.
- Templates for Go, monorepos, CI, and security that are not tied to one project.
- Revisit a shell-installer project selection manifest after exact selectors and safe link sync
  have been exercised across several repositories. APM-managed projects can already generate an
  exact `apm.yml` and lockfile with `generate-apm-selection.sh`; a shell manifest would additionally
  need to record steering profiles, install mode, and a resolvable AI Central version without
  making local absolute paths portable state.
- Add slim named bundles only when repeated project selections demonstrate a stable shared policy;
  stack-shaped names such as `frontend-angular` or `frontend-tooling-pnpm` would otherwise duplicate
  what exact selectors now express and create another catalog to maintain.
- Define a source-identity and compatibility policy before deduplicating historical aliases. Bundle
  union is currently deduplicated by installed name; silently choosing one of multiple public names
  could break existing project prompts or references.

## Cross-Repository Refresh

The 2026-07-31 refresh is documented in
`docs/repository-ai-context-audit-2026-07-31.md`. It promoted:

- `templates/steering/rust-steering.md` and automatic `Cargo.toml` profile detection, alongside the
  existing Rust skill bundle;
- `templates/steering/shell-scripting-steering.md` as an explicit profile for repositories with
  substantial shared automation.

High-value candidates identified during local review for a later focused review:

- Capsule Corp's untrusted-execution and security-boundary guidance;
- Forage's local-first and privacy boundary guidance;
- Liars Dice Python/`uv`/`pytest` and deterministic simulation guidance, after its local-only AI
  files and research are committed upstream;
- Wap Labs' compliance-context retrieval and evidence-trust workflow.

## Reef Review

Reef keeps its current AI direction in `docs/steering/`, not only under `.codex/`. Those files were
reviewed locally but are not retained here because most of their content describes Reef's trading
domain and repository architecture rather than reusable JVM practice.

Promoted now:

- `templates/steering/kotlin-jvm-steering.md` and the `kotlin-jvm` profile. The normalized template
  retains general Kotlin/JVM and Gradle engineering rules while removing Reef paths, commands,
  framework choices, market concepts, and prescriptive domain architecture.
- `templates/skills/adapted/kotlin-jvm-engineering/` and the `jvm` bundle. Guided setup selects the
  profile and bundle together when Kotlin source or Gradle Kotlin DSL is detected.

Other Reef language, data, API, and architecture documents were not imported. Any future template
should start with a fresh domain-neutral review rather than copying those project policies.

## Swift And macOS Review (2026-12-14)

Two of the owner's macOS projects each carried their own Swift rules. The owner approved distilling
the project-neutral part into one shared profile:

- `templates/steering/swift-macos-steering.md` and the explicit `swift-macos` profile (not
  auto-detected, because `Package.swift` also appears in server and cross-platform packages).

Promoted: SwiftUI-free core layering, Swift 6 strict concurrency with documented escape hatches, the
model/presentation/view split, keyboard and destructive-action rules, plain-words errors,
accessibility, injected-clock and fake-based testing, dependency policy, a pre-UI-change checklist,
and an owner-approved-design UI process. Project names, paths, issue numbers, and project-specific
rules (version-control oracle, daemon, updater, launchd, signing, security boundaries) were not
promoted. The source documents are private; see `docs/inventory.md`.

## Strict Language Steering Review

The 2026-07-31 primary-source review is documented in
`docs/language-steering-research-2026-07-31.md`. It promoted:

- a separate, automatically detected `javascript-typescript` profile instead of installing
  JavaScript rules from the stack-neutral `base` profile;
- strict, consistently structured JavaScript/TypeScript, Kotlin/JVM, Rust, and POSIX shell
  templates covering reproducibility, maintainability, input and resource safety, dependencies,
  concurrency, performance, tests, and executable quality gates;
- regression checks that keep domain terminology out, require shared enforcement sections, verify
  direct and detected installation, and prevent JavaScript steering from leaking into pure Rust or
  base installations.

The templates use placeholders for repository commands and supported versions. They avoid imposing
frameworks, service layouts, product domains, or one universal architecture.

## Infrastructure And OpenTofu Review

The reusable infrastructure steering template promotes the common safety boundary rather than a
provider-specific stack. Review evidence came from active OpenTofu implementations in `wap-labs`,
`reef`, and `liars-dice-private`, plus Trove's steering-index and precedence model.

The normalized Wap source is preserved at
`collected/misc/wap-labs/.codex/steering/infrastructure-opentofu-steering.md`, collected on
2026-07-26 from feature commit `acee3c772f885d957dc85d7d116fa08c73d3e2f8` and draft PR
`dills122/wap-labs#441`. This is feature-source provenance, not a claim that the source was already
merged to `wap-labs` main at collection time.

Promoted:

- explicit ownership and environment/lifecycle boundaries;
- exact runtime/provider review and committed multi-platform dependency locks;
- backend capability verification, runtime-only backend inputs, state/plan encryption, locking,
  and recovery;
- credential-free static validation separated from protected plan/apply;
- default-deny ingress, bounded public services, safe bootstrap, and tested disable/rollback;
- non-overwriting installation, with repository guidance taking precedence over reusable skills.

Not promoted:

- project names, paths, regions, state keys, ticket IDs, budgets, and hostnames;
- local state as a general default for shared/durable infrastructure;
- unpinned CI actions, unattended destructive operations, or secret-bearing user data;
- assumptions that every S3-compatible backend supplies AWS S3 locking, versioning, or recovery.

## External Skill Sources

See `docs/external-skill-review.md` for recommendations from locally cloned upstream skill repositories.

Imported and adapted skills now live under `templates/skills/`. Attribution is maintained in `docs/skill-attribution.md` and `THIRD_PARTY_NOTICES.md`.

The 2026-08-15 .NET review imported seven official `dotnet/skills` test and MSBuild skills into the
detected `dotnet` bundle. Durable C#/.NET, ASP.NET Core, EF Core, Orleans, Aspire, OpenTelemetry, and
gRPC rules were written as separate project-neutral steering profiles. Source evidence and selection
boundaries are documented in `docs/dotnet-steering-research-2026-08-15.md`.

The 2026-08-24 `ardalis/CleanArchitecture` review added an explicit, framework-neutral
`dotnet-clean-architecture` steering profile and the `dotnet-architecture` skill. It promotes inward
dependency direction, proportionate single- versus multi-project boundaries, cohesive vertical
slices, domain/application/adapter ownership, transaction and event semantics, architecture tests,
and layered verification. It does not auto-detect architecture or require the upstream endpoint,
mediator, repository, result, specification, persistence, or hosting choices. Provenance and detailed
decisions are in `docs/dotnet-clean-architecture-review-2026-08-24.md`.

### `JuliusBrussee/caveman`

Why: Portable token-saving skills fit this repo's goal of reusable agent context across projects. The main `caveman` skill can be installed everywhere without running machine-wide hooks, while commit/review/help/compress skills give focused workflows for shorter outputs and lower context cost.

Integration status: imported upstream skills and agent presets under `templates/skills/imported/caveman/`; exposed portable skills through the `brevity` bundle. The upstream global installer, Claude Code hooks/statusline, and optional MCP shrink proxy are not scaffolded by default.
