# AI Central

Give coding agents a consistent starting point across projects. **Steering profiles** describe repository conventions, such as language rules and testing expectations. **Skill bundles** add workflows for planning, debugging, review and delivery.

Project instructions always take precedence. The installers skip existing files and directories.

## Quick start

From an AI Central checkout, preview the recommendations for your project.

```sh
./scripts/setup-ai-context.sh /path/to/project --yes --dry-run
```

Review the suggested profiles and bundles, then run guided setup. It prompts before installing anything.

```sh
./scripts/setup-ai-context.sh /path/to/project
```

For a smaller installation, install just the `core` bundle.

```sh
./scripts/install-skill-bundle.sh /path/to/project --bundle core
```

The default mode copies skills into `.agents/skills/` and creates compatibility links under `.codex/skills/`. Choose [link mode](docs/link-mode.md) to follow a local AI Central checkout.

## Choose a bundle

| Bundle | Skills | Use it for |
| --- | ---: | --- |
| `core` | 9 | Context, specifications, planning, TDD, review, debugging, source-driven work, and safe GitHub authentication |
| `orchestration` | 7 | Multi-agent planning, dispatch, independent review, traceability, handoffs, retained research, and reconciliation |
| `documentation` | 5 | Documentation drift, ADRs, READMEs, Mermaid, and C4 architecture |
| `delivery` | 7 | Incremental implementation, Git workflow, simplification, CI, self-evaluation, ship gates, and launch readiness |

`core` is the universal default. Add the other layers only when that work is in scope.

Browse the [bundle and profile directory](docs/bundle-directory.md) for specialist tools, language profiles and the template layout. Reserve the `all` bundle for inventory audits.

## Other ways to install

- [Select or skip skills](docs/installation-options.md#selecting-individual-skills) and preview link changes before syncing.
- [Set up Codex-managed worktrees](docs/installation-options.md#codex-managed-worktrees) or use [Agent Package Manager](docs/installation-options.md#agent-package-manager).
- See [installation options](docs/installation-options.md) for command examples and further reading.

## Contributing

Run `./scripts/check.sh` from the repository root. Add reusable guidance to [templates](templates) and preserve source attribution. Read the [contributor guide](CONTRIBUTING.md) and [development notes](docs/installation-options.md#developing-ai-central) before promoting material.
