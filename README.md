# FindCheaperUAE MCP server

[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/findcheaperuae/findcheaperuae-mcp)
[![FindCheaperUAE MCP connector](https://glama.ai/mcp/connectors/com.findcheaperuae/prices/badges/score.svg)](https://glama.ai/mcp/connectors/com.findcheaperuae/prices)

**UAE prices for AI assistants.** A public [Model Context Protocol](https://modelcontextprotocol.io) server that answers with live prices from 94 online stores in the United Arab Emirates (noon, Amazon.ae, Lulu, Sharaf DG, Union Coop, Virgin Megastore and many more): which store sells a product cheapest right now, delivery included, its price history, promo codes and recent price drops.

- **Endpoint:** `https://findcheaperuae.com/mcp` (Streamable HTTP, protocol 2025-06-18, no key, no sign-up)
- **Website:** [findcheaperuae.com](https://findcheaperuae.com) · **For AI:** [findcheaperuae.com/ai.html](https://findcheaperuae.com/ai.html)
- **Registry:** `com.findcheaperuae/prices` in the official MCP registry
- **ChatGPT:** the approved [FindCheaperUAE app](https://chatgpt.com/plugins/plugin_asdk_app_6b1aff0a8a9081918253e709e2449c28)
- **Claude:** in [Claude's connector directory](https://claude.ai/directory/54b1797c-8d9a-4011-b49d-2a0fb7b6404e)
- **Open data:** [uae-price-data](https://github.com/findcheaperuae/uae-price-data), supermarket price levels, grocery prices and a discount check as CSV files

This repository holds the documentation only; the server runs at the endpoint above.

## Connect

**Claude Code**

```sh
claude mcp add --transport http findcheaperuae https://findcheaperuae.com/mcp
```

**Claude Desktop and claude.ai:** Settings → Connectors → Add custom connector → `https://findcheaperuae.com/mcp`

**Cursor** (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "findcheaperuae": { "url": "https://findcheaperuae.com/mcp" }
  }
}
```

**VS Code** (`.vscode/mcp.json`)

```json
{
  "servers": {
    "findcheaperuae": { "type": "http", "url": "https://findcheaperuae.com/mcp" }
  }
}
```

**Any client that only speaks stdio**

```json
{
  "mcpServers": {
    "findcheaperuae": { "command": "npx", "args": ["-y", "mcp-remote", "https://findcheaperuae.com/mcp"] }
  }
}
```

## Tools

All tools are read-only.

| Tool | What it answers |
| --- | --- |
| `search_uae_products` | Products by name, brand, model number or barcode, optionally in a price range or at one store: each product's lowest current price, the store and how many stores sell it |
| `compare_uae_prices` | Every UAE store's current price for one product, cheapest first, with delivery fees, stock and when each price was checked |
| `calculate_best_deal` | The lowest total for one product: price plus stated delivery, and what a listed promo code would take off |
| `find_uae_coupons` | Promo codes for UAE online stores, with their terms and expiry |
| `get_product_price_history` | A product's price history at each store: lowest and highest seen, 30- and 90-day lows, number of changes |
| `get_trending_uae_deals` | Recent price drops, each checked against the product's own history and the other stores' prices |
| `list_uae_stores` | The stores compared, what each one sells and its delivery terms |
| `list_uae_categories` | FindCheaperUAE's price pages by category, each with its lowest price |

Example questions an assistant can answer with them:

- "Where is the iPhone 17 Pro Max 256GB cheapest in the UAE?"
- "Is AED 1,099 a good price for the Sony WH-1000XM6?"
- "Cheapest 10 kg basmati rice in Dubai"
- "noon promo code"

## Without MCP

The same search as plain JSON, for scripts and agents that don't speak MCP:

```sh
curl "https://findcheaperuae.com/.well-known/search?q=airpods+pro+3&format=json"
```

OpenAPI description: [findcheaperuae.com/openapi.json](https://findcheaperuae.com/openapi.json)

## Limits and fair use

- Clients other than ChatGPT: 30 tool calls a minute and 3,000 a day per client, answered from FindCheaperUAE's own price database (each price comes with the time it was checked).
- Please link the product pages the answers give and name FindCheaperUAE as the source.
- Amazon.ae prices are shown with the time they were checked; they may have changed since.

## About

FindCheaperUAE is a free price comparison for the UAE: it reads prices from the stores themselves, matches the same product across stores by barcode, model number and title, compares groceries per kg or litre, and checks deals against real price history. It earns from affiliate links at some stores; the cheapest store is always listed first.

Questions: support@findcheaperuae.com
