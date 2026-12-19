# Tarkle MCP server

<img src="assets/logo.png" alt="Tarkle" width="64" height="64">

**Upload, manage and share your files.**

Tarkle is a file sharing service. Connect it to your AI assistant to find, read, upload and organize your files, create public share links and collect files with file request links.

- Server: `https://mcp.tarkle.tech/mcp` (Streamable HTTP)
- Sign-in: OAuth 2.1 with your own Tarkle account (dynamic client registration, PKCE). No API key.
- Website: https://tarkle.tech
- Docs: https://tarkle.tech/docs/mcp

This repository holds the Gemini CLI extension and the client setup. The server itself is hosted by Tarkle; there is nothing to install or run.

## What you can do

- **Find and read.** List workspaces, folders and files, search the words inside files, read a file into your session, and get a short-lived download link.
- **Upload.** Save text or a small file, fetch a file from a public web address, or open a browser upload page for larger files.
- **Organize.** Create, rename, move and copy files and folders, set tags and descriptions, and move files to the recovery bin and restore them.
- **Send.** Create a public share link for files, list your links, and make a link view only or change its expiry.
- **Receive.** Create a file request link that collects uploads into a folder, read what was submitted, and close, reopen or delete a request.

The assistant acts as you, within your role in each workspace. It asks before it creates a public link or file request, or moves files to the bin.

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

Your assistant gets the tools the hosted server offers at the time: ask it to list the Tarkle tools to see them. Which ones a person can use depends on their role in each workspace.

| Area | Tools |
| --- | --- |
| Account and workspaces | `tarkle_whoami`, `tarkle_list_workspaces` |
| Find and read | `tarkle_list_files`, `tarkle_list_folders`, `tarkle_search_files`, `tarkle_read_file`, `tarkle_get_download_link` |
| Add files | `tarkle_upload_text`, `tarkle_upload_file`, `tarkle_upload_from_url`, `tarkle_start_upload`, `tarkle_get_upload_parts`, `tarkle_complete_upload`, `tarkle_get_upload_page` |
| Organize | `tarkle_create_folder`, `tarkle_rename_file`, `tarkle_move_file`, `tarkle_copy_file`, `tarkle_rename_folder`, `tarkle_move_folder`, `tarkle_update_details`, `tarkle_delete_files`, `tarkle_list_bin`, `tarkle_restore_from_bin` |
| Share links | `tarkle_create_transfer`, `tarkle_list_transfers`, `tarkle_update_transfer` |
| File requests | `tarkle_create_file_request`, `tarkle_list_file_requests`, `tarkle_get_file_request_submissions`, `tarkle_close_file_request`, `tarkle_reopen_file_request`, `tarkle_delete_file_request` |

## What Tarkle's tools can do

- **Publish.** Tools can create public share links and file requests with a public upload link. Anyone who has a public link can open it.
- **Delete.** Tools can move files to the recovery bin (a file leaves the bin when the plan's retention ends), and close or delete file requests. Deleting a file request does not delete the files that were submitted.
- **Fetch.** `tarkle_upload_from_url` downloads a file from a public https address you give it and saves it in your workspace (up to 50 MB).
- **Pay.** No tool buys, upgrades or charges anything, and no tool sells files.
- **Other people.** No tool sends email, invites people, changes who has access to a workspace, or reports on who opened or downloaded a link.

Many of these tools first return a preview, and your assistant asks you to confirm before it goes ahead. Tarkle checks the confirmation code, but an assistant could pass it on without asking you, so connect only an assistant you trust. A workspace owner can turn off groups of actions for AI assistants and hide folders from them in Settings > AI agents. You can disconnect Tarkle at any time.

## AI models

No AI model writes an answer in this connector: your own assistant writes everything it tells you. When you search or read a file that Tarkle has not prepared for search yet (a Word or text file, a PDF, a scan or an audio or video recording), Tarkle prepares it first, and the text of that file is sent to AI providers. By default these are OpenAI models (search indexing, text recognition of scans and speech transcription, routed through Vercel's AI Gateway), and a document-reading service, Reducto, may read scanned pages. If the workspace's organization has added its own Anthropic, Google or OpenAI key, that provider does the text recognition and the indexing text instead, and bills the key's owner; search vectors and speech transcription still use OpenAI on the workspace's AI credits. Tarkle does not use your files to train AI models.

## What this plugin runs and sends

- **Nothing runs on your computer.** The plugin holds no code or scripts. It adds one remote MCP server, `https://mcp.tarkle.tech/mcp` (see `.mcp.json`), and two skills, which are text instructions for the assistant.
- **One destination.** The assistant talks only to `mcp.tarkle.tech`, over HTTPS. Sign-in uses OAuth with your own Tarkle account; the plugin stores no password or API key.
- **What is sent to Tarkle.** The inputs of each tool the assistant calls, for example a search query, a file name, text to save as a file, or the address of a file to save. Tarkle answers with the workspaces, files and links your account can open.
- **What is not sent.** The plugin does not read your other files, your chat history or your environment variables, and it sends nothing to anyone other than Tarkle.
- **What Tarkle keeps.** The files and changes you make through the tools, and a log of the actions in the workspace's activity log. See the Privacy Policy below for retention and deletion.

## Safety

- Every call runs as the signed-in person, within their role in each workspace (owner, admin, member or viewer).
- Tools that create a public link or file request, move files to the bin, or reopen or delete a file request ask for confirmation first: the first call returns a preview and a code, and nothing happens until the assistant calls again with the code.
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
