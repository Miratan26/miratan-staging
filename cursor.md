# Cursor Project Guide

Project notes and agent context for the Test Project workspace.

## Project overview

- **Name:** test-project
- **Description:** Ad a short description of what this does.
- **Status:** In development

## Tech stack

- **Runtime:** Node.js
- **Language:** TypeScript
- **Platform:** Node.js (server-side; no frontend framework)
- **UI:** React
- **Package manager:** npm

## Project structure

```
.
├── cursor.md      # Project notes and agent context
└── package.json   # Package metadata and scripts
```

## Cursor project guide

Use this file as the source of truth for the repo. Follow it when generating or changing code.

- Stay on the stack: Node.js with TypeScript. Do not add a frontend framework or a bundler unless asked.
- Keep changes small and scoped. Do not add features, dependencies, or files that were not requested.
- Write new source in TypeScript. Match existing naming and file patterns.
- Do not commit `.env` files or secrets.
- The `test` script currently exits with an error. Replace it only when tests are actually added.
