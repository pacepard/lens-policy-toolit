# @pacepard/mobile

The Lens ML mobile application. Provides native iOS and Android experiences for the platform.

## Overview

A React Native application that surfaces the core Lens ML functionality on mobile devices. Shares business logic with other apps through `@pacepard/core` and uses shared UI primitives from `@pacepard/ui` where applicable.

## Stack

- **Framework:** React Native
- **Language:** TypeScript (strict mode)
- **Monorepo tooling:** Turborepo

## Prerequisites

- Xcode (for iOS builds)
- Android Studio (for Android builds)
- React Native development environment set up per the [React Native docs](https://reactnative.dev/docs/environment-setup)

## Development

```bash
# From the repo root — run only the mobile app in dev mode
pnpm --filter mobile dev

# From this directory
pnpm dev
```

## Scripts

| Script      | Description                             |
| ----------- | --------------------------------------- |
| `dev`       | Start Metro bundler                     |
| `ios`       | Run on iOS simulator                    |
| `android`   | Run on Android emulator                 |
| `build`     | Build for production                    |
| `lint`      | Run ESLint                              |
| `typecheck` | Run TypeScript type checking            |

## Configuration

TypeScript config extends [`@pacepard/configs/typescript/base.json`](../../configs/typescript/base.json).
ESLint config extends [`@pacepard/configs/eslint` base preset](../../configs/eslint/base.js).
