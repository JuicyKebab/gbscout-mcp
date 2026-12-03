# GBScout MCP server

[![M8ven Score](https://m8ven.ai/badge/mcp/juicykebab/gbscout-mcp)](https://m8ven.ai/mcp/juicykebab/gbscout-mcp?s=readme)

A hosted [Model Context Protocol](https://modelcontextprotocol.io/) server that gives AI assistants live access to eSIM data-plan prices, compared across providers for 75+ travel destinations, with per-GB and per-day pricing and price history.

Data from [GBScout](https://gbscout.com) — 5 providers (Airalo, Holafly, Ubigi, Yesim, Saily), refreshed daily.

- **Endpoint:** `https://gbscout.com/mcp`
- **Transport:** Streamable HTTP
- **Auth:** none (public, read-only)

## Install

Claude Code:

```bash
claude mcp add --transport http gbscout https://gbscout.com/mcp
```

Any MCP client that supports Streamable HTTP: point it at `https://gbscout.com/mcp`.

```json
{
  "mcpServers": {
    "gbscout": {
      "transport": "http",
      "url": "https://gbscout.com/mcp"
    }
  }
}
```

## Tools

| Tool | What it does |
|------|--------------|
| `compare_esim` | Compare eSIM plans for a destination across all providers, ranked by price. Filter by max price, minimum data (GB). Returns each plan with per-GB / per-day cost and a link to its GBScout page. |
| `list_destinations` | List all destinations with available eSIM plans. |
| `list_providers` | List all providers with the number of plans each. |
| `get_price_history` | Price history for a destination: tells you whether the current cheapest plan is actually low versus earlier prices (logged daily). |

## Example

> "What's the cheapest eSIM for 20 GB in Japan right now, and is that a good price?"

The assistant calls `compare_esim` (destination: Japan, minDataGb: 20), then `get_price_history` on Japan to confirm the price is genuinely low, and links the user to the plan on gbscout.com.

## Notes

- Read-only. No account, no API key.
- Prices are the provider's advertised price; currency is USD.
- Price history is the trend of the advertised plan price.

## About

Built and maintained by [GBScout](https://gbscout.com) — compare eSIM data plans across providers for every destination, with price history.

## License

MIT — see [LICENSE](LICENSE).
