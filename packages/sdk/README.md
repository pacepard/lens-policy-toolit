# @pacepard/sdk

The official Lens ML client SDK. A publicly published package for integrating with the Lens ML platform from external applications.

## Overview

This SDK provides a typed client for interacting with the Lens ML API. It is designed for use by third-party developers and is published to the npm registry with public access.

## Installation

```bash
npm install @pacepard/sdk
# or
pnpm add @pacepard/sdk
# or
yarn add @pacepard/sdk
```

## Usage

```ts
import { LensClient } from '@pacepard/sdk';

const client = new LensClient({ apiKey: 'your-api-key' });
```

## Development

```bash
# From the repo root — build only the SDK
pnpm --filter @pacepard/sdk build

# Watch mode
pnpm --filter @pacepard/sdk dev
```

## Scripts

| Script      | Description                      |
| ----------- | -------------------------------- |
| `build`     | Compile TypeScript for publishing |
| `dev`       | Compile in watch mode            |
| `lint`      | Run ESLint                       |
| `typecheck` | Run TypeScript type checking     |

## Publishing

The SDK is published to npm under the `@pacepard` scope with public access. Publishing is handled through the monorepo release workflow.

## Configuration

TypeScript config extends [`@pacepard/configs/typescript/base.json`](../../configs/typescript/base.json).
ESLint config extends [`@pacepard/configs/eslint` base preset](../../configs/eslint/base.js).
