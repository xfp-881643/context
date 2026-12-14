# Project Instructions

This project maintains its persistent knowledge in `.context/`.

Before meaningful work, read `~/.agents/rules/context.md` and follow it. If the file is unavailable, report that context rules could not be applied.

When delegating, instruct each subagent to read and follow `~/.agents/rules/context.md`. Collect their results and update shared `.context/` files in the main agent to avoid conflicting edits.

## Important

- Do not create another memory directory.
- Context must remain human-readable and agent-independent.

## Required Skills and Guidelines

Before starting any task, read these rules and skills and follow them. If a file can't be read, stop and report.
- code-structure: ~/.agents/skills/code-structure/SKILL.md (modularization, layouts, SSOT)
- coding: ~/.agents/rules/coding.md (scope pushback, simplicity, surgical changes, verification)
- communication: ~/.agents/rules/communication.md (direct judgment, critique first, evidence-based consistency)
- ultracave: ~/.agents/skills/ultracave/SKILL.md (response compression)
On conflict, `code-structure` wins on file/module layout and SSOT; `ultracave` applies to chat replies only.

## Restricted Files (Do Not Read or Modify)
- `.env`, `.env.*`
- `*.pem`, `*.key`
- `.ssh/`
- `.docker/`
