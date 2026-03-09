# @pacepard/docs

The Lens ML documentation site. Contains developer guides, API references, and platform documentation.

## Overview

A static documentation site for the Lens ML platform, intended for developers integrating with the SDK or building on top of the platform.

## Stack

- **Language:** TypeScript
- **Monorepo tooling:** Turborepo

## Development

```bash
# From the repo root — run only the docs site in dev mode
pnpm --filter docs dev

# From this directory
pnpm dev
```

## Scripts

| Script  | Description                         |
| ------- | ----------------------------------- |
| `dev`   | Start the docs site in watch mode   |
| `build` | Build the static documentation site |
| `lint`  | Run ESLint                          |

## Configuration

TypeScript config extends [`@pacepard/configs/typescript/base.json`](../../configs/typescript/base.json).
ESLint config extends [`@pacepard/configs/eslint` base preset](../../configs/eslint/base.js).
