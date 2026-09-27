# CI/CD

## Overview

API Studio uses GitHub Actions with two workflows:

| Workflow | File | Trigger | Purpose |
|----------|------|---------|---------|
| **CICD Pipeline** | `CICD.api-studio.yml` | PR + Push to main | Validation + builds |
| **Release** | `release.api-studio.yml` | Push to main | Release + deployment |

## CICD Pipeline

### Validation Jobs (parallel)

| Job | Runner | Command |
|-----|--------|---------|
| Type Check | ubuntu-latest | `npm run typecheck` |
| Format Check | ubuntu-latest | `npm run format:check` |
| Unit Tests | ubuntu-latest | `npm run test:run` |
| E2E Tests | ubuntu-latest | `npm run test:e2e` |
| Rust Tests | ubuntu-latest | `cd src-tauri && cargo test` |
| Security Scan | ubuntu-latest | Trufflehog secret scanning |
| Dependency Audit | ubuntu-latest | `npm audit` + `cargo audit` |

### Build Jobs (after validation)

| Job | Platform | Artifacts |
|-----|----------|-----------|
| Build (macOS) | macos-latest | `.app`, `.dmg` |
| Build (Linux) | ubuntu-latest | `.deb`, `.AppImage` |
| Build (Windows) | windows-latest | `.msi`, `.exe` |

Artifacts retained for 30 days.

### Secret Scanning

| Layer | Tool | Purpose |
|-------|------|---------|
| Local (pre-commit) | gitleaks | Fast pattern-based scanning |
| CI (GitHub Actions) | trufflehog | Verified scans against live APIs |

## Release Workflow

Runs after merge to `main`:

| Step | Description |
|------|-------------|
| Download artifacts | Fetch macOS/Linux/Windows builds from CICD |
| Create tag | `v{version}` from package.json |
| Create release | GitHub Release with all platform artifacts |

## Required Status Checks

These must pass before PR merge:

| Check | Workflow |
|-------|----------|
| Type Check | CICD Pipeline |
| Format Check | CICD Pipeline |
| Unit Tests | CICD Pipeline |
| E2E Tests | CICD Pipeline |
| Rust Tests | CICD Pipeline |
| Security Scan | CICD Pipeline |
| Dependency Audit | CICD Pipeline |
| Build (macOS) | CICD Pipeline |
| Build (Linux) | CICD Pipeline |
| Build (Windows) | CICD Pipeline |

## Branch Protection

**Settings → Branches → Add rule for `main`:**

| Setting | Value |
|---------|-------|
| Require pull request before merging | ✅ |
| Require status checks to pass | ✅ |
| Block force pushes | ✅ |
| Restrict deletions | ✅ |
