---
mode: agent
description: >-
  Scaffold only. Copy this folder, rename it to sv-{team}-{skill-name}, rename
  this file to match, and replace this description with one line: what the skill
  does and when Copilot should use it.
tools: []
---

# Skill title

> **Naming:** skills use `sv-{team}-{skill-name}` (kebab-case), e.g. `sv-sre-summarise-pr`.
> Place new team skills under `skills/teams/<team>/`; promote to `skills/common/` once
> org-reviewed. Do not ship this template as-is.

Imperative instructions to Copilot go here. Keep the skill focused — one job.

## When to use

- Bullet list of trigger scenarios.

## Steps

1. ...
2. ...

## Inputs

Use `${input:label:prompt}` for required inputs, `${file}` for the open file, and
`${selection}` for the current selection. Reference other files with relative
Markdown links.
