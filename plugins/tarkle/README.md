# Tarkle for Claude

Tarkle keeps your team's business files in shared workspaces. This plugin connects Claude to Tarkle, so you can find, read, upload, organize and share your files, and request documents from clients and partners, from Claude Code, Cowork and claude.ai.

## Install

In Claude Code:

```
/plugin install tarkle --marketplace tarkleHQ/tarkle-mcp-server
```

In claude.ai and Cowork, add Tarkle from the directory.

## What it adds

- **The Tarkle connector**: Tarkle's hosted MCP server at `https://mcp.tarkle.tech/mcp`. Claude opens a Tarkle sign-in page the first time it uses it. You sign in with your own Tarkle account; no API key is needed.
- **Two skills**: `tarkle` (how to use Tarkle's tools) and `tarkle-get-started` (first steps after connecting). They are text instructions for Claude.

## What you can do

- Search inside your files and get answers with links to the source.
- Read files, save notes and reports as files, and organize folders and tags.
- Share files with a link, and request documents with an upload link.
- Manage contacts, team members, workspace settings and custom domains.

Tarkle acts as the signed-in person and only reaches the workspaces and files that person can open. Public share links, file requests, deletions and other changes are confirmed by you before they happen. Deleted files go to the recovery bin.

## What this plugin runs and sends

- **Nothing runs on your computer.** The plugin holds no code or scripts: one remote MCP server and two skills.
- **One service.** Claude talks to Tarkle's MCP server at `mcp.tarkle.tech`, over HTTPS. Sign-in uses OAuth with your Tarkle account; the plugin stores no password or key. For prices and plans, the `tarkle` skill tells Claude to read Tarkle's public pricing page, https://tarkle.tech/pricing.md, which sends nothing about you.
- **What is sent to Tarkle.** The inputs of each tool Claude calls, for example a search query, a file name, text to save as a file, or the address of a file to save. Tarkle answers with the workspaces, files and links your account can open.
- **What is not sent.** The plugin does not read your other files, your chat history or your environment variables, and sends nothing to anyone other than Tarkle.
- **What Tarkle keeps.** The files and changes you make through the tools, and a record of those actions in the workspace's activity log.

## Privacy and support

- Privacy Policy: https://tarkle.tech/privacy
- Terms: https://tarkle.tech/terms
- Documentation: https://tarkle.tech/docs/mcp/claude
- Support: https://tarkle.tech/contact

## License

Apache License 2.0. See the LICENSE file in this folder.
