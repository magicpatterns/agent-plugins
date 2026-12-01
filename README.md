# Magic Patterns plugins

Official [Magic Patterns](https://www.magicpatterns.com) plugins for **Claude Code**,
**Cursor**, and **OpenAI Codex**. Each plugin connects the Magic Patterns MCP server
(`https://mcp.magicpatterns.com/mcp`) so your agent can create, edit, and read Magic
Patterns designs. The plugins ship no skills.

> **This repository is generated.** The source of truth is `agent-plugins/` in the Magic
> Patterns monorepo, and this README, both catalogs, and every plugin tree here are written
> by `agent-plugins/scripts/export-plugins.mjs`. Don't edit them here; they're overwritten
> on the next export.

## Layout

Each top-level directory is a self-contained plugin source that an independent marketplace
can review in isolation:

```
.claude-plugin/marketplace.json        Claude Code catalog (must live at the repo root)
.cursor-plugin/marketplace.json        Cursor catalog (must live at the repo root)
claude-code/plugins/magic-patterns/    Claude Code plugin — manifest, .mcp.json
cursor/                                Cursor plugin       — manifest, mcp.json
codex/                                 Codex plugin        — manifest, .mcp.json
```

All three connect the same MCP server; only the per-tool packaging differs.

## Install

**Claude Code**

```
/plugin marketplace add magicpatterns/agent-plugins
/plugin install magic-patterns@magic-patterns
```

**Cursor** — install from the Cursor Marketplace, or for local testing copy `cursor/` to
`~/.cursor/plugins/local/magic-patterns` and restart.

**Codex** — install `codex/` via the Codex plugin directory (`/plugins`), or add the MCP
server to `~/.codex/config.toml` as `[mcp_servers.magic-patterns]` with
`url = "https://mcp.magicpatterns.com/mcp"`.

## License

MIT — see [LICENSE](./LICENSE).
