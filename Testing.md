# Testing

## Overview

| Layer | Framework | Location | Count |
|-------|-----------|----------|-------|
| Unit tests | Vitest + React Testing Library | Co-located (`*.test.tsx`) | 196 |
| E2E tests | Playwright | `e2e/` | 34 |
| Rust tests | Cargo test | `src-tauri/src/` | 23 |

## Unit Tests (Vitest + React Testing Library)

### Commands

```bash
npm run test         # watch mode
npm run test:run     # single run
```

### Location

Tests are co-located next to their implementations:

```
src/pages/request/
├── RequestPage.tsx
├── RequestPage.test.tsx        ← co-located
├── requestStore.ts
├── requestStore.test.ts        ← co-located
└── components/
    ├── RequestBar.tsx
    ├── RequestBar.test.tsx     ← co-located
    └── ...
```

### Setup

- `src/test/setup.ts` — imports `@testing-library/jest-dom` matchers
- Provides `localStorage` and `matchMedia` mocks

## E2E Tests (Playwright)

### Commands

```bash
npm run test:e2e
```

### Location

```
e2e/
├── request-editor.spec.ts      # Main E2E test file
└── helpers/
    └── tauri-mock.ts           # Tauri IPC mocks
```

### Configuration

- `playwright.config.ts`
- Chromium only
- Auto-starts Vite dev server
- Tests run against `http://localhost:1420`

### What's Tested

- Request creation and editing
- Sending requests
- Response panel display
- Headers, params, auth editors
- User-Agent header behavior
- URL-to-params sync

## Rust Tests (Cargo)

### Commands

```bash
cd src-tauri
cargo test
```

### Location

- Inline: `#[cfg(test)]` modules in `src-tauri/src/`
- Integration: `src-tauri/src/commands/send_request_test.rs`

### What's Tested

- `send_request` command
- HTTP method handling
- Header passthrough
- Error classification (timeout, connection, TLS, invalid URL)
- Timing metrics (TTFB, total time)
- Response size calculation
- Mock server tests via `wiremock`

## Running All Tests

```bash
# Unit tests
npm run test:run

# E2E tests
npm run test:e2e

# Rust tests
cd src-tauri && cargo test

# Type check
npm run typecheck

# Format check
npm run format:check
```

## CI Test Jobs

| Job | Runner | What it runs |
|-----|--------|-------------|
| Unit Tests | ubuntu-latest | `npm run test:run` |
| E2E Tests | ubuntu-latest | `npx playwright test` |
| Rust Tests | ubuntu-latest | `cd src-tauri && cargo test` |
