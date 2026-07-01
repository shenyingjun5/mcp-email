# Architecture

## Product Shape

Build one MCP server with a stable provider-neutral tool surface. Provider
details are hidden behind adapters.

```mermaid
flowchart LR
  Agent["AI Agent / MCP Host"] --> Client["MCP Client"]
  Client --> Server["mcp-email server"]
  Server --> Policy["Policy + audit layer"]
  Policy --> Graph["Microsoft Graph adapter"]
  Policy --> Imap["IMAP adapter"]
  Policy --> Smtp["SMTP adapter"]
  Graph --> Outlook["Outlook / Microsoft 365"]
  Imap --> Legacy["163 / enterprise / self-hosted mail"]
  Smtp --> Legacy
```

## MCP Tool Surface

Initial read tools:

- `accounts.list`
- `account.get_profile`
- `folders.list`
- `mail.search`
- `mail.get`
- `thread.get`
- `mailbox.check_recent`
- `attachments.list`

Optional tools, disabled by default:

- `attachments.download`
- `draft.create`
- `mail.send`
- `mail.reply`
- `mail.mark_read`
- `mail.mark_unread`
- `mail.move`
- `mail.move_to_trash`

## Provider Adapters

### Microsoft Graph Adapter

Covers:

- Outlook.com
- Hotmail
- Microsoft 365
- Exchange Online accounts reachable through Microsoft Graph

Authentication:

- OAuth delegated permissions.
- Prefer loopback OAuth for local desktop use.
- Support device-code flow for headless or remote environments.
- Keep refresh tokens in OS keychain or an encrypted local credential store.

Provider features:

- Message search through Microsoft Graph.
- Folders including Inbox, Junk Email, Deleted Items, Sent, Drafts.
- Message body and attachment metadata.
- Draft creation and send, only when enabled.

### IMAP Adapter

Covers:

- 163 and similar consumer mailboxes with IMAP enabled.
- Enterprise mail that exposes IMAP.
- Self-hosted mail servers.
- Local bridge providers such as ProtonMail Bridge.

Authentication:

- App-specific password or provider-issued authorization code where required.
- OAuth for providers that expose OAuth over IMAP where practical.
- Store credentials outside the repository.

Provider features:

- Folder listing.
- Folder-specific message search where supported.
- Recent-message scans.
- Body fetch by UID or provider message identifier.
- Attachment metadata.

Limitations:

- Search semantics vary by server.
- Spam and Trash folder names vary by provider and locale.
- Thread reconstruction is best-effort unless the provider exposes stable
  conversation IDs.

### SMTP Adapter

Covers:

- Sending and reply flows for providers that expose SMTP.

Default:

- Disabled unless explicitly configured.
- Recipient allowlist recommended.
- Sent copy storage should use provider-specific Sent folder detection.

## Account Configuration Model

Example conceptual config:

```toml
[[accounts]]
name = "outlook-main"
type = "microsoft_graph"
email = "user@outlook.com"
mode = "read_only"

[[accounts]]
name = "enterprise-imap"
type = "imap_smtp"
email = "user@example.com"
mode = "read_only"
imap_host = "imap.example.com"
imap_port = 993
smtp_enabled = false
```

No secrets should be committed. Local configs should reference keychain entries,
environment variable names, or encrypted credential records.

## Agent Compatibility

Any MCP-compatible host should be able to use the server after configuration.
Target clients include:

- Codex / ChatGPT environments with MCP support
- Claude Desktop
- Claude Code
- Cursor
- VS Code MCP extensions
- Other agents that support stdio or streamable HTTP MCP transports

Compatibility still depends on each client exposing local or remote MCP server
configuration to the user.
