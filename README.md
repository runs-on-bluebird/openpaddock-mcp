# openpaddock.ai MCP Server

Verified motorsports venue, track layout, circuit-overlap, geometry, radio frequency, and route comparison tools for drivers, coaches, teams, and AI assistants — delivered over **Streamable HTTP MCP** with zero authentication required.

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
- **Instinct:** In *Connected Apps / Integrations → Add custom MCP server*, paste `https://mcp.openpaddock.ai/mcp` (Streamable HTTP, no auth required), or text Instinct to remember `https://mcp.openpaddock.ai/mcp` as your motorsports venue & track layout MCP server.
- **Cursor / VS Code / ChatGPT / Windsurf / Perplexity:** See copy-ready configs and 1-click install links at https://openpaddock.ai.

---

## Available Tools (11)

| Tool | Type | Description |
|---|---|---|
| `search_venues` | Read-only | Search racing venues by name, former sponsor alias, state, country, nearest airport code (`near_airport`), access model, category, or geographic proximity. |
| `get_venue` | Read-only | Full canonical venue dossier: aliases, address/coords/timezone, nearest airports, contacts, media/maps, radio frequencies, all track layouts, and optional freshness/monitor health. |
| `search_track_layouts` | Read-only | Filter individual track layouts across all venues by length in miles, turn count, surface, combined multi-circuit status, state, or access model. |
| `get_track_geometry` | Read-only | Fetch on-demand track centerline GeoJSON, named corners, SVG silhouettes, aerial imagery, and layout maps. |
| `get_track_radio_frequencies` | Read-only | Look up licensed radio frequencies and callsigns for a venue, or reverse-search by frequency (MHz), callsign, or state. |
| `check_circuit_overlap` | Read-only | Analyze multi-track campus circuit composition to see which layouts conflict on shared asphalt and which can run simultaneously. |
| `compare_venues` | Read-only | Compare 2–8 venues side by side with pairwise distances and optional shortest visit order (`optimize_route=true`). |
| `resolve_venue_names` | Read-only | Batch-resolve up to 50 messy venue names or former sponsor aliases into canonical venue IDs and slugs. |
| `get_directory_stats` | Read-only | Inspect dataset coverage totals and breakdowns by state, access model, category, or data enrichment. |
| `report_venue_issue` | Human-reviewed intake | Flag wrong or missing venue/layout data for human verification (rate-limited, never overwrites canonical records directly). |
| `submit_feedback` | Human-reviewed intake | Submit product feedback, dataset/feature requests, bug reports, or inquiries. |
