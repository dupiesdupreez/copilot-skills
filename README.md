# Copilot skills

Central repository for **GitHub Copilot** agent skills used across teams.

Each skill is a folder containing a Copilot **prompt file** (`*.prompt.md`) — and optionally an **instructions file** (`*.instructions.md`). You copy the relevant file(s) into a project's `.github/` paths, where Copilot loads them.

> Unlike Cursor/Claude Code (one `SKILL.md` per folder, loaded from a skills directory), Copilot loads individual files from `.github/`. So a catalog entry here is a folder for docs + versioning; the unit Copilot actually runs is the `.prompt.md` inside it.

## Layout

| Path | Purpose |
|------|---------|
| `skills/common/` | Org-reviewed skills shared for all teams (`sv-org-*`) |
| `skills/teams/<team>/` | Team sandbox — draft and test skills before org-wide use |
| `skills/templates/` | Scaffold only; do not copy to production |

## How Copilot loads these

| File | Copy to | Copilot behaviour |
|------|---------|-------------------|
| `<name>.prompt.md` | `.github/prompts/<name>.prompt.md` | Invokable in chat with `/<name>`. The "skill". |
| `<name>.instructions.md` | `.github/instructions/<name>.instructions.md` | Always-on, path-scoped via `applyTo` glob. |
| (repo-wide rules) | `.github/copilot-instructions.md` | Always applied to every request. |

Enable prompt/instructions files in VS Code via the `chat.promptFiles` setting (on by default in recent builds).

### Prompt file frontmatter (`.prompt.md`)

```markdown
---
mode: agent          # ask | edit | agent
description: One line — what the skill does and when to use it.
tools: []            # optional: tools the agent may use (agent mode)
model: ''            # optional: pin a model
---

Instructions for Copilot go here. Reference inputs with ${input:name},
the open file with ${file}, or the selection with ${selection}.
```

### Instructions file frontmatter (`.instructions.md`)

```markdown
---
applyTo: "**"        # glob: which files this applies to
description: One line.
---
```

## Using this repo

1. **Copy** the `.prompt.md` (and any `.instructions.md`) into your project's `.github/` paths above.
2. **Prefer small, focused skills** so teams adopt only what they need.
3. Start with [`skills/common/sv-org-create-copilot-skill/`](skills/common/sv-org-create-copilot-skill/) — it walks Copilot through authoring a new skill that follows these conventions.

## Naming & validation

- Skill folder names follow **`sv-{team}-{skill-name}`** (kebab-case); common skills use `sv-org-{skill-name}`.
- The `.prompt.md` filename matches the folder name.
- `description` frontmatter exists and is non-empty.
- Folder names are unique across the repository.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the contribution and promotion flow.
