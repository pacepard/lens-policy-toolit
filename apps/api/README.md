# @pacepard/api

The Lens ML backend API server. Handles all server-side business logic, data processing, and external integrations for the platform.

## Overview

This is a Node.js application that exposes the core API consumed by the web app, mobile app, and SDK. It uses the `@pacepard/configs/typescript` Node.js TypeScript preset (`base.node.json`).

## Stack

- **Runtime:** Node.js
- **Language:** TypeScript (strict mode, ES2022 target)
- **Monorepo tooling:** Turborepo

## Development

```bash
# From the repo root — run only the API in dev mode
pnpm --filter api dev

# From this directory
pnpm dev
```

## Scripts

| Script    | Description                        |
| --------- | ---------------------------------- |
| `dev`     | Start the server in watch mode     |
| `build`   | Compile TypeScript for production  |
| `start`   | Run the compiled production server |
| `lint`    | Run ESLint                         |
| `typecheck` | Run TypeScript type checking     |

## Configuration

TypeScript config extends [`@pacepard/configs/typescript/base.node.json`](../../configs/typescript/base.node.json).
ESLint config extends [`@pacepard/configs/eslint` base preset](../../configs/eslint/base.js).
