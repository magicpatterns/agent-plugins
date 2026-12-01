# Magic Patterns — Codex plugin

Use [Magic Patterns](https://www.magicpatterns.com) from OpenAI Codex. Bundles the Magic Patterns MCP server (`.mcp.json`).
The plugin currently ships only the MCP server config, with no skills.

## Install

Install from the [ChatGPT and Codex plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6a585f804ad08191931907c9dc46a985)
(or `/plugins` in the Codex CLI), or add the MCP server directly by
copying the `magic-patterns` block from `.mcp.json` into `~/.codex/config.toml` as
`[mcp_servers.magic-patterns]` (set `url = "https://mcp.magicpatterns.com/mcp"`).

> Generated from `agent-plugins/` in the Magic Patterns monorepo. Do not edit here; edit
> the source of truth and re-run the export.
