# agent-skills

Reusable [Agent Skills](https://agentskills.io/) shared across agent harnesses.

## Requirements

- [mise](https://mise.jdx.dev/) 2026.10.18 or newer
- Node.js 22.20 or newer (required by the [`skills`](https://www.npmjs.com/package/skills) CLI)

## Usage

```sh
mise trust
mise install
mise run install
```

`mise run install` installs every skill under `skills/` globally with the
`skills` CLI:

| Agent       | Location                                             |
| ----------- | ---------------------------------------------------- |
| Codex       | `~/.agents/skills/<name>/` (copy of this repository) |
| OpenCode    | `~/.agents/skills/<name>/`                           |
| Claude Code | `~/.claude/skills/<name>` → `~/.agents/skills/<name>` |

Installed skills are copies, not links to this repository. Run
`mise run install` again after editing, adding, or pulling skills.

Removing a skill from `skills/` does not uninstall it. Uninstall it explicitly:

```sh
mise exec -- skills remove --global <name> --yes
```

The CLI records installs in `~/.agents/.skill-lock.json` with the absolute path
of this checkout. Re-run `mise run install` after moving the checkout.

Telemetry of the `skills` CLI is disabled by `DO_NOT_TRACK` in `mise.toml`.

See [docs/conventions.md](docs/conventions.md) for how to write skills.
