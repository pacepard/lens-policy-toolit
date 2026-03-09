# @pacepard/web

The Lens ML primary web application. The main product interface built with Next.js.

## Overview

A Next.js 15 application that serves as the primary user-facing product. It consumes `@pacepard/core` for business logic and `@pacepard/ui` for shared UI components.

## Stack

- **Framework:** Next.js 15 (App Router)
- **Language:** TypeScript (strict mode)
- **UI:** React 18/19, Tailwind CSS, shadcn/ui
- **Monorepo tooling:** Turborepo

## Development

```bash
# From the repo root — run only the web app in dev mode
pnpm --filter web dev

# From this directory
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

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
