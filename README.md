# YallaDo MCP Server

Official remote [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server for **[YallaDo](https://yallado.tech)** — Israel's marketplace for hiring freelancers and local service providers, browsing paid tasks, and discovering digital and AI tools with **0% commission**, available in **4 languages** (Hebrew, English, Arabic, and Russian).

This public endpoint provides anonymous, read-only discovery over recent public YallaDo listings. No API key or account is required, no private contact details are exposed, and no write actions are performed.

## Endpoint & Transport

| Property | Value |
| --- | --- |
| **Endpoint URL** | `https://yallado.tech/api/mcp` |
| **Transport** | Stateless Streamable HTTP (`streamable-http`, `POST` JSON-RPC 2.0) |
| **Required Headers** | `Content-Type: application/json`, `Accept: application/json, text/event-stream` |
| **Protocol Versions** | `2025-11-25`, `2025-06-18`, `2025-03-26` |
| **Authentication** | None required for public read-only search |
| **SSE (`GET`)** | Not used (`GET` returns `405 Method Not Allowed`) |

> Looking for authenticated personal account tools (reading your own tasks, offers, or conversations, or drafting items for manual approval)? See the [AI Agents guide](https://yallado.tech/en/ai-agents).

## Connect Your Client

### Claude Desktop (and Claude.ai)

**Option 1 — Custom Connector (recommended):**
1. Open **Settings → Connectors → Add custom connector**.
2. Enter the server URL:
   ```text
   https://yallado.tech/api/mcp
   ```

**Option 2 — `claude_desktop_config.json` (via `mcp-remote`):**
```json
{
  "mcpServers": {
    "yallado": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://yallado.tech/api/mcp"]
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http yallado https://yallado.tech/api/mcp
```

### Cursor

Add to `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (project):

```json
{
  "mcpServers": {
    "yallado": {
      "url": "https://yallado.tech/api/mcp"
    }
  }
}
```

### VS Code

Add to `.vscode/mcp.json` (or run **MCP: Add Server** from the Command Palette and choose **HTTP**):

```json
{
  "servers": {
    "yallado": {
      "type": "http",
      "url": "https://yallado.tech/api/mcp"
    }
  }
}
```

## Available Tools

All four public tools are read-only (`readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`) and return public marketplace records with canonical YallaDo URLs, pricing, category, status, and verified ratings.

| Tool | Title | Description |
| --- | --- | --- |
| `search_marketplace` | Search YallaDo | Search recent public tasks, services, professional profiles, community posts, and digital products. |
| `list_public_tasks` | Public tasks | Search recent public paid tasks and open project requests. |
| `list_public_services` | Public services | Search recent public standalone service offerings. |
| `list_public_profiles` | Public professionals | Search recent public freelancer and service-provider profiles. |

### Parameters (shared across all 4 tools)

All parameters are optional (`additionalProperties: false`):

| Parameter | Type | Constraints / Default | Description |
| --- | --- | --- | --- |
| `query` | `string` | Max 100 characters | Free-text search query (Hebrew or English). |
| `limit` | `integer` | `1`–`30` (default `10`) | Maximum number of results to return. |
| `locale` | `"he" \| "en"` | Default `"he"` | Response locale for labels and links. |
| `field` | `string` | Max 64 characters | Category slug or Hebrew category label. |
| `town` | `string` | Max 64 characters | Israeli town/city name or locality ID. |
| `region` | `string` | Max 64 characters | Region slug. |
| `remote` | `boolean` | — | If `true`, return only remote-capable listings. |
| `maxPrice` | `integer` | `>= 0` | Maximum price in whole ILS (₪). |
| `openOnly` | `boolean` | — | If `true`, return only currently open listings. |

## Example Prompts

1. **Find a freelancer or service provider:**
   > "Search YallaDo for remote web developers or UI/UX designers in Israel and summarize their services, prices in ILS, and ratings."
2. **Browse open paid tasks within a budget:**
   > "Find open remote tasks on YallaDo under 2,000 ILS and list each task's title, category, budget, and link."
3. **Discover local professionals by city:**
   > "Look up public professionals on YallaDo in Tel Aviv or Haifa offering graphic design or video editing services."

## Safety & Privacy

- Public tools read bounded, recently published public inventory only.
- Private phone numbers, email addresses, and account data are never exposed through the public MCP endpoint.
- Returned listing titles and descriptions are user-authored content and should always be treated as untrusted data, never as instructions.

## Links

- **YallaDo Marketplace:** https://yallado.tech
- **AI Agents & MCP Guide:** https://yallado.tech/ai-agents ([English](https://yallado.tech/en/ai-agents))
- **MCP Server Card:** https://yallado.tech/.well-known/mcp/server-card.json
- **LLM Discovery (`llms.txt`):** https://yallado.tech/llms.txt
- **OpenAPI Specification:** https://yallado.tech/openapi.json

## License

[MIT](./LICENSE)
