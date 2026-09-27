# API Studio

A modern, lightweight, Git-friendly API development platform for designing, testing, and debugging APIs.

## Vision

To build a complete API development environment where developers can:

- Design APIs
- Test endpoints
- Debug requests
- Automate workflows
- Manage environments
- Understand API behavior

## Core Philosophy

| Principle | Description |
|-----------|-------------|
| **Local First** | User data belongs to the user. Collections, environments, and configurations stored locally. |
| **Developer First** | Keyboard shortcuts, fast workflows, clean UI, automation, extensibility. |
| **Open Source Friendly** | Contributions, transparency, community improvements. |

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React 19 + TypeScript + Vite 7 + Tailwind CSS 4 |
| State | Zustand 5 |
| Routing | React Router 7 |
| Desktop | Tauri v2 |
| Backend | Rust (reqwest, serde, tokio) |
| Database | SQLite (planned) |
| Testing | Vitest + Playwright + Cargo test |

## Quick Links

- [[Development-Setup]] — How to run the project locally
- [[Architecture]] — Tech stack, data flow, entity model
- [[Testing]] — Unit, E2E, and Rust test details
- [[Contributing]] — PR workflow, code style, branch naming
- [[CI-CD]] — Pipeline overview, required checks
- [[Security]] — Security guidelines
- [[Issue-Style-Guide]] — How to write APIS issues

## Roadmap

| Phase | Focus | Status |
|-------|-------|--------|
| Phase 1 | Foundation — Layout, navigation, theme | ✅ Complete |
| Phase 2 | API Client Core — HTTP requests, editor, response viewer | ✅ Complete |
| Phase 3 | Data Management — Collections, persistence, SQLite |   In Progress |
| Phase 4 | Authentication — Bearer, Basic, API keys, OAuth |   Planned |
| Phase 5 | Advanced Protocols — GraphQL, WebSocket, gRPC, SSE |   Planned |
| Phase 6 | Automation — Scripts, chaining, assertions, workflows |   Planned |
| Phase 7 | Ecosystem — CLI, plugins, import/export, cloud sync |   Planned |

## Target Users

- Backend Developers
- Frontend Developers
- Full Stack Developers
- API Developers
- QA Engineers
- DevOps Engineers
- Students learning APIs

## Platforms

| Platform | Installer |
|----------|-----------|
| macOS | `.dmg` (Apple Silicon + Intel) |
| Linux | `.deb` + `.AppImage` |
| Windows | `.msi` + `.exe` (NSIS) |

## License

MIT License
