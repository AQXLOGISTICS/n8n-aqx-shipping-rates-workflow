# Official n8n Workflow Template — AQX Logistics 23-Country Air Freight Quote API

Importable **n8n** automation workflow connecting e-commerce checkouts, Shopify/WooCommerce stores, auto-parts shops, and AI agents to **[AQX Logistics](https://aqxlogistics.com)**' zero-auth public quote API (`GET https://aqxlogistics.com/api/v1/public/quote` & `POST https://aqxlogistics.com/api/v1/public/quote/batch`).

- **Zero API Key Required** for public read-only quotes & 23-corridor schedules (`120 req/min` per IP).
- **Official Developer Portal:** https://aqxlogistics.com/developers
- **OpenAPI 3.0.3 Spec:** https://aqxlogistics.com/openapi.json
- **Streamable-HTTP MCP Server:** `https://aqxlogistics.com/api/mcp`
- **Python SDK & CLI (PyPI):** https://pypi.org/project/aqxlogistics/
- **Go SDK (`pkg.go.dev`):** https://pkg.go.dev/github.com/AQXLOGISTICS/aqxlogistics-go

## How to Import into n8n
1. Open your n8n workspace → **Add Workflow** → **Import from File / URL**.
2. Import [`aqx_23_country_quote_workflow.json`](./aqx_23_country_quote_workflow.json).
3. Send a `POST` request to `/webhook/aqx-shipping-quote` with `{"country": "DE", "weight_kg": 12}` to receive instant live LAX-to-door air-freight quotes (`$8.50/kg` GCC/UK/HK, `$9.00/kg` EU, `$9.50/$8.50/kg` India, `$10.50/kg` Canada, `$11.00/kg` AU/NZ, `$11.90/kg` SG/MY at `8.0+ kg`, `$0` consolidation).
