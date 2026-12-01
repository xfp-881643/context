---
name: code-structure
description: >
  Keeps code split by responsibility while writing it: one responsibility per
  file, dedicated directory layouts for server and Vue 3 projects and feature
  directories otherwise, no catch-all files. Use whenever writing or adding
  code (features, modules, components, handlers, scripts), deciding where new
  code goes, or when a file is growing large. Also covers reorganizing
  existing files/folders (plan first) and module split/merge decisions.
---

# Code Structure

Goal: no file that holds everything. Split code by responsibility as you write it, using dedicated directory layouts where defined (server, Vue 3) and feature directories otherwise.

## Project Directory Layouts

When writing code for a project type below (new projects, or existing code sitting flat without an established structure), read its layout guide before placing files:

| Project Type | Read |
|---|---|
| Server | `layouts/server.md` |
| Vue 3 | `layouts/vue3.md` |

## While Writing Code

### 1. Place before you write
Before adding code, decide its home:
1. If the project already has an established directory structure, follow it (inspect sibling directories). If the project is new, or existing files sit flat in one directory without structured separation, place new code using the defaults below without relocating unrelated existing files.
2. For server or Vue 3 projects, read and follow the matching guide in `layouts/` (`layouts/server.md`, `layouts/vue3.md`).
3. For other projects, name the feature or responsibility (e.g. `orders`, `auth`, `csv-export`). If that feature has a directory, put the code there; if not and it will have 2+ files, create one directory named after the feature. A single-file feature needs no directory; place it next to its closest related code.

### 2. One file, one responsibility
A file holds one cohesive unit: one feature's logic, one component, one route/handler group, one data-access module, or one feature's types.

Split into separate files when any of these holds:
- The file would contain 2+ features that change for different reasons.
- Layers are mixed: UI/transport (HTTP handler, CLI, component), business rules, and persistence/external I/O in one file.
- A helper, type, or constant block is used independently of the rest of the file.
- The file passes ~300 lines of authored code. Stop and split by responsibility, unless it is one cohesive unit (a state machine, a parser, a lookup table); then state why it stays whole.

Split by responsibility, never by line count alone: `part1.ts` or `helpers2.go` are wrong names.

### 3. Group similar things together
- When a layout in `layouts/` applies, follow its directory and placement rules (e.g. server `model/` and `lib/<kind>/`, Vue 3 `src/utils/` and role directories).
- For other projects, keep a feature's files (logic, types, helpers, and tests where the toolchain allows) in its directory; move code to a shared directory only when 2+ features use it, and name the directory by purpose (`date-format/`, `http-client/`), never `utils/`, `common/`, `misc/`, or `helpers/`.
- For other projects, prefer feature-first directories (`orders/`, `users/`) over type-first ones (`controllers/`, `services/`, `models/`) unless the project already uses type-first or the framework requires it.
- Flatten needless nesting (a directory holding one file, or a chain of single-child directories), except directories prescribed by an active layout in `layouts/` (such as server `ctl/<route>/` and `lib/<kind>/`, or Vue 3's standard subdirectories).

### 4. Don't over-split
- No file per tiny function; each file must make sense on its own.
- No barrel/index files, path aliases, or packages added only to shorten imports.
- No empty layer directories created for future use.

### 5. Existing large files
When the task touches a file that already mixes many features:
- Put the new feature's code in a new file in the right place instead of growing the old one.
- Do not reorganize the existing file as a side effect. Report it (path, mixed features, proposed split) and split it only when the user asks, using `references/file-reorganization.md`.

### 6. Before finishing
- [ ] Each new or changed file has one nameable responsibility.
- [ ] New files sit with related code; no new catch-all files or directories.
- [ ] Imports, build, and tests pass after splits; public import paths and runtime-discovered paths are unchanged.

## Framework & Toolchain Constraints

Follow framework-reserved paths, package visibility, and import/discovery rules before choosing paths.

## Other Tasks

| Task | Read |
|---|---|
| Reorganizing existing files/folders | `references/file-reorganization.md` (plan first; change nothing until approved) |
| Module boundaries, bounded contexts, splitting or merging modules | `references/module-boundaries.md` |
