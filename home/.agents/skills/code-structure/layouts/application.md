# Application Directory Layout

When writing application code (servers, CLIs, daemons, workers, or other non-frontend applications—new projects, or existing code sitting flat in one directory without an established structure), organize directories at the source root (project root, or `src/` when the toolchain requires it) by role:

- `etc/`: initial configuration
- `ctl/`: core application actions and behavior—controllers, use-cases, commands, jobs, and API handlers; actual work happens here, calling `model/` and `lib/<kind>/` directly
  - For HTTP/API endpoints, mirror static path segments as nested directories (e.g. `/a/dev` → `ctl/a/dev/`, `/a/zbgw` → `ctl/a/zbgw/`); keep path parameters (e.g. `:id`) in handler/file logic rather than directory names
  - For non-API actions (CLIs, workers, daemons, internal workflows), nest directories by domain/command/action hierarchy (e.g. `ctl/<domain>/<action>/`)
- `model/`: DB / data models
- `lib/`: supporting and reusable modules (everything outside `ctl/` and `model/`), split into subdirectories by kind/purpose (`lib/<kind>/`, e.g. `conv`, `file`, `logg`, `session`, `time`); do not put loose files in `lib/` root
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

- Place actual application behavior/actions/handlers in `ctl/`, DB/data logic in `model/`, and supporting/reusable modules (non-action, non-DB) in `lib/<kind>/` even when only one action or endpoint uses them.
- Create `ctl/<path>/` (nested route or action segments) and `lib/<kind>/` directories even when they start with a single file; do not flatten `ctl/` segment chains or `lib/<kind>/` directories.
