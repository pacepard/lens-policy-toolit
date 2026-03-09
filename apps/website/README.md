# @pacepard/website

The Lens ML marketing and landing page website.

## Overview

A publicly accessible marketing site that communicates the value proposition of the Lens ML platform. Separate from the product app (`apps/web`) to allow independent deployment and content updates.

## Stack

- **Framework:** Next.js 15
- **Language:** TypeScript (strict mode)
- **UI:** React, Tailwind CSS
- **Monorepo tooling:** Turborepo

## Development

```bash
# From the repo root — run only the website in dev mode
pnpm --filter website dev

# From this directory
pnpm dev
```

Open [http://localhost:3001](http://localhost:3001) in your browser (port may vary).

## Scripts

| Script      | Description                              |
| ----------- | ---------------------------------------- |
| `dev`       | Start Next.js in development mode        |
| `build`     | Build for production (`next build`)      |
| `start`     | Run the production server (`next start`) |
| `lint`      | Run ESLint                               |
| `typecheck` | Run TypeScript type checking             |

## Configuration

TypeScript config extends [`@pacepard/configs/typescript/nextjs.json`](../../configs/typescript/nextjs.json).
ESLint config extends [`@pacepard/configs/eslint` Next.js preset](../../configs/eslint/next.js).
