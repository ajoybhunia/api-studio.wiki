# Security

## Goals

Protect user data, API credentials, and local files.

## Sensitive Data

Never:

- Log tokens
- Store passwords in plain text
- Expose secrets

## Storage Security

Sensitive values should use:

- Encryption
- Secure storage APIs (keyring crate planned)

## Network Security

Support:

- HTTPS verification
- Certificate handling
- Secure connections

## Plugin Security

Plugins should be:

- Sandboxed
- Permission controlled
- Reviewed before installation

## Tauri Security Model

- Explicit API permissions via `capabilities/default.json`
- Sandboxed frontend execution
- Controlled backend access
- Only `core:default` and `opener:default` permissions granted
