# sv-org-create-copilot-skill

The bootstrap skill: it walks Copilot through authoring a **new** Copilot skill in this catalog, following the org's naming, frontmatter, and validation conventions. Use it first.

## Install

Copy `sv-org-create-copilot-skill.prompt.md` into your project's `.github/prompts/`, then invoke it in Copilot Chat with `/sv-org-create-copilot-skill`.

> Tip: clone this catalog repo and point Copilot at it, or copy the prompt file into the catalog checkout's own `.github/prompts/` so you can author new skills in place.

## What it does

Given a team, a short name, and a one-line purpose, it:

1. Resolves placement (`skills/common/` for org, else `skills/teams/<team>/`).
2. Names the folder `sv-{team}-{skill-name}` and the prompt file to match.
3. Checks the name isn't already taken.
4. Generates the `.prompt.md` (with `mode` + `description` frontmatter) and a `README.md`.
5. Validates naming, filename match, and non-empty description.

## Example prompts

- `/sv-org-create-copilot-skill` — then answer the team / name / purpose inputs.
- "Use the create-copilot-skill prompt to make a `summarise-pr` skill for the `sre` team that summarises an open PR's diff into release notes."

## Test evidence

> Pending — run it once against a real project and paste the prompt + resulting folder here.
