---
description: UI implementation conventions, including visual marking of unimplemented placeholder components.
---

# UI Conventions

## Unimplemented Components

When a component is placed in a screen or layout but its behavior or content is intentionally not implemented yet, mark its background with a diagonal stripe pattern so unimplemented areas are immediately visible.

- **Scope**: Apply only to intentionally deferred or placeholder components. Never use this pattern to substitute for behavior requested in the current task.
- **Reuse first**: If the project already defines a shared class, mixin, or style token for unimplemented/placeholder areas, reuse it.
- **Single shared style**: If none exists, define one shared style (e.g. a utility class using `repeating-linear-gradient(-45deg, ...)`) in the project's shared stylesheet instead of repeating inline gradients across components.
- **Readability**: Keep stripe contrast low enough that any placeholder label or layout cue remains legible.
- **Cleanup**: Remove the diagonal stripe styling as soon as the component is implemented.

## HTML Naming

- **Class names**: keep each HTML `class` name at most 5 characters long.

## Vue Styling

- **SCSS only**: in Vue files and Vue projects, always write styles in SCSS (`<style lang="scss">` / `.scss`), never plain CSS.
