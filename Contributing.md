# Contributing

## Branch Naming

| Type | Format | Example |
|------|--------|---------|
| Feature | `feat/apis-XX` | `feat/apis-29` |
| Fix | `fix/apis-XX` | `fix/apis-5` |
| Chore | `chore/description` | `chore/update-deps` |

## Commit Format

Use conventional commits:

```
feat: add SQLite persistence layer
fix: resolve duplicate keys in test files
chore: update dependencies
test: add unit tests for curl parser
docs: update architecture documentation
```

## Testing Requirements

All PRs must pass:

| Check | Command |
|-------|---------|
| Type check | `npm run typecheck` |
| Format check | `npm run format:check` |
| Unit tests | `npm run test:run` |
| E2E tests | `npm run test:e2e` |
| Rust tests | `cd src-tauri && cargo test` |

## Code Style

| Tool | Config |
|------|--------|
| TypeScript | Strict mode, 5.8 |
| Prettier | Default config |
| Rust | rustfmt (default) |
| Tailwind | v4 |

## Git Hooks

Install via `./setup.sh`:

| Hook | Trigger | Checks |
|------|---------|--------|
| pre-commit | `git commit` | Gitleaks + Prettier + Typecheck + Unit + Rust |
| pre-merge-commit | `git merge` | Gitleaks + Prettier + Typecheck |
| pre-push | `git push` | Gitleaks + Prettier + Typecheck + Unit + Rust |
| pre-rebase | `git rebase` | Prevents rebasing main |

## PR Description Template

```markdown
## Summary
Brief description of changes.

## Changes
- Change 1
- Change 2

## Testing
- [ ] Type check passes
- [ ] Unit tests pass
- [ ] E2E tests pass
- [ ] Rust tests pass

## Related Issues
Closes #XX
```

## Review Checklist

- [ ] Code follows existing patterns
- [ ] Tests added for new functionality
- [ ] No hardcoded values
- [ ] No secrets or keys committed
- [ ] Documentation updated (if needed)
