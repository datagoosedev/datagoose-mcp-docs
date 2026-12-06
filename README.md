# Data Goose MCP Servers (`io.github.datagoosedev`)

Public documentation, endpoint directory, authentication guide, and Official MCP Registry manifests (`servers/*/server.json`) for the **7 live Data Goose Streamable-HTTP MCP Servers** hosted on [Apify Store](https://apify.com/data-goose).

- **Apify Storefront:** https://apify.com/data-goose
- **Support:** `datagoosedev@gmail.com`

## Live Streamable-HTTP MCP Servers (7 Active)

| Registry ID | Ver | Apify Store | Streamable-HTTP MCP Endpoint | Exposed MCP Tools |
|---|---|---|---|---|
| `io.github.datagoosedev/prediction-markets-odds-mcp` | `1.0.3` | [Listing](https://apify.com/data-goose/prediction-markets-odds-mcp) | `https://data-goose--prediction-markets-odds-mcp.apify.actor/mcp` | `get_trending_prediction_markets`, `search_prediction_markets`, `compare_prediction_markets` |
| `io.github.datagoosedev/sec-edgar-funding-insider-mcp` | `1.0.3` | [Listing](https://apify.com/data-goose/sec-edgar-funding-insider-mcp) | `https://data-goose--sec-edgar-funding-insider-mcp.apify.actor/mcp` | `search_startup_form_d_raises`, `search_sec_insider_trades`, `get_sec_company_filings` |
| `io.github.datagoosedev/substack-markdown-rag-mcp` | `1.0.3` | [Listing](https://apify.com/data-goose/substack-markdown-rag-mcp) | `https://data-goose--substack-markdown-rag-mcp.apify.actor/mcp` | `list_substack_posts`, `extract_substack_post_markdown`, `search_substack` |
| `io.github.datagoosedev/uk-companies-house-registry-mcp` | `1.0.5` | [Listing](https://apify.com/data-goose/uk-companies-house-registry-mcp) | `https://data-goose--uk-companies-house-registry-mcp.apify.actor/mcp` | `search_uk_companies`, `get_uk_company_profile`, `get_uk_company_filings` |
| `io.github.datagoosedev/uk-public-tenders-ocds-mcp` | `1.0.4` | [Listing](https://apify.com/data-goose/uk-public-tenders-ocds-mcp) | `https://data-goose--uk-public-tenders-ocds-mcp.apify.actor/mcp` | `search_uk_public_tenders`, `get_uk_tenders_market_summary`, `lookup_uk_tender_by_ocid` |
| `io.github.datagoosedev/us-sam-gov-contracts-grants-mcp` | `1.0.3` | [Listing](https://apify.com/data-goose/us-sam-gov-contracts-grants-mcp) | `https://data-goose--us-sam-gov-contracts-grants-mcp.apify.actor/mcp` | `search_sam_gov_opportunities`, `get_sam_gov_opportunity`, `search_usaspending_awards`, `search_federal_grants` |
| `io.github.datagoosedev/wayback-archive-intel-mcp` | `1.0.4` | [Listing](https://apify.com/data-goose/wayback-archive-intel-mcp) | `https://data-goose--wayback-archive-intel-mcp.apify.actor/mcp` | `get_wayback_timeline`, `extract_wayback_snapshot`, `diff_wayback_snapshots`, `search_internet_archive`, `get_archive_item` |

## Authentication & Headers

All 7 standby MCP endpoints require an Apify API token passed as a Bearer header:

```text
Authorization: Bearer <APIFY_API_TOKEN>
```

- **`uk-companies-house-registry-mcp` (Optional BYOK Header):** Pass `X-Companies-House-API-Key: <YOUR_CH_KEY>` for isolated per-key Companies House rate-limit buckets (`600 req / 5 min`).

### Example Client Configuration (`claude_desktop_config.json` / Cursor)

```json
{
  "mcpServers": {
    "sec-edgar-funding-insider": {
      "url": "https://data-goose--sec-edgar-funding-insider-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

### Example Streamable-HTTP `initialize` Check

```bash
curl -sS -X POST "https://data-goose--prediction-markets-odds-mcp.apify.actor/mcp" \
  -H "Authorization: Bearer $APIFY_API_TOKEN" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"client","version":"1.0"}}}'
```

## Archived / Delisted Servers

The following legacy Apify Store listings have been delisted and marked `deprecated` in the Official MCP Registry:

- `io.github.datagoosedev/eu-public-tenders-ted-boamp-mcp`
- `io.github.datagoosedev/france-sirene-bodacc-mcp`
- `io.github.datagoosedev/spain-borme-registry-mcp`

## License

Documentation and registry manifests in this repository are licensed under the [MIT License](./LICENSE).
