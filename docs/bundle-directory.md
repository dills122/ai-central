# AI Central bundle and profile directory

[Back to the project overview](../README.md)

[Recommended layers](#recommended-layers) · [Specialist bundles](#specialist-bundles) · [Steering profiles](#steering-profiles) · [Storage](#how-content-is-stored)

## What Is Available

AI Central currently contains 146 reviewed reusable `SKILL.md` definitions. Related skills are
distributed as bundles so a project can expose only the capabilities it needs.

### Recommended Layers

| Bundle | Skills | Use it for |
| --- | ---: | --- |
| `core` | 9 | Context, specifications, planning, TDD, review, debugging, source-driven work, and safe GitHub authentication |
| `orchestration` | 7 | Multi-agent planning, dispatch, independent review, traceability, handoffs, retained research, and reconciliation |
| `documentation` | 5 | Documentation drift, ADRs, READMEs, Mermaid, and C4 architecture |
| `delivery` | 7 | Incremental implementation, Git workflow, simplification, CI, self-evaluation, ship gates, and launch readiness |

`core` is the universal default. Add the other layers only when that work is in scope.

### Specialist Bundles

| Bundle | Skills | Use it for |
| --- | ---: | --- |
| `node` | 1 | Installed Node package entry points, declarations, export conditions, subpaths, and static runtime API hints |
| `brevity` | 5 | Terse replies, help, commits, review comments, and context compression |
| `engineering` | 44 | Node package API inspection, architecture, APIs, CI, security, observability, migrations, performance, and shipping |
| `dotnet` | 8 | .NET architecture design/review plus official test-platform/filter execution and MSBuild diagnostics |
| `jvm` | 1 | Kotlin/JVM and Gradle implementation workflow |
| `rust` | 8 | Rust implementation, syntax, linting, debugging, security, Pest, and RON |
| `security-testing` | 4 | Opt-in recovery, secret-boundary, race/TOCTOU, and protocol-fuzzing workflows with evidence templates |
| `product` | 25 | Discovery, analytics, market research, GTM, product strategy, and code-to-PRD |
| `planning` | 2 | Lightweight and full persistent planning-file workflows |
| `frontend` | 12 | UI implementation, accessibility, browser testing, Playwright, performance, SEO, and Core Web Vitals |
| `frontend-tooling` | 6 | Vite, Vitest, pnpm, Turborepo, VitePress, and Slidev |
| `frontend-vue` | 8 | Vue, Nuxt, Pinia, Vue Router, VueUse, UnoCSS, and Vue testing |
| `hallmark` | 1 | Opt-in creative direction for distinctive pages, redesigns, audits, and design studies |
| `infra` | 1 | Terraform/OpenTofu review, debugging, state, CI, testing, security, and rollback |
| `writing` | 3 | Project-history research, technical story drafting, editing, and prose review |
| `workflow` | 13 | Architecture, handoffs, requirements, QA, documentation, OpenAPI, and React workflows |
| `all` | 149 installed names | Every bundle above, including compatibility aliases; useful for auditing only |

Some skills appear in more than one bundle, and a few older broad bundles expose historical
prefixed aliases. That is why bundle totals and installed names do not equal the number of source
definitions. See [Skill bundles](skill-bundles.md) for selection guidance and
[`packages/apm/`](../packages/apm) for exact generated package contents.

Use `--skills name-a,name-b` for exact additions after bundle expansion and
`--skip-skills name-c,name-d` for exact exclusions. Exclusions take precedence when the same name
appears in both options. The selectors use installed names such as `pnpm`, `hallmark-design`, or
`claude-playwright-review`, including any provenance prefix shown by the installed bundle.

### Steering Profiles

Profiles complement skills by installing durable repository guidance.

| Profile | Covers |
| --- | --- |
| `base` | Generic `AGENTS.md`, testing expectations, and repository policy |
| `javascript-typescript` | JavaScript, TypeScript, Node.js, browser, typing, async, dependency, security, and verification guidance |
| `angular` | Angular architecture and implementation guidance |
| `dotnet-csharp` | C#/.NET SDK, MSBuild, nullable/analyzers, APIs, async, dependencies, security, and verification |
| `dotnet-clean-architecture` | Explicit Clean/ports-and-adapters architecture boundaries, vertical slices, transactions, events, evolution, and architecture tests |
| `dotnet-aspnetcore` | ASP.NET Core HTTP boundaries, hosting, security, resilience, health, and integration tests |
| `dotnet-efcore` | EF Core context ownership, queries, transactions, migrations, deployment, and provider-realistic tests |
| `dotnet-orleans` | Orleans grains, scheduling, delivery, persistence, serialization, lifecycle, and multi-silo tests |
| `dotnet-aspire` | Aspire AppHost, ServiceDefaults, resources, secrets, telemetry, and deployment validation |
| `dotnet-opentelemetry` | .NET telemetry signal ownership, conventions, cardinality, privacy, export, and propagation |
| `dotnet-grpc` | Protobuf compatibility, gRPC deadlines, retry safety, channels, streams, transport, and interop |
| `kotlin-jvm` | Kotlin, Gradle, JVM toolchains, coroutines, APIs, compatibility, and testing |
| `rust` | Rust toolchains, ownership, APIs, unsafe code, dependencies, concurrency, and verification |
| `shell-scripting` | POSIX-first scripting, quoting, cleanup, portability, and safety boundaries |
| `frontend-design` | UI quality, accessibility, responsiveness, content hierarchy, and interaction states |
| `payload` | Payload CMS Cursor rules and implementation guidance |
| `infrastructure-opentofu` | State, secrets, plan/apply, recovery, lifecycle, and network-safety guidance |

The machine-readable profile and bundle registry is [`templates/catalog.json`](../templates/catalog.json).

For security-focused projects, see [Security testing skills](security-skills.md) for bundle
composition, evidence templates, provenance, evaluation, release pins, and safe updates.

## How Content Is Stored

AI Central keeps reusable material separate from historical source material:

| Location | Purpose |
| --- | --- |
| [`templates/`](../templates) | Reviewed, normalized steering and reusable templates |
| [`templates/skills/first-party/`](../templates/skills/first-party) | Skills authored for AI Central |
| [`templates/skills/imported/`](../templates/skills/imported) | Reviewed upstream skills retained substantially as published |
| [`templates/skills/adapted/`](../templates/skills/adapted) | Rewritten or condensed derivatives designed for portable use |
| [`packages/apm/`](../packages/apm) | Generated Agent Package Manager manifests for every bundle |
| [`collected/`](../collected) | Raw historical source material with provenance preserved |
| [`docs/`](.) | Setup, design, attribution, audit, and maintenance documentation |

Skills install canonically into `.agents/skills/<name>` in the target project. The shell
installers also create per-skill compatibility links under `.codex/skills/<name>` for older Codex
layouts. Existing files and directories are skipped rather than overwritten.
