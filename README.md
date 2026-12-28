# Termux TouchCtl — Perplexity plugin

Personal Perplexity plugin that bundles a remote MCP connector
**termux-touchctl** (Streamable HTTP, OAuth) pointing at
`https://spruce2611.dynv6.net/mcp`.

Tools exposed by the server: phone screen dump/screenshot, app launch,
tap/click/text/scroll/swipe/key, URL open, and `shell_cmd` inside Termux.

Files:
- `plugin.json` — Perplexity plugin manifest
- `mcp.json` — remote MCP server definition (`streamable-http`)

No credentials or secrets are stored in this repository.
