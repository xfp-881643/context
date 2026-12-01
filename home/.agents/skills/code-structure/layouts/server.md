# Server Directory Layout

When writing server code (new server projects, or existing code sitting flat in one directory without an established structure), organize directories at the source root (project root, or `src/` when the toolchain requires it) by role:

- `etc/`: initial configuration
- `ctl/`: API handlers, mirroring static endpoint path segments as nested directories (e.g. `/a/dev` → `ctl/a/dev/`, `/a/zbgw` → `ctl/a/zbgw/`); keep path parameters (e.g. `:id`) in handler/file logic rather than directory names
- `model/`: DB / data models
- `lib/`: everything else, split into subdirectories by kind/purpose (`lib/<kind>/`, e.g. `conv`, `file`, `logg`, `session`, `time`); do not put loose files in `lib/` root
- `static/`: static assets (when needed)

## Structure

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

## Placement Rules

- Place DB logic in `model/` and non-API/non-DB modules in `lib/<kind>/` even when only one endpoint uses them.
- Create `ctl/<route>/` and `lib/<kind>/` directories even when they start with a single file; do not flatten route chains or `lib/<kind>/` directories.
