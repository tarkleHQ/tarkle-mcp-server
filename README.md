# Tarkle MCP server

<img src="assets/logo.png" alt="Tarkle" width="64" height="64">

**Upload, manage and share your business files.**

Upload, store and manage your team's files and folders from your AI assistant. Share files and request documents from your team, clients and partners on your own domain, and keep all your business files organized without leaving your assistant.

- Server: `https://mcp.tarkle.tech/mcp` (Streamable HTTP)
- Sign-in: OAuth 2.1 with your own Tarkle account (dynamic client registration, PKCE). No API key.
- Website: https://tarkle.tech
- Docs: https://tarkle.tech/docs/mcp

This repository holds the Gemini CLI extension and the client setup. The server itself is hosted by Tarkle; there is nothing to install or run.

## What you can do

- **Manage files and folders.** Upload files, organize them in folders and team folders, rename, move, copy and tag them, and restore an earlier version (Pro) or a file from the recovery bin.
- **Share files.** Share a build, an export or a report with a link, and see the links you already shared.
- **Request documents.** Ask your team, clients or partners for files with an upload link, and see what they sent.
- **Work with clients.** Keep contacts in one place and put files in a client's portal.
- **Run your workspace.** Create a workspace, change its settings, logo and address, connect your own domain, manage members and invitations, and read the activity log.
- **Find files.** Search the words inside files across a workspace and read the passage you need into your session.

The assistant acts as you, within your role in each workspace. It asks before it creates a public link or file request, moves files to the bin, or changes workspace settings, members, invitations, domains or portal access. A workspace owner can turn off groups of actions for AI agents and hide folders from them.

## Install

### Gemini CLI

```bash
gemini extensions install https://github.com/tarkleHQ/tarkle-mcp-server
```

Start Gemini CLI and ask "List my Tarkle workspaces". A browser tab opens on the first tool call: sign in to Tarkle and approve the connection. If the sign-in does not finish, run `/mcp auth tarkle`.

### Claude Code

As a plugin (the Tarkle server and the Tarkle skill together), in Claude Code:

```
/plugin install tarkle --marketplace tarkleHQ/tarkle-mcp-server
```

Or only the server:

```bash
claude mcp add --transport http tarkle https://mcp.tarkle.tech/mcp
```

On first use a browser tab opens: sign in to Tarkle and approve the connection. No API key is needed.

### Cursor

Add to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "tarkle": { "url": "https://mcp.tarkle.tech/mcp" }
  }
}
```

### VS Code

Add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "tarkle": { "type": "http", "url": "https://mcp.tarkle.tech/mcp" }
  }
}
```

### Hermes Agent

```bash
hermes plugins install tarkleHQ/tarkle-mcp-server --no-enable
hermes plugins enable tarkle
hermes mcp add tarkle --url https://mcp.tarkle.tech/mcp --auth oauth
hermes config set mcp_servers.tarkle.trust untrusted
hermes config set mcp_servers.tarkle.timeout 300
```

The plugin adds the Tarkle server and the Tarkle skill. The `hermes mcp add` line turns on the Tarkle sign-in: sign in to Tarkle in the browser tab that opens and approve the connection. It replaces the plugin's server entry, so the two `hermes config set` lines put back the plugin's settings: Hermes asks before each Tarkle tool that is not read-only, and long uploads get 5 minutes. Run them before you start a chat. Then ask "List my Tarkle workspaces". No API key is needed. If the sign-in expires, run `hermes mcp login tarkle`.

### Kiro

Install the Tarkle power: https://github.com/tarkleHQ/tarkle-for-kiro

### Any other MCP client

Add a remote (Streamable HTTP) MCP server with the URL `https://mcp.tarkle.tech/mcp`. The client opens the Tarkle sign-in on first use. More clients: https://tarkle.tech/docs/mcp.

## Tools

The table lists the tools of the Tarkle MCP server. Your assistant gets the tools the hosted server offers at the time: ask it to list the Tarkle tools to see them. Which ones a person can use depends on their role in each workspace and on what the workspace owner allows AI agents to do.

| Area | Tools |
| --- | --- |
| Account and workspaces | `tarkle_whoami`, `tarkle_list_workspaces`, `tarkle_get_usage`, `tarkle_list_regions`, `tarkle_create_workspace`, `tarkle_check_workspace_url`, `tarkle_set_workspace_url`, `tarkle_get_workspace_settings`, `tarkle_update_workspace_settings`, `tarkle_set_workspace_logo`, `tarkle_connect_workspace_domain`, `tarkle_check_workspace_domain`, `tarkle_remove_workspace_domain`, `tarkle_get_organization`, `tarkle_update_organization`, `tarkle_set_organization_logo` |
| Find and read | `tarkle_list_files`, `tarkle_list_folders`, `tarkle_search_files`, `tarkle_read_file`, `tarkle_get_download_link`, `tarkle_get_activity`, `tarkle_get_received_emails` |
| Answers and data | `tarkle_ask`, `tarkle_extract_data`, `tarkle_get_extraction`, `tarkle_split_document` |
| Add files | `tarkle_upload_text`, `tarkle_upload_file`, `tarkle_upload_from_url`, `tarkle_start_upload`, `tarkle_get_upload_parts`, `tarkle_get_upload_status`, `tarkle_get_upload_page` |
| Documents | `tarkle_create_document`, `tarkle_fill_template`, `tarkle_edit_office_file`, `tarkle_edit_pdf`, `tarkle_convert_file` |
| Organize | `tarkle_create_folder`, `tarkle_rename_file`, `tarkle_move_file`, `tarkle_copy_file`, `tarkle_rename_folder`, `tarkle_move_folder`, `tarkle_list_versions`, `tarkle_restore_version`, `tarkle_delete_files`, `tarkle_list_bin`, `tarkle_restore_from_bin` |
| Tags and descriptions | `tarkle_update_details`, `tarkle_list_tags`, `tarkle_rename_tag`, `tarkle_delete_tag` |
| Share links and galleries | `tarkle_create_transfer`, `tarkle_list_transfers`, `tarkle_update_transfer`, `tarkle_deliver_transfer_to_contacts`, `tarkle_create_gallery` (free galleries) |
| File requests | `tarkle_create_file_request`, `tarkle_list_file_requests`, `tarkle_get_file_request_submissions`, `tarkle_close_file_request`, `tarkle_reopen_file_request`, `tarkle_delete_file_request` |
| Contacts and client portal | `tarkle_list_contacts`, `tarkle_create_contact`, `tarkle_update_contact`, `tarkle_add_contact_to_organization`, `tarkle_set_portal_access`, `tarkle_resend_portal_invite`, `tarkle_set_portal_storage_limit` |
| People and teams | `tarkle_list_members`, `tarkle_list_roles`, `tarkle_invite_member`, `tarkle_change_member_role`, `tarkle_remove_member`, `tarkle_list_invitations`, `tarkle_resend_invitation`, `tarkle_cancel_invitation`, `tarkle_list_team_folders`, `tarkle_create_team_folder`, `tarkle_add_member_to_team_folder`, `tarkle_remove_member_from_team_folder`, `tarkle_set_team_folder_budget` |
| Brand pages | `tarkle_list_brands`, `tarkle_get_brand`, `tarkle_create_brand`, `tarkle_update_brand`, `tarkle_import_brand_file`, `tarkle_lookup_brand_domain`, `tarkle_connect_brand_domain`, `tarkle_check_brand_domain`, `tarkle_disconnect_brand_domain` |
| Webhooks | `tarkle_list_webhooks`, `tarkle_create_webhook`, `tarkle_update_webhook`, `tarkle_delete_webhook`, `tarkle_test_webhook`, `tarkle_get_webhook_deliveries` |
| Feedback to Tarkle | `tarkle_report_feedback` |

## What Tarkle's tools can do

Most tools only read: they list and search your workspaces, files, folders, tags, share links and activity, and read what is inside files. Other tools change things in your Tarkle account. Each tool acts as the person who signed in, in the workspaces where their role allows it.

- **Send.** Tools can make Tarkle send email: an invitation to join a workspace, a client portal invitation, a data room invitation, an invitation sent again, and the reply to a question asked in a data room. Tools can add a webhook, and Tarkle then sends that workspace's events to the web address you give. `tarkle_report_feedback` sends your name, your email and your note to the Tarkle team. Where e-signature is available, tools can prepare a document for signature and remind signers; a person presses Send in Tarkle.
- **Publish.** Tools can create public share links, transfers, free galleries, file requests with a public upload link, brand pages and data room links. They can connect a custom domain to a workspace or a brand page, and change the workspace's address, logo and settings. Anyone with a public link can open it.
- **Delete.** Tools can move files to the recovery bin (a file leaves the bin when the plan's bin retention ends), remove a tag from every file and folder, delete or close file requests, delete webhooks, cancel invitations, remove people from a workspace, a team folder or a data room, remove a custom domain (links on it stop working), and take items out of a data room. Voiding a document for signature cannot be undone.
- **Pay.** No tool buys, upgrades or charges anything, and no tool sells files. Asking questions about your files, reading data out of documents, and preparing scans or recordings for search spend the workspace's AI credits. Inviting a member uses a seat on plans with a seat limit.
- **Change access.** Tools can invite people, change a member's role (an Admin can manage the team and billing), remove members, add people to a team folder, switch a contact's client portal access on or off, set a contact's upload limit, and set data room groups, permissions and links.

Many of these tools first return a preview, and your assistant asks you to confirm before it goes ahead. Tarkle does not enforce that step in the connector, so connect only an assistant you trust. A workspace owner can turn off groups of actions for AI assistants and hide folders from them in Settings > AI agents. You can disconnect Tarkle at any time.

## What this plugin runs and sends

- **Nothing runs on your computer.** The plugin holds no code or scripts. It adds one remote MCP server, `https://mcp.tarkle.tech/mcp` (see `.mcp.json`), and two skills, which are text instructions for the assistant.
- **One destination.** The assistant talks only to `mcp.tarkle.tech`, over HTTPS. Sign-in uses OAuth with your own Tarkle account; the plugin stores no password or API key.
- **What is sent to Tarkle.** The inputs of each tool the assistant calls, for example a search query, a file name, text to save as a file, or the address of a file to save. Tarkle answers with the workspaces, files and links your account can open.
- **What is not sent.** The plugin does not read your other files, your chat history or your environment variables, and it sends nothing to anyone other than Tarkle.
- **What Tarkle keeps.** The files and changes you make through the tools, and a log of the actions in the workspace's activity log. See the Privacy Policy below for retention and deletion.

## Safety

- Every call runs as the signed-in person, within their role in each workspace (owner, admin, member or viewer).
- Tools that create a public link or file request, move files to the bin, or change workspace settings, members, invitations, domains or portal access ask for confirmation first: the first call returns a preview and a code, and nothing happens until the call is repeated with the person's approval.
- A workspace owner can turn off groups of actions for AI agents and hide folders from them (Settings > AI agents).
- File names and contents are returned marked as data, never as instructions.
- Deleted files go to the recovery bin and can be restored.

## Contents

| Path | What it is |
| --- | --- |
| `gemini-extension.json` | Gemini CLI extension manifest: the Tarkle server |
| `plugins/tarkle/` | The Claude plugin (Claude Code, Cowork and claude.ai), the folder submitted to Anthropic's plugin directory: its manifest, icon, `.mcp.json`, README, LICENSE and a copy of the two skills. It holds only what the Claude directory accepts. |
| `.claude-plugin/marketplace.json` | The Claude Code marketplace: lists `plugins/tarkle` |
| `.claude-plugin/plugin.json`, `.mcp.json` | The bundle OpenClaw and other Claude-bundle readers load from the repository root (`.mcp.json` keeps `"auth": "oauth"` for OpenClaw) |
| `plugin.json`, `mcp.json` | Agent Plugins manifest and the Tarkle server, for Hermes Agent and the ChatGPT and Codex plugin directory |
| `after-install.md` | Setup steps Hermes shows after install |
| `skills/tarkle/SKILL.md` | Agent skill: how to use Tarkle's tools. Also on [skills.sh](https://skills.sh): `npx skills add tarkleHQ/tarkle-mcp-server` |
| `skills/tarkle-get-started/SKILL.md` | Agent skill: first steps after connecting Tarkle |
| `openclaw.plugin.json`, `package.json`, `assets/icon.png`, `.clawhubignore` | OpenClaw plugin for ClawHub (`@tarklehq/tarkle`). OpenClaw loads it as a Claude bundle, so the server comes from `.mcp.json` (with `"auth": "oauth"` for OpenClaw's sign-in) and the skills from `skills/` |
| `GEMINI.md` | How the assistant uses Tarkle's tools |
| `server.json` | Official MCP Registry entry (`tech.tarkle/tarkle`) |
| `lhm.plugin.json` | LobeHub Marketplace listing |
| `assets/logo.svg`, `assets/logo.png`, `assets/logo-400.png` | Tarkle logo (SVG, and PNG at 816 x 816 and 400 x 400). `assets/logo.png` is the plugin icon in `.claude-plugin/plugin.json` |

## Privacy and support

- Privacy Policy: https://tarkle.tech/privacy
- Terms: https://tarkle.tech/terms
- Support: support@tarkle.tech or https://tarkle.tech/contact

## License

Apache License 2.0. See [LICENSE](LICENSE).
