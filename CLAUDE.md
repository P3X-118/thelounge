# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

The Lounge is an IRC web client (Node.js + Vue 3). This fork (under `P3X-118`) is being customized for a single-server, no-login IRC experience ("UniRC"). Users land directly in chat and set their nick via `/nick`.

## Branch Strategy

| Branch | Purpose |
|--------|---------|
| `main` | Upstream mirror (read-only) |
| `sgc-dev` / `sgc` | Standard SGC customization (dev / production) |
| `unirc-dev` / `unirc` | UniRC customization (dev / production) — separate release track |

Both `sgc` and `unirc` branches get independent tagged releases. Version tags follow the `vX.Y.Z-N` pattern (upstream version + SGC suffix).

## Build & Dev Commands

```bash
yarn install               # Install deps (yarn required, not npm)
yarn build                 # Build client (webpack) + server (tsc)
yarn build:client          # Client only → public/
yarn build:server          # Server only → dist/
yarn dev                   # Dev server with HMR
yarn start                 # Production server
```

## Lint & Test

```bash
yarn lint                  # ESLint + Prettier + Stylelint
yarn format:prettier       # Auto-format
yarn test                  # Lint + mocha
yarn test:mocha            # Mocha only

# Single test file:
cross-env NODE_ENV=test TS_NODE_PROJECT='./test/tsconfig.json' \
  mocha --config=test/.mocharc.yml 'test/path/to/file.ts'

# Single test by name:
cross-env NODE_ENV=test TS_NODE_PROJECT='./test/tsconfig.json' \
  mocha --config=test/.mocharc.yml 'test/path/to/file.ts' --grep "test name"
```

## Architecture

**Client** (`client/`): Vue 3 SPA bundled by Webpack. Entry: `client/js/vue.ts` → `public/js/bundle.js`. Uses Vuex for state, Vue Router, and Socket.io for real-time communication with the server.

**Server** (`server/`): Express + Socket.io + TypeScript. Entry: `server/index.ts`. Manages IRC connections via `irc-framework`, user sessions, and message storage.

**Shared** (`shared/`): TypeScript type definitions used by both client and server (socket events, config types, models).

### Key Server Components

- `server/server.ts` — Express/Socket.io setup, `performAuthentication()` function (the auth gate)
- `server/client.ts` — Represents a logged-in user; holds networks, config, socket connections
- `server/clientManager.ts` — Loads/saves users from `${THELOUNGE_HOME}/users/*.json`
- `server/models/network.ts` — One Network = one IRC server connection
- `server/models/chan.ts` — Channel/query window with messages and users
- `server/plugins/auth/` — Auth backends: `local.ts` (bcrypt), `ldap.ts`
- `server/plugins/irc-events/` — 25+ handlers for IRC protocol events
- `server/plugins/inputs/` — User-typed `/command` handlers
- `server/plugins/messageStorage/` — `sqlite.ts` and `text.ts` persistence

### Key Client Components

- `client/components/App.vue` — Root component
- `client/components/Windows/SignIn.vue` — Login form (emits `auth:perform`)
- `client/components/Windows/Connect.vue` — Network connection form
- `client/js/socket-events/auth.ts` — Client-side auth flow (token storage, auto-reconnect)
- `client/js/store.ts` — Vuex store (networks, channels, settings)
- `client/js/router.ts` — Routes with auth guards

### Authentication Flow

1. Server emits `auth:start` to client
2. Client checks localStorage for token → sends `auth:perform` with `{user, password}` or `{user, token}`
3. Server validates in `performAuthentication()` (`server/server.ts`)
4. On success: `initializeClient()` → `auth:success` event
5. On failure: `auth:failed` → SignIn form shown

### Configuration

- `defaults/config.js` — All server config with defaults and documentation
- Key settings: `public` (true = no auth), `lockNetwork` (restrict to one server), `defaults` (IRC server/nick/channels)
- User configs: `${THELOUNGE_HOME}/users/{username}.json` (password hash, networks, sessions, settings)

## UniRC Modification Targets

To achieve "no login, locked to one server, users just pick a nick":

1. **Auth bypass**: `server/server.ts` `performAuthentication()` — auto-create ephemeral or default user
2. **Remove SignIn UI**: `client/components/Windows/SignIn.vue` + `client/js/socket-events/auth.ts`
3. **Lock network**: `defaults/config.js` — set `lockNetwork: true`, configure `defaults` to target server
4. **Hide Connect window**: `client/components/Windows/Connect.vue` + router guards
5. **Public mode**: `defaults/config.js` `public: true` gives ephemeral sessions (no persistence across refreshes)

## Code Style

- TypeScript for server/shared, TypeScript + Vue 3 SFCs for client
- Vue component order: `<template>`, `<style>`, `<script>`
- Prettier: 100 char width, no bracket spacing, es5 trailing commas
- ESLint: strict (`curly: "error"`, `eqeqeq`, `no-console`, `prefer-const`)
- Run `yarn format:prettier` before committing
- Commit messages: imperative present tense

## Docker

```bash
docker build -t thelounge:local -f thelounge-docker/Dockerfile \
  --build-arg THELOUNGE_VERSION=4.4.3 .
```

The `thelounge-docker/` directory contains the production Docker configuration.
