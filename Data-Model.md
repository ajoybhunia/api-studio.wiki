# Data Model

## Current State

All data is stored **in-memory** via Zustand stores. No database is implemented yet. Data is lost on app restart.

| Store | Persistence | Status |
|-------|-------------|--------|
| `requestStore` | In-memory only | ✅ Active |
| `collectionStore` | In-memory only |   Placeholder |
| `environmentStore` | In-memory only |   Placeholder |
| `responseStore` | In-memory only | ✅ Active |
| `themeStore` | localStorage | ✅ Active |
| `settingsStore` | In-memory only |   Placeholder |

## Planned Storage

SQLite is planned for Phase 3 (Data Management). See [[Architecture]] for the planned schema.

## Current Entity Models

### RequestData

**File:** `src/pages/request/requestStore.ts`

| Field | Type | Description |
|-------|------|-------------|
| id | UUID | Unique identifier |
| name | String | Display name (auto-derived from URL) |
| method | HttpMethod | GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS |
| url | String | Endpoint URL |
| headers | KeyValueRow[] | Request headers with enable/disable/locked |
| queryParams | KeyValueRow[] | URL query parameters |
| auth | AuthConfig | Authentication (none/bearer/basic) |
| body | BodyConfig | Request body (none/raw/json) |
| activeEditorTab | EditorTab | UI state: which tab is active |
| activeResponseTab | ResponseTab | UI state: body or headers |
| responseBodyMode | ResponseBodyMode | UI state: raw or pretty |

### KeyValueRow

| Field | Type | Description |
|-------|------|-------------|
| id | UUID | Unique identifier |
| key | String | Header/param name |
| value | String | Header/param value |
| enabled | boolean | Whether this row is active |
| locked | boolean | Cannot be deleted (e.g., User-Agent) |

### AuthConfig

| Field | Type | Description |
|-------|------|-------------|
| type | "none" \| "bearer" \| "basic" | Auth method |
| token | string | Bearer token value |
| username | string | Basic auth username |
| password | string | Basic auth password |

### BodyConfig

| Field | Type | Description |
|-------|------|-------------|
| type | "none" \| "raw" \| "json" | Body type |
| content | string | Body content |

### CollectionItem

**File:** `src/pages/collection/collectionStore.ts`

| Field | Type | Description |
|-------|------|-------------|
| id | string | Unique identifier |
| name | string | Collection name |
| description | string | Optional description |

### Environment

**File:** `src/pages/environment/environmentStore.ts`

| Field | Type | Description |
|-------|------|-------------|
| id | string | Unique identifier |
| name | string | Environment name |
| variables | Record<string, string> | Key-value variable pairs |

### ResponseRecord

**File:** `src/stores/responseStore.ts`

| Field | Type | Description |
|-------|------|-------------|
| response | SendResponse | HTTP response data |
| error | AppError | Error if request failed |
| isLoading | boolean | Whether request is in progress |

### SendResponse

**File:** `src/types/tauri.ts` (mirrors Rust struct)

| Field | Type | Description |
|-------|------|-------------|
| status | number | HTTP status code |
| headers | Record<string, string> | Response headers |
| body | ResponseBody | Parsed response body |
| time_ms | number | Total request time |
| ttfb_ms | number | Time to first byte |
| size_bytes | number | Response size in bytes |

## Entity Relationships

```
Request (requestStore)
    │
    ├── KeyValueRow[] (headers)
    ├── KeyValueRow[] (queryParams)
    ├── AuthConfig (auth)
    ├── BodyConfig (body)
    └── ResponseRecord (responseStore, keyed by request id)

Collection (collectionStore)
    └── CollectionItem[]

Environment (environmentStore)
    └── Environment[] → Record<string, string> (variables)
```

## Future Extensions

Planned for later phases:

- SQLite persistence (APIS-29)
- Request history (APIS-30)
- Collections with folders (APIS-31)
- Import/export (APIS-32)
- Environments persistence (APIS-34)
- Settings persistence (APIS-34)
