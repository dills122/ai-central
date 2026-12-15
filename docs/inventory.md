# Inventory

Scan root: `/Users/dsteele/repos`

Scan date: 2026-06-04

## Summary

| Category | Count | Source |
| --- | ---: | --- |
| Codex steering files | 17 | `footy-data-kit/.codex/steering`, `trove/.codex/steering` |
| `AGENTS.md` files | 10 | Project roots and app roots |
| Cursor rules | 13 | `breakerflow-platform/apps/cms/.cursor/rules` |
| Codex skills | 33 | `wap-labs/.codex/skills` |

## Collected Paths

### Codex Steering

- `collected/codex-steering/footy-data-kit/`
- `collected/codex-steering/trove/`

Notable reusable themes:

- repository scope and safe refactor boundaries
- JavaScript/ESM conventions
- data contracts and pipeline testing
- Angular architecture and coding standards
- accessibility, security/privacy, PWA/offline, Cloudflare platform

### AGENTS Files

- `collected/agents/footy-data-kit/AGENTS.md`
- `collected/agents/wap-labs/AGENTS.md`
- `collected/agents/wap-labs-spec-processing/AGENTS.md`
- `collected/agents/wap-labs-sentry-skills/AGENTS.md`
- `collected/agents/trove/AGENTS.md`
- `collected/agents/trove-bookmark-cleaner/AGENTS.md`
- `collected/agents/paylet/AGENTS.md`
- `collected/agents/breakerflow-platform-cms/AGENTS.md`
- `collected/agents/angular-mat-tailwind-starter/AGENTS.md`
- `collected/agents/collatix/AGENTS.md`

Notable reusable themes:

- purpose and priority framing
- architecture boundaries
- contract-first files
- branch and commit policy
- useful local commands
- framework-specific implementation standards

### Cursor Rules

- `collected/cursor-rules/breakerflow-platform-cms/`

Files cover Payload CMS development, access control, fields, hooks, endpoints, adapters, queries, components, plugins, and security-critical rules.

### Codex Skills

- `collected/codex-skills/wap-labs/`

High-value reusable skills include:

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

## Things Not Collected Yet

- AI files below ignored dependency folders.
- Generic repository docs unless they were in known AI context locations.
- Temporary third-party skill dumps under `wap-labs/tmp`; these should be reviewed separately before importing because provenance and licensing may differ.

## Security Testing Promotion — 2026-09-14

The `security-testing` bundle promotes four focused workflows. Original AI Central skills cover
state recovery, secret boundaries and race/TOCTOU testing using requirements from the reviewed
Session Chat evidence and cross-project assessment. The protocol-fuzzing skill substantially
adapts Claude-Red's selected MIT fuzzing workflow. No historical collected files changed.

Source revisions, reviewed source paths, installed file inventories and adaptation decisions:
[security-skill-provenance.json](security-skill-provenance.json). Bundle/templating and maintenance:
[Security testing skills](security-skills.md). The ignored upstream review clone is
`external/claude-red-review-24d7968/`; installed skills do not depend on it.

## Promoted Infrastructure Steering

- `templates/steering/infrastructure-opentofu-steering.md` is a normalized, provider-neutral
  starter for OpenTofu lifecycle, state, secret, CI, recovery, and network-safety rules.
- The `infra` bundle supplies the reviewed `terraform-skill` procedural workflow and now carries
  its Apache-2.0 license into installed project copies.
- Raw provider configuration, state, plans, backend inputs, tfvars, and secrets are excluded.

### Focused Wap Labs Refresh — 2026-07-26

Feature-source provenance:

- repository: `dills122/wap-labs`
- branch: `codex/inf-101-opentofu-steering-followup`
- commit: `acee3c772f885d957dc85d7d116fa08c73d3e2f8`
- review: draft PR `dills122/wap-labs#441`
- base checkpoint: merged INF-101 commit `26d50a88`
- status at collection: feature source under review; not represented as landed `main`

Collected through a temporary project-name-preserving allowlist root with
`scripts/collect-ai-context.sh`:

- `collected/misc/wap-labs/AGENTS.md`
- `collected/misc/wap-labs/.codex/steering/infrastructure-opentofu-steering.md`

Only these two AI-context files were collected. The source tree's implementation HCL, workflows,
runtime backend inputs, generated artifacts, state, plans, tfvars, and credentials were not copied.

### Focused Reef Review — 2026-07-31

Review provenance:

- repository: `dills122/reef`
- local path: `/Users/dsteele/repos/reef`
- branch: `master`
- commit: `7237004deb087bff802bb7c60a9c49ecf4187750`
- worktree status at review: clean

Reef's AI entrypoints and canonical `docs/steering/` tree were reviewed locally. The source is
dominated by trading, matching, simulation, settlement, and Reef-specific architecture, so those
files are not retained under `collected/` or installed into other projects.

Promoted from the review:

- `templates/steering/kotlin-jvm-steering.md`, rewritten as a project-neutral Kotlin/JVM starter for
  Gradle builds, toolchains, modules, language design, coroutines, optional external boundaries,
  compatibility, and layered tests;
- the `kotlin-jvm` scaffold profile and automatic detection for Kotlin source or Gradle Kotlin DSL;
- the concise `kotlin-jvm-engineering` skill and automatically detected `jvm` bundle.

Not promoted:

- trading, order, matching, settlement, market-data, simulation, or Reef service ownership;
- Reef paths, commands, package names, framework choices, contracts, throughput claims, and storage
  architecture;
- domain-driven, event-driven, messaging, persistence, or service-layer patterns as universal JVM
  requirements.

### Cross-Repository Refresh — 2026-07-31

A broader refresh reviewed 44 local checkout directories whose GitHub origin belongs to `dills122`.
Wap Labs, Forage, Capsule Corp, and Liars Dice contained useful ideas, but their committed AI files
also carry project architecture, product rules, and repository commands. Those raw files remain in
their originating repositories rather than being copied into AI Central.

The review promoted normalized Rust and shell/scripting steering profiles and expanded the
collector's recognized AI locations. Source commits, dirty-worktree handling, exclusions, and
future candidates are documented in `docs/repository-ai-context-audit-2026-07-31.md`.

### Swift/macOS Steering — 2026-12-14

`templates/steering/swift-macos-steering.md` and the explicit `swift-macos` profile were distilled
by the owner's approval from the Swift/macOS standards, core tenets, and review checklist that two
of the owner's local macOS projects each maintained. The source documents are private and are not
retained under `collected/`.

Promoted: package layering with a SwiftUI-free core, Swift 6 strict concurrency and documented
escape hatches, the SwiftUI model/presentation/view split, body purity, stable identity, keyboard
and destructive-action rules, plain-words errors, accessibility, testing with injected clocks and
fakes, dependency policy, style, generally applicable pitfalls, a pre-UI-change checklist, and a UI
process (stock controls until the owner approves a design, design note first, owner click-check per
stage, "[unverified] on a real Mac").

Not promoted: project names, paths, issue and PR numbers, version-control oracle, daemon, updater,
launchd, signing, and security-boundary rules, and other project-specific decisions.

### Strict Language Steering Research — 2026-07-31

A separate primary-source review strengthened every currently bundled language steering template:
JavaScript/TypeScript, Kotlin/JVM, Rust, and POSIX shell. The review introduced a dedicated detected
JavaScript/TypeScript profile, made `base` language-neutral, aligned the templates around strict
enforcement and verification sections, and added cross-install regression coverage.

Sources, decisions, and future-profile criteria are documented in
`docs/language-steering-research-2026-07-31.md`.

### .NET Clean Architecture Review — 2026-08-24

The `ardalis/CleanArchitecture` full and minimal templates were reviewed at commit
`fbdc0951879f5e8dca1bebc273d4b28cb2934469`. The review promoted an explicit
`dotnet-clean-architecture` steering profile and an adapted `dotnet-architecture` skill. The ignored
review clone is `external/ardalis-cleanarchitecture`; no upstream application source was vendored.
See `docs/dotnet-clean-architecture-review-2026-08-24.md` for provenance and decisions.
