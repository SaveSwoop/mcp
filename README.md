# SaveSwoop MCP Server

[![mcptry status](https://mcptry.com/badge/com.saveswoop/mcp.svg)](https://mcptry.com/servers/com.saveswoop/mcp)

Official remote [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server for **[SaveSwoop](https://saveswoop.com)** (`com.saveswoop/mcp`).

Query live, verified promo codes, Swoopons, and automatic store discounts from Claude, ChatGPT, Gemini, Muse, Grok, or any MCP-compatible assistant. No API key or user account is required.

## Remote Endpoint

- **Streamable HTTP URL:** `https://saveswoop.com/mcp`
- **Discovery Manifest:** `https://saveswoop.com/.well-known/mcp.json`
- **Setup Guide:** `https://saveswoop.com/ai`
- **Authentication:** None (public, read-only)

## Quick Client Setup

Add this snippet to your MCP client configuration:

```json
{
  "mcpServers": {
    "saveswoop": {
      "url": "https://saveswoop.com/mcp"
    }
  }
}
```

## Available Tools

All tools are strictly read-only (`readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`) and return canonical `https://saveswoop.com/stores/<slug>` links with explicit eligibility terms and verification metadata.

| Tool | Description |
| --- | --- |
| `search_deals` | Search active promo codes, Swoopons, and automatic discounts by brand, keyword, category, or ISO 3166-1 alpha-2 country code. |
| `get_store_deals` | Retrieve active offers for a specific store by name, slug, or website domain (for example `airalo.com`). |
| `list_stores` | List published stores with category, active offer count, and canonical store URL. |
| `list_categories` | Return active categories and supported regional markets that currently have live offers. |

## Available Resources

| URI | MIME Type | Description |
| --- | --- | --- |
| `saveswoop://catalog/summary` | `application/json` | Live summary of active categories, regional markets, and published stores. |
| `saveswoop://llms.txt` | `text/markdown` | Concise Markdown index of SaveSwoop verification policies, categories, and live stores. |

## Machine-Readable Endpoints

- `https://saveswoop.com/llms.txt` (concise Markdown index)
- `https://saveswoop.com/llms-full.txt` (full live catalog of verified offers and terms)
- `https://saveswoop.com/.well-known/mcp.json` (discovery manifest)

## Editorial & Privacy Standards

- **Verified offers:** Listings are checked against official merchant pages before publishing.
- **Independent ranking:** Offers are ranked by verification status, relevance, and freshness. Affiliate commissions never influence placement.
- **Read-only & privacy-first:** The MCP server requires no authentication, collects no personal profiles, and returns only approved public catalog data.

## Links & Contact

- Website: [saveswoop.com](https://saveswoop.com)
- All Deals: [saveswoop.com/deals](https://saveswoop.com/deals)
- Media Kit: [saveswoop.com/media-kit](https://saveswoop.com/media-kit)
- Affiliate Disclosure: [saveswoop.com/disclosure](https://saveswoop.com/disclosure)
- General & Security: `hello@saveswoop.com`
- Merchant & Affiliate Partnerships: `partners@saveswoop.com`
