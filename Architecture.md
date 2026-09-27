# Architecture

## High-Level Architecture

```
React + TypeScript
        ↓ invoke()
Tauri IPC Bridge
        ↓
Rust Backend (src-tauri/)
        ↓ reqwest
External API
```

## Layer Responsibilities

| Layer | Responsibilities |
|-------|-----------------|
| **Frontend (React)** | UI, request editor, response viewer, state management, navigation |
| **Tauri Bridge** | Window management, frontend/backend communication, native system access |
| **Rust Backend** | HTTP requests, error classification, response metrics |

## Directory Structure

```
api-studio/
├── src/                          # React frontend
│   ├── components/
│   │   ├── layout/               # AppShell, Sidebar, TopBar, StatusBar
│   │   └── ui/                   # Button, Dropdown, Input
│   ├── pages/
│   │   ├── dashboard/            # DashboardPage
│   │   ├── request/              # RequestPage + components
│   │   ├── collection/           # CollectionPage (placeholder)
│   │   ├── environment/          # EnvironmentPage (placeholder)
│   │   └── settings/             # SettingsPage (placeholder)
│   ├── stores/                   # themeStore, responseStore, settingsStore
│   ├── types/                    # TypeScript types
│   └── lib/                      # Utilities (cn, errors)
├── e2e/                          # Playwright end-to-end tests
├── src-tauri/                    # Rust backend
│   └── src/
│       ├── commands/             # Tauri commands (send_request)
│       ├── lib.rs                # App builder + command registration
│       └── main.rs               # Entry point
├── scripts/                      # Build scripts (icon generation)
└── .github/                      # CI/CD workflows + composite actions
```

## Component Hierarchy

```
HashRouter
└── AppShell
    ├── TopBar                        # Theme toggle button
    ├── Sidebar                       # Nav + request list + create/delete
    ├── <Outlet />                    # Router outlet
    │   ├── "/" → DashboardPage       # Welcome + "New Request" CTA
    │   ├── "/request/:id" → RequestPage
    │   │   ├── RequestBar            # Method dropdown + URL input + Send (Cmd+Enter)
    │   │   ├── PreviewUrl            # Query string preview bar
    │   │   ├── RequestEditor         # Tab container
    │   │   │   ├── ParamsEditor      # Key-value query params
    │   │   │   ├── BodyEditor        # None/Raw/JSON selector + textarea
    │   │   │   ├── AuthEditor        # None/Bearer/Basic auth config
    │   │   │   └── HeadersEditor     # Key-value headers (locked User-Agent row)
    │   │   └── ResponsePanel         # Status + timing + body/headers tabs
    │   │       ├── Body tab          # Syntax highlighting (prism-react-renderer)
    │   │       ├── Headers tab       # Response headers as key-value list
    │   │       └── Raw/Pretty toggle # Switch between raw and formatted view
    │   ├── "/collections" → CollectionPage (placeholder)
    │   ├── "/environments" → EnvironmentPage (placeholder)
    │   └── "/settings" → SettingsPage (placeholder)
    └── StatusBar                     # Health check (ping every 30s) + version
```

## Zustand Stores

| Store | Location | Key State |
|-------|----------|-----------|
| `useThemeStore` | `src/stores/themeStore.ts` | `theme: "light" \| "dark"`, `setTheme()`, `toggleTheme()`, `initTheme()` |
| `useResponseStore` | `src/stores/responseStore.ts` | `responses: Record<string, ResponseRecord>`, `sendRequest()`, `getResponse()` |
| `useSettingsStore` | `src/stores/settingsStore.ts` | `timeout: number` (default 30), `setTimeout()` |
| `useRequestStore` | `src/pages/request/requestStore.ts` | `requests`, `openTabs`, `activeTabId`, `createRequest()`, `updateRequest()`, `deleteRequest()` |
| `useCollectionStore` | `src/pages/collection/collectionStore.ts` | `collections`, `selectedCollectionId`, `addCollection()`, `removeCollection()` |
| `useEnvironmentStore` | `src/pages/environment/environmentStore.ts` | `environments`, `activeEnvironmentId`, `addEnvironment()`, `removeEnvironment()` |

**Note:** Stores 4-6 are co-located inside their respective page directories, not in `src/stores/`.

## Tauri Commands

| Command | File | Signature | Description |
|---------|------|-----------|-------------|
| `ping` | `lib.rs` | `fn ping() -> &'static str` | Health check — returns `"pong"` |
| `send_request` | `commands/send_request.rs` | `async fn send_request(args: SendRequestArgs) -> Result<SendResponse, RequestError>` | Execute HTTP request via reqwest |

## TypeScript Types

**File:** `src/types/tauri.ts`

Mirrors the Rust structs:

```typescript
interface SendRequestArgs {
  method: string;
  url: string;
  headers?: Record<string, string>;
  body?: string;
  timeout_seconds?: number;
}

interface SendResponse {
  status: number;
  headers: Record<string, string>;
  body: ResponseBody;
  time_ms: number;
  ttfb_ms: number;
  size_bytes: number;
}

type ResponseBody =
  | { type: "Json"; value: unknown }
  | { type: "Text"; value: string }
  | { type: "Empty" };
```

## Error Handling

**Frontend:** `src/lib/errors.ts`

- `AppError` class with `kind` field: `timeout`, `connection`, `tls`, `invalid_url`, `unknown`
- `toAppError()` serializer converts Rust errors to typed TypeScript errors

**Backend:** `src-tauri/src/commands/send_request.rs`

- `classify_error()` maps reqwest errors to typed categories
- `format_error_message()` provides human-readable messages
- Errors flow through Tauri IPC as structured `RequestError` type

## Response Metrics

Every response includes performance telemetry:

| Metric | Field | Description |
|--------|-------|-------------|
| Total time | `time_ms` | End-to-end request duration |
| TTFB | `ttfb_ms` | Time to first byte |
| Size | `size_bytes` | Response body size in bytes |

Captured in Rust via `reqwest` timing and returned alongside status/headers/body.

## Locked Headers

The `User-Agent` header is automatically added to every request:

- Value: `api-studio/{version}`
- `locked: true` — cannot be deleted, but can be toggled on/off
- Persisted per-request in `requestStore`

## Health Check

`StatusBar.tsx` polls the `ping` command every 30 seconds to verify the Tauri backend is responsive. Displays connection status and app version.

## Rust Dependencies

| Crate | Version | Purpose |
|-------|---------|---------|
| `tauri` | 2 | Desktop shell framework |
| `reqwest` | 0.12 | HTTP client |
| `serde` + `serde_json` | 1 | Serialization |
| `tokio` | 1 | Async runtime |
| `wiremock` | 0.6 | Mock HTTP server (dev) |

## Design Principles

| Principle | Description |
|-----------|-------------|
| **Separation of Concerns** | UI logic does not contain network, database, or file operations |
| **Extensibility** | Future features added without rewriting core |
| **Local-First** | All data stored locally, no cloud dependency |
| **Backend as Source of Truth** | Rust validates and executes; frontend is presentation layer |

## Architecture Decision Records

| ADR | Decision | Reason |
|-----|----------|--------|
| ADR-001 | Use Tauri over Electron | Smaller app size, better performance, native capabilities |
| ADR-002 | Use SQLite for persistence | Local-first, embedded, reliable, no server required (planned) |
