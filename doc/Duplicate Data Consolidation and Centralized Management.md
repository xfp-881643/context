### Duplicate Data Consolidation and Centralized Management

Analyze the entire project to identify duplicated data and constants defined across multiple files.

Refactor according to the following principles:

1. Maintain a single source of truth (SSOT) for identical or semantically equivalent data.
2. Move shared data into appropriate common modules and import them wherever needed.
3. Ensure that changes to shared data only need to be made in one place and are reflected across all references.
4. Identify duplicate definitions that have different names or formats but represent the same underlying concept.
5. Do not merge data solely because their values are identical. Preserve separate definitions when their meanings, responsibilities, or expected change cycles differ.
6. Preserve existing functionality and behavior. Do not introduce unintended changes.
7. Avoid unnecessary abstractions and excessive creation of shared modules.

Pay particular attention to the following:

- Constants and fixed strings
- Status values and code definitions
- API-related definitions
- Menu and route definitions
- Shared options and configuration data
- Repeatedly used object and array data

After refactoring, verify that:

- Duplicate definitions have been eliminated where appropriate.
- All relevant references use the centralized source.
- No broken imports or references remain.
- Existing functionality and behavior are preserved.
