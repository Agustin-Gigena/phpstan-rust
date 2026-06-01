# phpstan-rust — Agents Guide

This project uses the ralphex workflow for spec-driven development.

## Skills

- **spec-creator** — Use this skill (`.agents/skills/spec-creator/SKILL.md`) for writing specs, replacing the generic brainstorming skill. Follow the SPEC_TEMPLATE.md structure for all new specs.

## Workflow

1. Define requirements in `specs/` using the spec-creator skill
2. Run `ralph plan <scope>` to generate/update `IMPLEMENTATION_PLAN.md`
3. Run `ralph build` to implement the next task
4. Loop until `<promise>COMPLETE</promise>`
