# Codex Skill Pack Template

This directory is a reusable skill pack.  
Keep this folder in a shared location and reference it from projects via `.agents/openai.yaml`.

## Included skills

- `plan-task`
- `implement-task`
- `verify-task`
- `fix-failure`

## How to use

1. Copy or install this pack to a shared place.
2. In each project, add skill path references in `.agents/openai.yaml`:
   - `../skills/plan-task`
   - `../skills/implement-task`
   - `../skills/verify-task`
   - `../skills/fix-failure`
3. Keep project-specific rules in `AGENTS.md` (not here).

## Authoring rules

- Keep `name`, `description`, and `path` in frontmatter and folder structure.
- Put workflow details in `SKILL.md` but stay minimal at first.
- If behavior must be customized per project, leave a TODO section in the skill or move that rule into project `AGENTS.md`.
