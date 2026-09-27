# Issue Style Guide

## Title Format

```
[APIS-XX] Short descriptive title
```

## Labels

| Label | When to use |
|-------|-------------|
| `enhancement` | New feature or request |
| `epic/api-client-core` | Core API client features |
| `epic/persistence` | Data persistence features |
| `kind/chore` | Maintenance, infrastructure |

## Issue Body Template

```markdown
# [APIS-XX] Title

## User story

> As a developer, I want X, so that Y.

## Business context

2-3 sentences explaining why this matters.

## In scope

- Feature A
- Feature B

## Out of scope

- Feature C
- Feature D

## Database schema (draft)

​```sql
CREATE TABLE ...
​```

## Tauri commands

| Command | Args | Returns | Description |
|---------|------|---------|-------------|
| `command_name` | `{ arg }` | `ReturnType` | What it does |

## Acceptance criteria

| Given | When | Then |
|-------|------|------|
| Precondition | Action | Expected result |
```

## Naming Convention

| APIS Range | GitHub #s | Epic |
|------------|-----------|------|
| APIS-1 to APIS-28 | #1 to #28 | api-client-core |
| APIS-29 to APIS-34 | #38 to #43 | persistence |
| APIS-33 to APIS-36 | #42 to #45 | api-client-core |

## Example Issues

| APIS | GitHub | Title |
|------|--------|-------|
| APIS-29 | #38 | Persist requests across sessions |
| APIS-30 | #39 | Request history |
| APIS-33 | #42 | Bidirectional curl conversion |
| APIS-35 | #44 | Import from Postman/Insomnia/OpenAPI |
| APIS-36 | #45 | Linux + Windows release artifacts |
