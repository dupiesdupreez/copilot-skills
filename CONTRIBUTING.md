# Contributing

## Where to put a new skill

- **Team sandbox** — start in `skills/teams/<team>/`. This is the default for new work.
- **Common** — `skills/common/` is for skills that have been refined and org-reviewed. Promote here from a team folder once a skill proves broadly useful.

## Authoring a skill

The fastest path is to use the [`sv-org-create-copilot-skill`](skills/common/sv-org-create-copilot-skill/) skill in Copilot, which scaffolds a compliant folder for you. To do it by hand, copy [`skills/templates/sv-org-skill-template/`](skills/templates/sv-org-skill-template/) and:

1. Rename the folder to `sv-{team}-{skill-name}` (kebab-case).
2. Rename the `.prompt.md` to match the folder name.
3. Set `description` frontmatter (non-empty, one line: what it does + when to use).
4. Choose `mode`: `agent` (multi-step / tool use), `edit` (code edits), or `ask` (Q&A).
5. Write the instructions. Keep them focused — one skill, one job.
6. Update the `README.md` with purpose, example prompts, and test evidence.

## Validation rules

A PR must satisfy:

- Folder name follows `sv-{team}-{skill-name}` and is **unique** across the repo.
- The `.prompt.md` filename matches the folder name.
- `description` frontmatter exists and is non-empty.
- `mode` is one of `ask` / `edit` / `agent`.
- Any `.instructions.md` has a valid `applyTo` glob.

## Testing a skill

Before opening a PR, copy the file(s) into a real project's `.github/` paths and exercise the skill in Copilot Chat:

- `.prompt.md` → `.github/prompts/`, then invoke with `/<skill-name>`.
- `.instructions.md` → `.github/instructions/`.

Capture the prompt(s) you ran and the result in the skill's `README.md`.

## Promotion flow

```
skills/teams/<team>/   →   (refine + org review)   →   skills/common/
```

Overlapping team versions are often combined into a single `sv-org-*` skill during promotion.
