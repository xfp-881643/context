# Vue 3 Directory Layout

When writing Vue 3 code (new Vue 3 projects, or existing code sitting flat without an established structure), organize directories as follows:

```text
├── public
└── src
    ├── assets
    │   ├── images
    │   └── styles
    ├── components
    ├── layouts
    │   └── components
    ├── pages
    ├── plugins
    │   ├── directive
    │   ├── property
    │   ├── store
    │   └── vuetify
    ├── utils
    │   └── feature
    └── views
```

## Directory Roles

- `public/`: static public files served as-is
- `src/assets/`: bundled static assets (`images/`, `styles/`)
- `src/components/`: reusable UI components
- `src/layouts/`: layout shells, with layout-specific components in `src/layouts/components/`
- `src/pages/`: page components
- `src/plugins/`: app plugins and global registrations (`directive/`, `property/`, `store/`, `vuetify/`)
- `src/utils/`: shared definitions, configuration data, and utilities (`feature/` for runtime-environment-specific code)
- `src/views/`: view components

## `src/utils/` File Organization

Split `src/utils/` files by responsibility rather than combining unrelated definitions in one file:

- `src/utils/const.ts`: constants and fixed strings
- `src/utils/menu.ts`: menu and route definitions
- `src/utils/<name>.ts`: create appropriately named files in `src/utils/` for:
  - Status values and code definitions
  - API-related definitions
  - Shared options and configuration data
  - Repeatedly used object and array data
- `src/utils/feature/`: runtime-environment-specific code (e.g. `dev.ts`, `prod.ts`)

## Placement Rules

- Keep `src/utils/` as a prescribed project directory (exempt from the generic no-`utils/` rule), with each file focused on one clear category above.
- Do not flatten prescribed subdirectories (`assets/images`, `assets/styles`, `layouts/components`, `plugins/<kind>`, `utils/feature`) even when they start with a single file.
