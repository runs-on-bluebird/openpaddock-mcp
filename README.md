# openpaddock.ai MCP Server

Verified motorsports venue, track layout, and circuit-composition data for drivers, coaches, teams, and AI assistants — delivered over **Streamable HTTP MCP** with zero authentication required.

- **Remote MCP Endpoint:** `https://mcp.openpaddock.ai/mcp`
- **Website & Docs:** https://openpaddock.ai/docs
- **Privacy Policy:** https://openpaddock.ai/privacy
- **Terms of Use:** https://openpaddock.ai/terms
- **Support:** support@openpaddock.ai

---

## Install in Gemini CLI

```bash
gemini extensions install https://github.com/runs-on-bluebird/openpaddock-mcp
```

Or add the remote MCP server directly:

```bash
gemini mcp add --transport http openpaddock https://mcp.openpaddock.ai/mcp
```

## Install in Other AI Clients

- **Claude.ai / Claude Desktop:** *Settings → Connectors → Add custom connector* → `https://mcp.openpaddock.ai/mcp`
- **Claude Code CLI:**
  ```bash
  claude mcp add --transport http openpaddock https://mcp.openpaddock.ai/mcp
  ```
- **Grok CLI:**
  ```bash
  grok mcp add --transport http openpaddock https://mcp.openpaddock.ai/mcp
  ```
- **Cursor / VS Code / ChatGPT / Windsurf / Perplexity:** See copy-ready configs and 1-click install links at https://openpaddock.ai.

---

## Available Tools

| Tool | Type | Description |
|---|---|---|
| `search_venues` | Read-only | Search racing venues by name, former sponsor alias, state, country, access model, category, or geographic proximity. |
| `get_venue` | Read-only | Full canonical venue dossier: aliases, address/coords/timezone, nearest airports, contacts, media/maps, radio frequencies, and all track layouts (including combined & component circuits). |
| `report_venue_issue` | Human-reviewed intake | Flag wrong or missing venue/layout data for human verification (rate-limited, never overwrites canonical records directly). |
| `submit_feedback` | Human-reviewed intake | Submit product feedback, dataset/feature requests, bug reports, or inquiries. |
