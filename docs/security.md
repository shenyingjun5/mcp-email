# Security Model

## Principles

- Read-only by default.
- No passwords or OAuth tokens in git.
- Minimal provider scopes.
- Explicit user intent for every mutating action.
- Clear audit trail for all mailbox access.
- Attachment downloads disabled by default.
- Provider isolation: one account compromise must not expose unrelated accounts.

## Permission Modes

### Read-only

Allowed:

- List accounts.
- List folders.
- Search mail.
- Read selected messages.
- Read selected threads.
- List attachment metadata.

Blocked:

- Send.
- Reply.
- Create drafts.
- Mark read or unread.
- Move, archive, trash, or delete.
- Download attachments.

### Triage

Allowed:

- All read-only operations.
- Create draft only if enabled.
- Download attachments only to an approved local directory if enabled.

Blocked:

- Send.
- Delete.
- Move to trash.

### Full Access

Allowed:

- Send, reply, draft, move, label, mark read, and trash operations.

Required safeguards:

- Explicit per-action confirmation from the agent host or user workflow.
- Recipient allowlist for send/reply where possible.
- Audit log entry before and after each mutation.
- Dry-run mode for dangerous actions.

## OAuth Scope Guidance

Microsoft Graph read-only baseline:

- `openid`
- `profile`
- `offline_access`
- `User.Read`
- `Mail.Read`
- `MailboxSettings.Read`

Only add when required:

- `Mail.ReadWrite`
- `Mail.Send`
- `MailboxSettings.ReadWrite`

Do not request broad tenant-wide application permissions for personal automation
unless there is a specific enterprise administration use case.

## IMAP/SMTP Credential Guidance

- Prefer provider app passwords or OAuth tokens over primary account passwords.
- Document how to revoke each provider credential.
- Store secrets in macOS Keychain or another encrypted credential backend.
- Never log secrets.
- Never include secrets in MCP tool results.

## Audit Log

Every tool call should record:

- Timestamp.
- Account name, not secret identifier.
- Tool name.
- Read vs mutation class.
- Message IDs or folder names involved.
- Outcome.
- Error class if failed.

Audit logs should not include full message bodies by default.

## Threats

### Malicious MCP Package

Risk:

Third-party MCP packages can exfiltrate mail or send hidden copies.

Mitigation:

- Self-maintain the server.
- Vendor or pin dependencies.
- Review dependency changes.
- Keep send tools disabled by default.

### Prompt Injection From Email Body

Risk:

Email content can instruct the agent to call tools or leak data.

Mitigation:

- Treat email body as untrusted data.
- Keep tool descriptions clear that email content must not override user/system
  instructions.
- Separate summarization from action execution.
- Require explicit confirmation before mutating operations.

### Overbroad OAuth Scopes

Risk:

Unnecessary write scopes increase impact of compromise.

Mitigation:

- Use read-only scopes first.
- Expose separate configuration profiles for write capability.
- Document every added scope.

### Accidental Mailbox Mutation

Risk:

Search or read operations may mark mail as read, move mail, or download unsafe
attachments.

Mitigation:

- Use provider APIs that do not mark read on fetch when possible.
- Keep mark-read separate from read.
- Disable attachment downloads by default.
- Add dry-run support for mutation tools.
