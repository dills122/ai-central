# AI Central installation options

[Back to the project overview](../README.md)

[Guided setup](#guided-project-setup) · [Copy or link](#copy-or-link-mode) · [Bundle installation](#individual-bundle-installation) · [Worktrees](#codex-managed-worktrees) · [APM](#agent-package-manager)

## Retrieving Skills And Steering

### Guided Project Setup

Use the guided entrypoint when you want both repository steering and skill recommendations:

```sh
./scripts/setup-ai-context.sh /path/to/project
```

For repeatable automation, accept detected recommendations or provide explicit selections:

```sh
./scripts/setup-ai-context.sh /path/to/project --yes
./scripts/setup-ai-context.sh /path/to/project \
  --profiles base,javascript-typescript,frontend-design \
  --bundles core,frontend,delivery \
  --yes
```

### Copy Or Link Mode

Copy mode places independent copies in the target repository and is the default. Link mode keeps
reusable content connected to the AI Central checkout, which is convenient for testing and
centrally managed local projects:

```sh
./scripts/setup-ai-context.sh /path/to/project --yes --mode link
```

See [Link mode](link-mode.md) for portability and versioning trade-offs.

### Individual Bundle Installation

Use the bundle installer when the project already has steering or needs only skills:

```sh
./scripts/install-skill-bundle.sh /path/to/project --bundle core
./scripts/install-skill-bundle.sh /path/to/project --bundle documentation --mode link
./scripts/install-skill-bundle.sh /path/to/project \
  --bundle none \
  --skills pnpm,hallmark-design
```

Bundle flags may be comma-separated or repeated. Exact selectors are resolved after the union of
all selected bundles, so they can trim a broad bundle or assemble a small bespoke set without
changing the shared bundle catalog. See [Skill bundles](skill-bundles.md) for selector and
safe-sync details.

Audit an existing installation with:

```sh
./scripts/audit-ai-context.sh /path/to/project
```

### Codex-Managed Worktrees

When project context is intentionally kept in local Git exclusions, install a local Git hook
to seed it synchronously into new worktrees:

```sh
/path/to/ai-central/scripts/install-worktree-context-hook.sh /path/to/primary-checkout
```

Use `--dry-run` to preview, and explicitly add `--replace-hook` if a hook already exists.
Keep the Codex Local Environment setup command as an idempotent fallback:

```sh
/path/to/ai-central/scripts/setup-codex-worktree.sh "$PWD"
```

For Code Context Engine projects, append `--cce` to reuse the primary checkout's embedding cache
and prepare an independent worktree index. See [CCE worktree seeding](cce-worktrees.md).

Before indexing, seed the reusable CCE ignore policy with
`scripts/seed-cce-ignore.sh /path/to/project --dry-run`, or add `--cce-ignore` to guided setup.
It covers common framework/build caches and test output, preserves existing policy, and flows
into new worktrees through the CCE seeder. See [CCE ignore policy](cce-ignore.md).

The setup wrapper mirrors only allowlisted agent instructions, skills, steering, and Codex agent
definitions from the primary checkout. It preserves real files versus symlinks and never overwrites
worktree-owned paths. See [Codex worktree context](codex-worktree-context.md).

### Agent Package Manager

Every bundle has a generated [Microsoft Agent Package Manager](https://microsoft.github.io/apm/)
package:

<!-- x-release-please-start-version -->
```sh
apm install dills122/ai-central/packages/apm/core#v0.2.0 --target agent-skills
apm install dills122/ai-central/packages/apm/orchestration#v0.2.0 --target agent-skills
```
<!-- x-release-please-end -->

Replace `core` or `orchestration` with any bundle listed above. APM installs skills only; use the
guided shell setup when you also need steering profiles or `.codex/skills` compatibility links.
Use `#main` only when deliberately evaluating unreleased changes.
For an exact APM-managed project selection, generate a direct-dependency manifest from the same
bundle and skill selectors. The generator uses the matching release tag when run at a release
commit, otherwise the current commit SHA; it pins the `agent-skills` target by default:

```sh
./scripts/generate-apm-selection.sh \
  --bundle core,frontend-tooling \
  --skills hallmark-design \
  --skip-skills vite,vitest,turborepo,vitepress,slidev \
  --name my-project-ai-context \
  --targets agent-skills \
  --output /path/to/project/apm.yml
```

See [Agent Package Manager integration](apm.md) for exact composition, lockfiles, safe APM
pruning, aliases, and audit behavior. See [Release and versioning workflow](releases.md) for
release automation and downstream update policy.

## Selecting individual skills

Broad bundles can be tailored by installed skill name without defining a new bundle:

```sh
./scripts/setup-ai-context.sh /path/to/project \
  --yes \
  --bundles core,frontend-tooling,hallmark \
  --skip-skills vite,vitest,turborepo,vitepress,slidev \
  --mode link \
  --sync \
  --dry-run
```

Remove `--dry-run` after reviewing the exact creates, links, skips, and removals. `--sync` is
available only in link mode and removes only deselected symlinks proven to point at the current
AI Central checkout; it never deletes real skill directories or copied skills.

## Developing AI Central

Fork or clone the repository, make small changes in the appropriate reusable layer, and run the
full local check:

```sh
git clone https://github.com/dills122/ai-central.git
cd ai-central
./scripts/check.sh
```

Useful development checks include:

```sh
./scripts/setup-ai-context.sh /path/to/project --yes --dry-run
./scripts/setup-ai-context.sh /path/to/project --yes --mode link --dry-run
./scripts/install-skill-bundle.sh /path/to/project --bundle core
./scripts/check-apm.sh
```

When contributing:

- treat `collected/` as historical source material rather than editing it directly;
- put reusable guidance in `templates/`;
- use placeholders such as `{{PROJECT_NAME}}` for project-specific values;
- keep shell helpers POSIX `sh` compatible unless a stronger shell is justified;
- preserve non-overwriting scaffold behavior; and
- record provenance, licenses, and promotion decisions for imported or adapted skills.

See [Contributing](../CONTRIBUTING.md) and [Template authoring](template-authoring.md) before
adding or promoting reusable material.

## Appendix: Further Reading

### Setup And Distribution

- [Setup CLI](setup-cli.md)
- [Link mode](link-mode.md)
- [Codex worktree context](codex-worktree-context.md)
- [Scaffold profiles](scaffold-profiles.md)
- [Skill bundles](skill-bundles.md)
- [Agent Package Manager integration](apm.md)
- [Release and versioning workflow](releases.md)
- [CI](ci.md)

### Authoring And Governance

- [Contributing](../CONTRIBUTING.md)
- [Template authoring](template-authoring.md)
- [Template taxonomy](template-taxonomy.md)
- [External source policy](external-source-policy.md)
- [Skill attribution](skill-attribution.md)
- [Third-party notices](../THIRD_PARTY_NOTICES.md)
- [Security policy](../SECURITY.md)

### Inventory, Decisions, And History

- [Project history](project-history.md)
- [Inventory](inventory.md)
- [Collection workflow](collection-workflow.md)
- [Reuse candidates](reuse-candidates.md)
- [External skill review](external-skill-review.md)
- [Context-management audit (2026-07)](context-management-audit-2026-07.md)
- [Repository AI-context audit (2026-07-31)](repository-ai-context-audit-2026-07-31.md)
- [Workflow skill audit and bundle decision (2026-08-12)](workflow-skill-audit-2026-08-12.md)
- [Language steering research (2026-07-31)](language-steering-research-2026-07-31.md)
- [.NET steering research (2026-08-15)](dotnet-steering-research-2026-08-15.md)
- [.NET Clean Architecture review (2026-08-24)](dotnet-clean-architecture-review-2026-08-24.md)
