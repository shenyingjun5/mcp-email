# Implementation Plan

## Phase 0: Repository Initialization

Status: complete in initial commit.

- Create repository skeleton.
- Add docs directory.
- Capture research notes.
- Define architecture and security model.

## Phase 1: MCP Skeleton

Deliverables:

- TypeScript or Python MCP server scaffold.
- Stdio transport for local clients.
- Basic tool registration.
- `accounts.list` returning static configured accounts.
- Local config loading without secrets in git.
- Unit tests for config parsing and tool registration.

Decision needed:

- TypeScript gives natural alignment with many MCP examples and Microsoft
  Graph SDKs.
- Python gives strong IMAP library ergonomics and simple local packaging.

Initial recommendation:

Use TypeScript if Microsoft Graph is the first implementation target. Use
Python if generic IMAP is first.

## Phase 2: Microsoft Graph Read-only Adapter

Deliverables:

- OAuth loopback flow.
- Token storage outside git.
- `account.get_profile`.
- `folders.list`.
- `mail.search`.
- `mail.get`.
- Explicit Junk Email and Deleted Items folder support.
- Tests with mocked Graph responses.

Acceptance criteria:

- Can check Inbox, Unread-like queries, Junk Email, Deleted Items, and all-mail
  search equivalent for a Microsoft account.
- No write scopes required.

## Phase 3: IMAP Read-only Adapter

Deliverables:

- IMAP SSL and STARTTLS support.
- Folder discovery and special-use folder mapping.
- Provider config presets for common hosts.
- `mail.search` and `mail.get`.
- Spam/Trash folder detection with overrides.
- Tests with a local fake IMAP server or recorded fixtures.

Acceptance criteria:

- Can scan recent 24-hour mail.
- Can explicitly inspect Inbox, Spam/Junk, and Trash/Deleted folders.
- Does not mark messages read during metadata listing.

## Phase 4: Write-capable Tools Behind Gates

Deliverables:

- Draft creation.
- Send/reply.
- Mark read/unread.
- Move to folder.
- Move to trash.
- Recipient allowlist.
- Dry-run mode.
- Audit log.

Acceptance criteria:

- No mutating tool is exposed unless enabled by account policy.
- Every mutation produces an audit record.
- Send/reply rejects recipients outside allowlist when allowlist is configured.

## Phase 5: Packaging and Client Integration

Deliverables:

- Local install instructions.
- Claude Desktop config example.
- Codex/ChatGPT MCP config notes.
- Cursor/VS Code config notes.
- GitHub Actions checks.
- Security review checklist.

## Open Questions

- Whether to support Gmail through this server or keep using the existing Gmail
  connector.
- Whether account credentials should be stored only in macOS Keychain for the
  first version.
- Whether the first runnable implementation should target Microsoft Graph or
  IMAP.
