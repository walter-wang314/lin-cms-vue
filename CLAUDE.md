# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Development server (hot-reload)
yarn serve        # or npm run serve

# Production build
yarn build        # or npm run build

# Unit tests (Jest)
yarn test:unit

# Lint
yarn lint

# Plugin management
yarn plugin:init      # initialize plugins
yarn plugin:new       # create a new plugin
yarn plugin:reconfig  # reconfigure plugins
```

Both `serve` and `build` first run `node script/plugin-get-config.js` to generate plugin configs before invoking the Vue CLI service.

Pre-commit hook runs Prettier + ESLint via lint-staged on `*.{js,vue}` files.

## Architecture

### Overview

Lin CMS Vue is a Vue 3 SPA admin dashboard framework with built-in user/permission management, logging, and a plugin system. API base URL defaults to `http://localhost:5000` (configurable via `.env.*`).

### Key Directory Purposes

| Path | Purpose |
|------|---------|
| `src/lin/` | Framework core — Axios config, API models, utilities, directives |
| `src/config/` | App config (sidebar levels, auto-logout, error codes) and stage routing definitions |
| `src/config/stage/` | Per-module navigation/route configs (`admin`, `book`, `center`, `plugin`) aggregated into the router |
| `src/model/` | App-specific API model classes (extend the lin/model pattern) |
| `src/view/` | Page-level components; mirrors stage config modules |
| `src/component/` | Reusable components — `base/` for UI primitives, `layout/` for sidebar/header |
| `src/router/` | Router setup; dynamic routes generated from stage configs at runtime |
| `src/store/` | Vuex store; user, loggedIn, permissions are persisted to localStorage |
| `src/plugin/` | lin-cms-ui custom component library and custom project plugins |

### Routing

- Uses `createWebHashHistory` (hash-based URLs).
- Routes are generated dynamically in `src/router/home-router.js` by reading stage configs from `src/config/stage/`.
- Adding a new module: create a stage config file in `src/config/stage/`, import it in `src/config/stage/index.js`.
- Route guards handle login checks, permission enforcement, auto-logout timer reset, and document title.

### State Management (Vuex)

- `src/store/state.js` holds: `user`, `loggedIn`, `permissions`, unread/read messages, stage config, current route.
- `vuex-persist` persists `user`, `loggedIn`, and `permissions` to localStorage.
- Mutation type constants live in `src/store/mutation-type.js`.

### API / HTTP Layer

- Axios instance configured in `src/lin/plugin/axios.js` with a 5-second timeout.
- Interceptors automatically attach `access_token`/`refresh_token` headers and handle token refresh on specific error codes (10000, 10042, 10050, 10052, 10012).
- API success code is `9998`; `0` typically indicates a successful HTTP/REST response.
- Models are class-based with static methods. Follow the pattern in `src/lin/model/` and `src/model/book.js` when adding new API models.

### Permission System

- Use the `v-permission` directive (from `src/lin/directive/`) to conditionally render UI elements based on user permissions.
- Route `meta` can include permission requirements enforced by the router guard.

### Notifications

- Push notifications via SSE (`src/lin/util/sse.js`); message state managed in Vuex.
- `LinNotify` component handles display; auto-logout utility in `src/lin/util/auto-jump.js` (default idle timeout: 1 hour).

### Code Style

- ESLint: Vue3 + Airbnb rules + accessibility (`eslint-plugin-vuejs-accessibility`).
- Prettier: single quotes, no semicolons, trailing commas (`es5`).
- Path aliases: `@` → `src/`, `lin` → `src/lin/`, `assets` → `src/assets/`.
