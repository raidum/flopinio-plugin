# Flopinio plugin

Connect Claude, Cursor, ChatGPT, or Codex to your Flopinio account to find
client-work context and carry requests, projects, tasks, notes, decisions, time,
expenses and invoices forward. The `flopinio-workspace` skill explains the
workflow, and the tools run on Flopinio's hosted MCP server.

This repository holds the plugin manifests, the skill, and this documentation.
It contains no application code and no account data. The MIT license covers
these files; the hosted service is subject to Flopinio's terms.

## Before you connect

You need a Flopinio account with access to the organization you want to work
in. When you connect, sign in to Flopinio, choose the workspace, and review the
access the plugin asks for. Each person connects their own account.

## How it works

Reads follow your permissions and organization. Writes go through Flopinio's
approval controls. Review proposed changes on the card when available or
follow the review link to Flopinio. If the card fails to open, check the
existing review before asking for another change. Hosts can review updates to
Flopinio’s tools separately from updates to this plugin.

## Data handling

The plugin runs nothing on your computer. Tool requests go to Flopinio's hosted
service, and permitted results return to the AI app you connected. Flopinio
keeps service and approval records under its
[privacy policy](https://flopinio.com/privacy). Data the AI app receives is
subject to that provider's privacy policy and your account terms.

To revoke access, disconnect the connection from the Integrations page of your
Flopinio account. Removing the plugin alone may leave access active, and
revoking access does not delete information already shared with the AI
provider.

## Links

- [Documentation](https://flopinio.com/docs/mcp)
- [Privacy](https://flopinio.com/privacy)
- [Terms](https://flopinio.com/terms)
- [Support](https://flopinio.com/support)
