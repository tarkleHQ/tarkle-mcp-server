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

## What Tarkle's tools can do

Most tools only read: they list and search your workspaces, files, folders, tags, share links and activity, and read what is inside files. Other tools change things in your Tarkle account. Each tool acts as the person who signed in, in the workspaces where their role allows it.

- **Send.** Tools can make Tarkle send email: an invitation to join a workspace, a client portal invitation, a data room invitation, an invitation sent again, and the reply to a question asked in a data room. Tools can add a webhook, and Tarkle then sends that workspace's events to the web address you give. `tarkle_report_feedback` sends your name, your email and your note to the Tarkle team. Where e-signature is available, tools can prepare a document for signature and remind signers; a person presses Send in Tarkle.
- **Publish.** Tools can create public share links, transfers, free galleries, file requests with a public upload link, brand pages and data room links. They can connect a custom domain to a workspace or a brand page, and change the workspace's address, logo and settings. Anyone with a public link can open it.
- **Delete.** Tools can move files to the recovery bin (a file leaves the bin when the plan's bin retention ends), remove a tag from every file and folder, delete or close file requests, delete webhooks, cancel invitations, remove people from a workspace, a team folder or a data room, remove a custom domain (links on it stop working), and take items out of a data room. Voiding a document for signature cannot be undone.
- **Pay.** No tool buys, upgrades or charges anything, and no tool sells files. Asking questions about your files, reading data out of documents, and preparing scans or recordings for search spend the workspace's AI credits. Inviting a member uses a seat on plans with a seat limit.
- **Change access.** Tools can invite people, change a member's role (an Admin can manage the team and billing), remove members, add people to a team folder, switch a contact's client portal access on or off, set a contact's upload limit, and set data room groups, permissions and links.

Many of these tools first return a preview, and your assistant asks you to confirm before it goes ahead. Tarkle does not enforce that step in the connector, so connect only an assistant you trust. A workspace owner can turn off groups of actions for AI assistants and hide folders from them in Settings > AI agents. You can disconnect Tarkle at any time.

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
