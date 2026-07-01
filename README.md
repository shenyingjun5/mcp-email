# mcp-email

Unified MCP server plan for email access across Microsoft Graph and generic
IMAP/SMTP providers.

This repository is initialized as a documentation-first project. The initial
scope is to design a private, auditable MCP server that can expose email
search, reading, folder inspection, draft creation, and explicitly gated write
operations to MCP-compatible AI agents.

## Goals

- Provide one stable MCP tool surface for multiple mailbox providers.
- Support Microsoft Outlook / Microsoft 365 through Microsoft Graph OAuth.
- Support traditional providers such as 163, enterprise mail, self-hosted mail,
  and bridge-based providers through IMAP and SMTP.
- Default to read-only behavior for monitoring and triage automations.
- Require explicit safeguards for sending, deleting, moving, marking read, or
  downloading attachments.

## Documentation

- [Research notes](docs/research.md)
- [Architecture](docs/architecture.md)
- [Security model](docs/security.md)
- [Implementation plan](docs/implementation-plan.md)

## Current Status

Project initialized with planning documentation only. No mailbox credentials,
tokens, or implementation code are stored in this repository.
