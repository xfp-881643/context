---
name: code-structure
description: >
  Keeps code split by responsibility while writing it: one responsibility per
  file, role-based directories (`etc`, `ctl`, `model`, `lib`) for server code
  and feature directories otherwise, no catch-all files. Use whenever writing or
  adding code (features, modules, components, handlers, scripts), deciding
  where new code goes, or when a file is growing large. Also covers
  reorganizing existing files/folders (plan first) and module split/merge
  decisions.
---

# Code Structure

Goal: no file that holds everything. Split code by responsibility as you write it, using role-based directories for server code and feature directories otherwise.

## Server Directory Layout

When writing server code (new server projects, or existing code sitting flat in one directory without an established structure), organize directories at the source root (project root, or `src/` when the toolchain requires it) by role:

- `etc/`: initial configuration
- `ctl/`: API handlers, mirroring static endpoint path segments as nested directories (e.g. `/a/dev` → `ctl/a/dev/`, `/a/zbgw` → `ctl/a/zbgw/`); keep path parameters (e.g. `:id`) in handler/file logic rather than directory names
- `model/`: DB / data models
- `lib/`: everything else, split into subdirectories by kind/purpose (`lib/<kind>/`, e.g. `conv`, `file`, `logg`, `session`, `time`); do not put loose files in `lib/` root
- `static/`: static assets (when needed)

Example:
```text
├── ctl
│   └── a
│       ├── dev
│       └── zbgw
├── etc
├── lib
│   ├── bindata
│   ├── conv
│   ├── echo
│   ├── file
│   ├── hashids
│   ├── inet
│   ├── logg
│   ├── maps
│   ├── pkg
│   ├── qtk
│   ├── rand
│   ├── session
│   ├── slice
│   ├── sys
│   └── time
├── model
└── static
```

For server code, create `ctl/<route>/` and `lib/<kind>/` directories even when they start with a single file, and do not flatten route chains or `lib/<kind>/` directories.

## While Writing Code

### 1. Place before you write
Before adding code, decide its home:
1. If the project already has an established directory structure, follow it (inspect sibling directories). If the project is new, or existing files sit flat in one directory without structured separation, place new code using the defaults below without relocating unrelated existing files.
2. For server code, place files using **Server Directory Layout** above.
3. For non-server code, name the feature or responsibility (e.g. `orders`, `auth`, `csv-export`). If that feature has a directory, put the code there; if not and it will have 2+ files, create one directory named after the feature. A single-file feature needs no directory; place it next to its closest related code.

### 2. One file, one responsibility
A file holds one cohesive unit: one feature's logic, one component, one route/handler group, one data-access module, or one feature's types.

Split into separate files when any of these holds:
- The file would contain 2+ features that change for different reasons.
- Layers are mixed: UI/transport (HTTP handler, CLI, component), business rules, and persistence/external I/O in one file.
- A helper, type, or constant block is used independently of the rest of the file.
- The file passes ~300 lines of authored code. Stop and split by responsibility, unless it is one cohesive unit (a state machine, a parser, a lookup table); then state why it stays whole.

Split by responsibility, never by line count alone: `part1.ts` or `helpers2.go` are wrong names.

### 3. Group similar things together
- For server code, place DB logic in `model/` and non-API/non-DB modules in `lib/<kind>/` even when only one endpoint uses them.
- For non-server code, keep a feature's files (logic, types, helpers, and tests where the toolchain allows) in its directory; move code to a shared directory only when 2+ features use it, and name the directory by purpose (`date-format/`, `http-client/`), never `utils/`, `common/`, `misc/`, or `helpers/`.
- For non-server code, prefer feature-first directories (`orders/`, `users/`) over type-first ones (`controllers/`, `services/`, `models/`) unless the project already uses type-first or the framework requires it.
- Flatten needless nesting (a directory holding one file, or a chain of single-child directories), except server `ctl/<route>/` paths and `lib/<kind>/` directories.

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
