# Development Setup

## Prerequisites

| Tool | Why it's needed | Verify with |
|------|----------------|-------------|
| Node.js (v20+) | Runs the React/Vite frontend toolchain | `node --version` |
| npm | Installs and manages JavaScript dependencies | `npm --version` |
| Rust + Cargo | Compiles the Tauri Rust backend | `cargo --version` |
| Tauri CLI | Scaffolds and builds the desktop app | `npx tauri --version` |
| SQLite | Local application database (used from Phase 3) | `sqlite3 --version` |

## Scaffolding

The project was scaffolded using:

```bash
npm create tauri-app@latest . -- --template react-ts --manager npm --yes
```

**Why:** `create-tauri-app` generates the initial project layout, config files, and the frontend/backend split (`src/` + `src-tauri/`) so you don't hand-write boilerplate.

> **Note:** The scaffolder refuses to run in a non-empty directory. Because `docs/`, `README.md`, `LICENSE`, and `.git` already existed, the project was scaffolded into a temporary directory and the generated files were copied in, preserving the existing files.

## Install

```bash
git clone https://github.com/ajoybhunia/api-studio.git
cd api-studio
npm install
```

## Installing Dependencies

Each dependency was added with a specific purpose:

### Base packages

```bash
npm install
```

**Why:** Installs the base packages declared in `package.json` (React, Tauri API, Vite, TypeScript).

### Routing and state management

```bash
npm install react-router-dom zustand
```

**Why:** Adds client-side routing (`react-router-dom`) and global state management (`zustand`).

### Styling

```bash
npm install -D tailwindcss @tailwindcss/vite
```

**Why:** Adds Tailwind CSS v4 and its Vite plugin for styling.

### Code formatting

```bash
npm install -D prettier
```

**Why:** Adds Prettier for consistent code formatting (used by the `format` and `format:check` scripts).

### Unit testing

```bash
npm install -D vitest @testing-library/react @testing-library/jest-dom @testing-library/user-event jsdom
```

**Why:** Sets up the frontend unit-testing stack — Vitest (test runner), React Testing Library (component rendering and queries), jest-dom (extra DOM matchers), user-event (realistic interactions), and jsdom (browser-like test environment).

### End-to-end testing

```bash
npm install -D @playwright/test
npx playwright install chromium
```

**Why:** Adds Playwright for end-to-end testing in real browsers. The second command downloads the Chromium browser binary that Playwright drives for E2E tests.

## Configuration Modifications

### `package.json`

- Renamed project from `tauri-app` to `api-studio`
- Added scripts: `typecheck`, `format`, `format:check`, `test`, `test:run`, `test:e2e`
- Added `react-router-dom` + `zustand` (deps)
- Added `tailwindcss`, `@tailwindcss/vite`, `prettier`, `vitest`, `@testing-library/*`, `jsdom`, `@playwright/test` (devDeps)

### `vite.config.ts`

- Added the `tailwindcss()` Vite plugin
- Added a `@` path alias resolving to `./src`

**Why the `@` alias:** Lets imports use `@/components/...` instead of long relative paths.

### `tsconfig.json`

- Added `baseUrl: "."` and `paths: { "@/*": ["./src/*"] }`

**Why:** Keeps TypeScript aware of the same `@/` alias used in Vite.

- Added test types `vitest/globals` and `@testing-library/jest-dom` so test files type-check correctly.

### `vitest.config.ts` (new)

- Vitest config: react plugin, `jsdom` environment, the `@` alias, and a jest-dom setup file.

### `playwright.config.ts` (new)

- Playwright config: `e2e/` test directory, a Chromium project, and a `webServer` that auto-starts the Vite dev server at `http://localhost:1420`.

### `src/test/setup.ts` (new)

- Imports `@testing-library/jest-dom` matchers.
- Provides `localStorage` and `matchMedia` mocks (jsdom does not implement these by default).

### `index.html`

- Changed the `<title>` to `API Studio`.

### `src/main.tsx`

- Added `import "./index.css";` so global styles load.

### `src/index.css` (new)

- Tailwind v4 entry (`@import "tailwindcss"`).
- CSS-variable theme tokens for light/dark mode.

### `src-tauri/tauri.conf.json`

- `productName` → `API Studio`
- `identifier` → `com.ajoy.api-studio`
- Window title → `API Studio`, larger default size (1200x800, min 800x600)

### `src-tauri/Cargo.toml`

- Package name → `api-studio`, lib name → `api_studio_lib`.

### `src-tauri/src/main.rs`

- Updated the lib reference to `api_studio_lib::run()`.

### `src-tauri/src/lib.rs`

- Added a `ping` placeholder command to verify the frontend ↔ backend IPC bridge.
- Added an inline `#[cfg(test)]` unit-test module (example tests for `ping` and `greet`).

### `.gitignore`

- Added `/dist`, `/test-results/`, and `/playwright-report/` so generated build/test output is not committed.

## Verification Commands

Run these to confirm the environment is healthy:

```bash
npm run typecheck              # TypeScript type checking
npm run build                  # Frontend production build
npm run test:run               # Frontend unit tests
npm run test:e2e               # End-to-end tests
cd src-tauri && cargo test     # Rust backend tests
npm run tauri dev              # Launches the desktop app
```

## All Available Commands

| Command | Description |
|---------|-------------|
| `npm run dev` | Start Vite dev server only |
| `npm run build` | Type-check and build frontend |
| `npm run preview` | Preview built frontend |
| `npm run typecheck` | TypeScript type check |
| `npm run format` | Format codebase with Prettier |
| `npm run format:check` | Check formatting without writing |
| `npm run test` | Run unit tests in watch mode |
| `npm run test:run` | Run unit tests once |
| `npm run test:e2e` | Run Playwright E2E tests |
| `npm run tauri dev` | Run full desktop app in dev mode |
| `npm run tauri build` | Build distributable desktop app |
| `npm run generate:icons` | Regenerate app icons |

## Project Structure

```
api-studio/
├── src/                     # React frontend
│   ├── components/
│   │   ├── layout/          # AppShell, Sidebar, TopBar, StatusBar
│   │   └── ui/              # Button (+ Button.test.tsx)
│   ├── pages/
│   │   ├── dashboard/       # DashboardPage.tsx
│   │   ├── collection/      # CollectionPage.tsx, collectionStore.ts
│   │   ├── request/         # RequestPage.tsx, requestStore.ts
│   │   ├── environment/     # EnvironmentPage.tsx, environmentStore.ts
│   │   └── settings/        # SettingsPage.tsx
│   ├── stores/              # themeStore.ts (+ themeStore.test.ts)
│   ├── lib/                 # cn.ts (+ cn.test.ts)
│   ├── types/               # Tauri TypeScript types
│   └── test/                # Test setup (setup.ts)
├── e2e/                     # Playwright end-to-end tests
├── src-tauri/               # Rust backend
│   └── src/
│       ├── commands/
│       │   ├── mod.rs
│       │   ├── send_request.rs
│       │   └── send_request_test.rs
│       ├── lib.rs
│       └── main.rs
├── scripts/                 # Build scripts (icon generation)
├── .github/                 # CI/CD workflows
├── .githooks/               # Git hooks (pre-commit, pre-push, etc.)
├── package.json
├── vite.config.ts
├── tsconfig.json
├── vitest.config.ts
├── playwright.config.ts
└── README.md
```

## Troubleshooting

| Issue | Solution |
|-------|----------|
| `npm install` fails | Delete `node_modules` and `package-lock.json`, retry |
| Tauri dev won't start | Ensure Rust is installed: `rustup update` |
| Port 1420 in use | Kill existing Vite process or change port in `vite.config.ts` |
| E2E tests fail | Install browsers: `npx playwright install --with-deps chromium` |
