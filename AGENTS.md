# AGENTS.md - The Lounge Development Guide

This file provides guidelines for AI agents working on The Lounge codebase.

## Repository Structure

```
thelounge/               # Main application (Node.js/Web/TypeScript/Vue 3)
thelounge-docker/       # Docker configuration for production builds
```

## Git Branch Strategy

- `main` - Upstream fork/mirror (read-only, no direct changes)
- `sgc-dev` - Development and testing branch
- `sgc` - Primary production branch (releases pushed here)

## Build Commands

### Install Dependencies

```bash
yarn install
```

### Build

```bash
yarn build              # Build client + server
yarn build:client      # Build frontend only (webpack -> public/)
yarn build:server      # Build server only (tsc -> dist/)
```

### Development

```bash
yarn dev               # Start with hot module reloading
yarn watch             # Watch mode for client
yarn start             # Run production server
```

### Linting

```bash
yarn lint              # Run all linters (eslint + prettier + stylelint)
yarn lint:eslint       # ESLint only
yarn lint:prettier     # Prettier check only
yarn lint:stylelint    # CSS linting only
yarn format:prettier   # Auto-format all files
```

### Testing

```bash
yarn test              # Run lint + mocha tests
yarn test:mocha        # Run mocha tests only
yarn test:nospec       # Run tests without test/** pattern
```

**Running a single test file:**

```bash
cross-env NODE_ENV=test TS_NODE_PROJECT='./test/tsconfig.json' mocha --config=test/.mocharc.yml 'test/path/to/file.ts'
```

**Running a single test:**

```bash
cross-env NODE_ENV=test TS_NODE_PROJECT='./test/tsconfig.json' mocha --config=test/.mocharc.yml 'test/path/to/file.ts' --grep "test name"
```

### Docker Build (Production)

```bash
# Build from thelounge directory using thelounge-docker/Dockerfile
# The Dockerfile installs thelounge from npm using the version arg
docker build -t thelounge:local -f thelounge-docker/Dockerfile --build-arg THELOUNGE_VERSION=4.4.3 .
```

## Code Style Guidelines

### General

- **Language**: TypeScript for server/shared, TypeScript + Vue 3 for client
- **Package Manager**: Yarn (required)
- **Node Version**: >= 18.0.0

### Formatting (Prettier)

- Print width: 100
- Bracket spacing: false
- Trailing commas: es5
- Arrow parens: always

Run `yarn format:prettier` before committing.

### ESLint Rules

- `curly: ["error", "all"]` - Always use curly braces
- `eqeqeq: "error"` - Use === instead of ==
- `no-console: "error"` - Use proper logging
- `no-var: "error"` - Use const/let only
- `prefer-const: "error"` - Use const by default
- `object-shorthand: "error"` - Use method shorthand
- `padding-line-between-statements` - Require blank lines between blocks

### TypeScript

- Use strict typing when possible
- Avoid `any` type
- Use `readonly` for immutable arrays/objects
- Enable `noImplicitAny`, `strictNullChecks`

### Vue Components

- Order: `<template>`, `<style>`, `<script>`
- Use longform v-slot syntax
- Props should be typed

### Error Handling

- Use proper error types
- Don't use alert() - use proper logging
- Handle callback errors

### Git Conventions

- Commit messages: imperative present tense
- Squash commits when possible
- Rebase (don't merge) on main branch
- Install pre-commit hook: `yarn githooks-install`

### Imports

- No duplicate imports
- Use dot notation for property access
- No useless return statements

## Testing Framework

- **Framework**: Mocha + Chai
- **Test Location**: `test/` directory
- **Config**: `test/.mocharc.yml`
- **Run with**: ts-node/register

## Configuration Files

- `.eslintrc.cjs` - ESLint configuration
- `prettier.config.cjs` - Prettier configuration
- `tsconfig*.json` - TypeScript configs (base, client, server, shared, test)
- `test/.mocharc.yml` - Mocha configuration
- `test/tsconfig.json` - Test TypeScript config

## Important Notes

- Always run `yarn test` before submitting PRs
- Format code with `yarn format:prettier` if linting fails
- Client changes require `yarn build:client`
- Server changes require `yarn build:server`
