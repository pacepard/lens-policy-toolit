# @pacepard/ui

Shared React component library for the Lens ML platform.

## Overview

This package provides reusable UI components used across `apps/web` and `apps/website`. It is built on top of React, Tailwind CSS, and shadcn/ui primitives to ensure a consistent design language across all web surfaces.

## Installation

This is an internal workspace package. Add it as a dependency in any app or package within the monorepo:

```json
{
  "dependencies": {
    "@pacepard/ui": "workspace:*"
  }
}
```

## Usage

```tsx
import { Button, Card } from '@pacepard/ui';

export default function Page() {
  return (
    <Card>
      <Button>Get started</Button>
    </Card>
  );
}
```

## Development

```bash
# From the repo root — build only the UI package
pnpm --filter @pacepard/ui build

# Watch mode
pnpm --filter @pacepard/ui dev
```

## Scripts

| Script      | Description                             |
| ----------- | --------------------------------------- |
| `build`     | Compile TypeScript and emit declarations |
| `dev`       | Compile in watch mode                   |
| `lint`      | Run ESLint                              |
| `typecheck` | Run TypeScript type checking            |

## Configuration

TypeScript config extends [`@pacepard/configs/typescript/react-library.json`](../../configs/typescript/react-library.json).
ESLint config extends [`@pacepard/configs/eslint` react-internal preset](../../configs/eslint/react-internal.js).
