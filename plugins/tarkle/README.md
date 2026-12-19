# Tarkle for Claude

Tarkle is a file sharing service. People keep their files in workspaces, send files with a public link and collect files from other people with a file request link. This plugin connects Claude to your Tarkle account, so Claude can find, read, upload and organize your files, and create share links and file requests for you, from Claude Code, Cowork and claude.ai.

## Install

Add Tarkle from the Claude directory, in Claude Code, Cowork or claude.ai. Claude opens a Tarkle sign-in page the first time it uses it.

## What it adds

- **The Tarkle connector**: Tarkle's hosted MCP server at `https://mcp.tarkle.tech/mcp`. You sign in with your own Tarkle account; no API key is needed.
- **Two skills**: `tarkle` (how to use Tarkle's tools) and `tarkle-get-started` (first steps after connecting). They are text instructions for Claude.

## What you can do

- **Find and read:** list workspaces, folders and files, search the words inside files, read a file, and get a short-lived download link.
- **Upload:** save text or a small file, fetch a file from a public web address, upload a larger file in parts (Tarkle gives the assistant secure upload links, the file is sent straight to Tarkle's storage, and the upload is then finished), or open a browser upload page for a file only you have.
- **Organize:** create, rename, move and copy files and folders, set tags and descriptions, delete files to the recovery bin and restore them.
- **Send:** create a public share link for files, list your links, and make a link view only or change its expiry.
- **Receive:** create a file request link that collects uploads into a folder, list requests, read what was submitted, and close, reopen or delete a request.

Tarkle acts as the signed-in person and only reaches the workspaces and files that person can open. Your assistant asks you to confirm public share links, file requests and deletions before they happen. Deleted files go to the recovery bin.

## What Tarkle's tools can do

- **Publish.** Tools can create public share links and file requests with a public upload link. Anyone who has a public link can open it.
- **Delete.** Tools can move files to the recovery bin (a file leaves the bin when the plan's retention ends), and close or delete file requests. Deleting a file request does not delete the files that were submitted.
- **Fetch.** `tarkle_upload_from_url` fetches a file from a public web address you give it and saves it in your workspace (up to 50 MB).
- **Pay.** No tool buys, upgrades or charges anything, and no tool sells files.
- **Other people.** No tool sends email, invites people, changes who has access to a workspace, or reports on who opened or downloaded a link.

Many of these tools first return a preview, and your assistant asks you to confirm before it goes ahead. Tarkle checks the confirmation code, but an assistant could pass it on without asking you, so connect only an assistant you trust. A workspace owner can turn off groups of actions for AI assistants and hide folders from them in Settings > AI agents. You can disconnect Tarkle at any time.

## AI models

No AI model writes an answer in this plugin: Claude, the assistant you chose, writes everything it tells you.

When you search or read a file that Tarkle has not prepared for search yet (a Word or text file, a PDF, a scan or an audio or video recording), Tarkle prepares it first, and the text of that file is sent to AI providers. By default these are OpenAI models (search indexing, text recognition of scans and speech transcription, routed through Vercel's AI Gateway), and a document-reading service, Reducto, may read scanned pages. If the workspace's organization has added its own Anthropic, Google or OpenAI key, that provider does the text recognition and the indexing text instead, and bills the key's owner; search vectors and speech transcription still use OpenAI on the workspace's AI credits. Tarkle does not use your files to train AI models. Files Tarkle has already prepared need no further AI processing.

## What this plugin runs and sends

- **Nothing runs on your computer.** The plugin holds no code or scripts: one remote MCP server and two skills.
- **One service.** Claude talks only to Tarkle's MCP server at `mcp.tarkle.tech`, over HTTPS. Sign-in uses OAuth with your Tarkle account; the plugin stores no password or key.
- **What is sent to Tarkle.** The inputs of each tool Claude calls, for example a search query, a file name, text to save as a file, or the address of a file to save. Tarkle answers with the workspaces, files and links your account can open.
- **What is not sent.** The plugin does not read your other files, your chat history or your environment variables, and sends nothing to anyone other than Tarkle, except the file preparation described under AI models.
- **What Tarkle keeps.** The files and changes you make through the tools, and a record of those actions in the workspace's activity log.

## Privacy and support

- Privacy Policy: https://tarkle.tech/privacy
- Terms: https://tarkle.tech/terms
- Documentation: https://tarkle.tech/docs/mcp/claude
- Support: https://tarkle.tech/contact

## License

Apache License 2.0. See the LICENSE file in this folder.
