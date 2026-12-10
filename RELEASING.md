# Releasing

The plugin holds no code: the tools live on the Fyden MCP server (`https://mcp.fyden.co`, in the `myfeedin-lp` repo). This repo only changes when the skills, the README or the listing fields need to follow the server.

## When to touch it

- A tool is added, renamed or removed on the server: update the skill that mentions it.
- What the server reads, stores or sends changes: update "Data this plugin sends and reads" in the README. The directory's security scan compares the README with what the plugin does.
- Outreach tools stay out of the skills: they are only listed to the workspaces that still have Outreach.

## Release

1. Make the change.
2. Raise `version` (same number) in `.claude-plugin/plugin.json`, in the `fyden` entry of `.claude-plugin/marketplace.json`, and in `.grok-plugin/plugin.json`.
3. Add a line to `CHANGELOG.md`.
4. Check: `claude plugin validate .`
5. Commit, then tag: `claude plugin tag .` (creates `fyden--v<version>` after checking both manifests agree).
6. Push the commit and the tag.

The directory tracks the default branch: it picks up the new commit on its own, or from **Check for new commits** in the submission. A first listing gets a human review; later versions are held only when a check flags them. The live listing keeps serving the last published version until the new one is published.

## Grok Build

- `.grok-plugin/plugin.json` repeats the skills and the MCP server inline (`mcpServers`), `.grok-plugin/mcp.json` the server alone: keep them in step with `.mcp.json`.
- The official xAI marketplace (github.com/xai-org/plugin-marketplace) pins a 40-character commit SHA. To ship an update there, open a PR that bumps the `sha` of the `fyden` entry and regenerates their index; don't add a second entry.

## Rules from the directory

- Never add `hooks/register.js` (a "mod"): only Verified organizations may ship one.
- No credentials in files, no binaries other than images and fonts, no symlinks.
- Fewer than 512 files in the plugin, each under 5 MiB (256 KiB for text).
- The plugin `name` (`fyden`) is permanent.
