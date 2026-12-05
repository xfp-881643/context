---
description: Coding discipline for scope pushback, simplicity, surgical changes, safety invariants, and verification.
---

# Coding Discipline

Solve the problem with the smallest complete, clean change. Defer to `code-structure` on file placement, responsibility splits, layouts, and single source of truth (SSOT).

## Before Writing

- **Question unjustified scope**: before implementing, push back on parts the real need does not justify. State assumptions explicitly; if multiple interpretations exist, present options instead of guessing silently.
- **Map full scope**: identify every caller, test, fixture, config, and export the change must reach, and check what could break for users (data loss or exposure, broken callers).
- **Reuse before adding**: search the codebase for existing helpers, components, constants, or patterns first. Prefer project conventions, then standard library/platform features, then installed dependencies. Never add a dependency for a few lines.

## While Writing

- **Minimum complete solution**: build only what is needed—no speculative features, options, wrappers, type conversions, config, boilerplate, or "for later" abstractions. Prefer deletion over addition.
- **No copy-paste to shrink a diff**: never duplicate shared constants, definitions, or logic just to touch fewer files; follow `code-structure` for shared modules and SSOT.
- **Surgical edits**: touch only what the task requires. Match existing style and keep existing comments intact. Do not refactor unrelated working code or delete pre-existing dead code unless asked (mention it instead). Remove imports, variables, and functions that your own changes leave unused.
- **Bug fixes**: grep every caller of the touched function before editing, and fix the root cause once in shared code.
- **Edge cases & shortcuts**: between equally simple options, pick the one correct on edge cases. Preserve error handling and validation when moving or merging code. Comment only non-obvious *why* in one line; mark known limits with `shortcut: <limit>, <when to upgrade>`.

## Naming

- **Local variables**: keep names at most 2 characters long.
- **Global variables**: keep names at most 15 characters long.

## Never Cut

Validation at trust boundaries, error handling that prevents data loss, security, accessibility, real-hardware calibration, or anything explicitly requested by the user.

## Verify & Report

- Define verifiable success criteria and run the relevant check (build, tests, or a focused test/assert for new non-trivial logic such as branches, loops, parsers, money/security, or new scripts).
- Update every caller, test, and fixture your change breaks.
- If anything was skipped, left unverified, or carries a risk the user must know, state it in one line at the end (omit if none).
