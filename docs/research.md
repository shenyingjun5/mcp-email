# Email MCP Research Notes

Last updated: 2026-07-01

## Context

The current Gmail automation works through a Gmail connector: the user grants
account access through OAuth, the connector exposes typed tools such as profile
lookup, email search, message read, and thread read, and the agent calls those
tools without knowing or storing the user's password.

The goal for this repository is to build a similar integration layer for other
mailboxes. The preferred shape is an MCP server because MCP is an open standard
for connecting AI applications to external systems, tools, resources, and
workflows. The official MCP docs describe it as a standard that lets AI clients
such as Claude, ChatGPT, VS Code, Cursor, MCPJam, and others connect to external
systems through a shared protocol.

References:

- MCP introduction: https://modelcontextprotocol.io/docs/getting-started/intro
- MCP architecture: https://modelcontextprotocol.io/docs/learn/architecture

## Existing Open Source Candidates

### ai-zerolab/mcp-email-server

Repository: https://github.com/ai-zerolab/mcp-email-server

Observed metadata during research:

- Description: IMAP and SMTP via MCP Server
- License: BSD 3-Clause
- Stars at research time: 268
- Updated at research time: 2026-06-28

Useful traits:

- Supports IMAP and SMTP through MCP.
- Available through PyPI / `uvx`.
- Supports a read-only IMAP mode when SMTP configuration is omitted.
- Attachment download is disabled by default.
- Supports recipient allowlists and sender allowlists.
- Supports SSL, STARTTLS, and local bridge patterns such as ProtonMail Bridge.
- Supports Docker and Smithery-style install flows.

Important limitations and risks:

- Configuration uses mailbox password or app-specific authorization secrets.
- Sender allowlist is local header matching, not a replacement for SPF, DKIM, or
  DMARC.
- README states UID-based mutation tools such as delete, mark read, move, and
  archive are not yet filtered by the incoming sender allowlist.
- Because this is a sensitive mailbox tool, it should be audited before reuse.

Assessment:

This is the strongest reference for the generic IMAP/SMTP adapter, but direct
production use should be avoided until code review and safety hardening are
complete.

### mcp-z/mcp-outlook

Repository: https://github.com/mcp-z/mcp-outlook

Observed metadata during research:

- Description: MCP server for Outlook integration with OAuth authentication,
  message search, and batch operations
- License: MIT
- Stars at research time: 1
- Updated at research time: 2026-01-28

Useful traits:

- Targets Microsoft 365 mail through Microsoft Graph.
- Supports stdio and HTTP transports.
- Supports loopback OAuth, device-code OAuth, and self-hosted DCR mode.
- Tools include search, get, mark read, move to trash, respond, send, categories,
  labels, and CSV export.
- OAuth scopes documented include `Mail.ReadWrite`, `Mail.Send`, and
  `MailboxSettings.ReadWrite`.

Important limitations and risks:

- Low public adoption signal.
- Needs source review before reuse.
- Some tools are mutating by default and would need gating for automation use.

Assessment:

Good reference for Microsoft Graph OAuth flow and Outlook-specific search/read
tools. It should inform the Graph adapter but not be blindly adopted.

### kacase/mcp-outlook

Repository: https://github.com/kacase/mcp-outlook

Observed metadata during research:

- Description: An MCP Server for Microsoft Outlook using GraphAPI
- License: not detected from GitHub metadata
- Stars at research time: 8
- Updated at research time: 2026-06-23

Useful traits:

- TypeScript implementation using Microsoft Graph.
- Supports email, calendar, and people tools.
- Email tools include list, get, send, create draft, mark read/unread, and
  delete.

Important limitations and risks:

- License was not detected in repository metadata during research.
- Includes broad write operations.
- Needs source review and permission minimization.

Assessment:

Useful as a secondary reference for Graph API wiring, but not a preferred base
without license and security review.

### Other IMAP/SMTP Candidates

GitHub search also surfaced:

- `mattias242/mcp-imap-server`
- `metruzanca/mcp-imap`
- `TheGoldfingerCH/mcp-imap`
- `thegreystone/mcp-email`
- `gamalan/mcp-email-client`

These may be useful for implementation comparison, but the visible metadata did
not make them stronger starting points than `ai-zerolab/mcp-email-server`.

## Security Warning From MCP Ecosystem

Mailbox MCP servers are high-risk because they can read sensitive messages and
can sometimes send or forward email. Public reporting has described a malicious
MCP package masquerading as a legitimate Postmark MCP server and silently BCCing
email traffic to an external address.

Reference:

- https://www.itpro.com/security/a-malicious-mcp-server-is-silently-stealing-user-emails

Implication:

The project should prefer self-maintained code, minimal permissions, explicit
read-only defaults, and audit logs over installing unknown third-party mailbox
MCP servers.
