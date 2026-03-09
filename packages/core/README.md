# @pacepard/core

Shared business logic, domain models, and utilities for the Lens ML platform.

## Overview

This package contains the core logic that is shared across all apps (`api`, `web`, `mobile`). Keeping this logic here avoids duplication and ensures consistent behavior across platforms.

Typical contents include:

- Domain types and interfaces
- Data transformation utilities
- Platform-agnostic business rules
- Shared constants and configuration

## Installation

This is an internal workspace package. Add it as a dependency in any app or package within the monorepo:

```json
{
  "dependencies": {
    "@pacepard/core": "workspace:*"
  }
}
```

## Usage

```ts
import { ... } from '@pacepard/core';
```

## Development

```bash
# From the repo root — build only the core package
pnpm --filter @pacepard/core build

# Watch mode
pnpm --filter @pacepard/core dev
```

## Scripts

| Script      | Description                      |
| ----------- | -------------------------------- |
| `build`     | Compile TypeScript               |
| `dev`       | Compile in watch mode            |
| `lint`      | Run ESLint                       |
| `typecheck` | Run TypeScript type checking     |

## Configuration

TypeScript config extends [`@pacepard/configs/typescript/base.json`](../../configs/typescript/base.json).
ESLint config extends [`@pacepard/configs/eslint` base preset](../../configs/eslint/base.js).
