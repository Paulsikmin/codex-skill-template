# AGENTS.md

## Goal
- Resolve user requests through plan -> implement -> verify cycles.
- Keep changes minimal and keep behavior stable.

## Working Loop
1. If scope is unclear, use `plan-task`.
2. Execute implementation using `implement-task`.
3. Run `verify-task` for checks.
4. If failure occurs, run `fix-failure`.
5. Repeat until Definition of Done is met.

## Definition of Done
- Requested behavior implemented.
- Relevant checks pass.
- No avoidable regressions.
- Risk notes documented.

## Repo Commands
- test: `npm test`
- lint: `npm run lint`
- typecheck: `npm run typecheck`

## Skill Pack Policy
- Use the shared pack at `../skills`.
- Add project-only exceptions in this file, not in shared packs.
