---
mode: agent
description: Scaffold a new GitHub Copilot skill in this catalog that follows org conventions (folder naming, prompt-file frontmatter, README, validation).
tools: ['codebase', 'editFiles']
---

# Create a Copilot skill

You are scaffolding a new skill in the **copilot-skills** catalog. Produce a complete, convention-compliant skill folder. Work in steps; ask only for what you cannot infer.

## Inputs

- Team: `${input:team:Which team owns this skill? Use "org" for a shared/common skill.}`
- Skill name: `${input:name:Short kebab-case name, e.g. "summarise-pr" (no sv- prefix).}`
- Purpose: `${input:purpose:One sentence — what the skill does and when Copilot should use it.}`

## Steps

1. **Resolve placement.**
   - If team is `org` → folder lives in `skills/common/`.
   - Otherwise → `skills/teams/<team>/`.
   - Folder name = `sv-<team>-<name>` (kebab-case). For `org`, that's `sv-org-<name>`.
   - The `.prompt.md` filename **must match the folder name**.

2. **Check for collisions.** Search the repo for an existing folder with the same `sv-<team>-<name>` name. If one exists, stop and report it — names must be unique across the catalog.

3. **Pick a `mode`** for the prompt file:
   - `agent` — multi-step tasks, tool use, file edits across the workspace (default).
   - `edit` — focused code edits to known files.
   - `ask` — questions / explanations, no edits.

4. **Create the skill folder** with these files:

   `sv-<team>-<name>/sv-<team>-<name>.prompt.md`:
   ```markdown
   ---
   mode: <agent|edit|ask>
   description: <purpose — one line, non-empty>
   tools: []        # optional; only for agent mode
   ---

   # <Title>

   <Imperative instructions to Copilot. Keep it focused — one skill, one job.>

   ## When to use
   - <trigger scenarios>

   ## Steps
   1. ...

   <Use ${input:label:prompt} for required inputs, ${file} for the open file,
   ${selection} for the current selection. Reference other files with relative
   Markdown links.>
   ```

   `sv-<team>-<name>/README.md`:
   ```markdown
   # sv-<team>-<name>

   <Purpose.>

   ## Install
   Copy `sv-<team>-<name>.prompt.md` into your project's `.github/prompts/`, then
   invoke it in Copilot Chat with `/sv-<team>-<name>`.

   ## Example prompts
   - `/sv-<team>-<name> ...`

   ## Test evidence
   <Prompt(s) run and the observed result.>
   ```

5. **Validate before finishing.** Confirm:
   - Folder name matches `sv-<team>-<name>` and is unique.
   - `.prompt.md` filename matches the folder name.
   - `description` is present and non-empty.
   - `mode` is one of `ask` / `edit` / `agent`.

6. **Report** the created path, how to install it (`.github/prompts/`), and how to invoke it (`/sv-<team>-<name>`). Remind the user that team skills can be promoted to `skills/common/` once org-reviewed.

## Notes

- Default new skills to a **team** folder unless the user explicitly wants `org`/common.
- Prefer small, single-purpose skills over large multi-purpose ones.
- If the skill needs always-on, path-scoped rules instead of an on-demand prompt, create a `sv-<team>-<name>.instructions.md` with `applyTo` frontmatter instead of (or alongside) the prompt file.
