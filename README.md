# Lens ML

A Turborepo-based TypeScript monorepo for the Lens ML platform by [Troott](https://troott.com) under the Pacepard project umbrella.

## Overview

Lens ML is a multi-platform product suite consisting of a web application, backend API, mobile app, documentation site, marketing website, and a set of shared packages. All packages and apps share a unified TypeScript and ESLint configuration.

## Repository Structure

```
lens-ml/
├── apps/
│   ├── api/        # Backend API server (Node.js)
│   ├── docs/       # Documentation site
│   ├── mobile/     # Mobile application (React Native)
│   ├── web/        # Primary web frontend (Next.js)
│   └── website/    # Marketing / landing page site
├── packages/
│   ├── core/       # Shared business logic and utilities
│   ├── sdk/        # Publishable client SDK
│   └── ui/         # Shared React component library
├── configs/
│   ├── eslint/     # Shared ESLint flat configs
│   └── typescript/ # Shared TypeScript tsconfig presets
└── scripts/        # Workspace-level automation scripts
```

## Tech Stack

| Category        | Technology                              |
| --------------- | --------------------------------------- |
| Languages       | TypeScript 5.x, JavaScript (ESM)        |
| Web framework   | Next.js 15                              |
| Mobile          | React Native                            |
| UI              | React 18/19, Tailwind CSS, shadcn/ui    |
| Build tool      | Turborepo                               |
| Package manager | pnpm                                    |
| Linting         | ESLint 9 (flat config) + typescript-eslint |
| Formatting      | Prettier                                |
| Backend runtime | Node.js                                 |

## Prerequisites

- [Node.js](https://nodejs.org) >= 20
- [pnpm](https://pnpm.io) >= 9

## Getting Started

```bash
# Install dependencies
pnpm install

# Build all packages and apps
pnpm build

# Start all apps in development mode
pnpm dev

# Run linting across the entire monorepo
pnpm lint

# Run type checking across the entire monorepo
pnpm typecheck
```

## Working with Individual Apps or Packages

Use Turborepo filters to scope commands to a specific workspace:

```bash
# Run the web app in dev mode only
pnpm --filter web dev

# Build only the core package
pnpm --filter @pacepard/core build
```

## License

MIT License. Copyright 2026 Troott. See [LICENSE](./LICENSE) for details.
