# Agent guide

This repo is a **catalog** of GitHub Copilot skills. Nothing here is loaded automatically — files must be copied into a project's `.github/` paths before Copilot uses them.

## Where skills live

- `skills/common/sv-org-*/` — org-reviewed, shared.
- `skills/teams/<team>/sv-<team>-*/` — team sandboxes (work in progress).
- `skills/templates/` — scaffold only; never ship as-is.

## Anatomy of a skill folder

```
sv-{team}-{skill-name}/
├── {skill-name}.prompt.md         # the Copilot skill (required)
├── {skill-name}.instructions.md   # optional always-on rules
└── README.md                      # purpose, example prompts, test evidence
```

## Install paths (per project)

| File | Destination |
|------|-------------|
| `*.prompt.md` | `.github/prompts/` |
| `*.instructions.md` | `.github/instructions/` |
| repo-wide rules | `.github/copilot-instructions.md` |

## When asked to create a skill

Use the [`sv-org-create-copilot-skill`](skills/common/sv-org-create-copilot-skill/) skill — it encodes the conventions below. In short:

1. Pick a folder under `skills/teams/<team>/` (or `skills/common/` if org-wide).
2. Name it `sv-{team}-{skill-name}`; the `.prompt.md` filename matches.
3. Fill frontmatter (`mode`, `description`, optional `tools`/`model`).
4. Write focused, imperative instructions. Use `${input:...}`, `${file}`, `${selection}` for inputs.
5. Add a `README.md` with purpose + example prompts.
