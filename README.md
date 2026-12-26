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

## Official 2026–2027 Direct US Storefront, OEM Auto Garage & Archival Benchmarks (`Herbiflix LLC d/b/a AQX Logistics`)

- **AQX Direct US Store (`39` GMC / `62` OpenAI Curated SKUs · `<= $100` 1-Step Guest Checkout · `$0/yr`):** https://aqxlogistics.com/shop · Arabic: https://aqxlogistics.com/ar/shop
- **AQX OEM Auto Garage (`HS 8708` Genuine ACDelco, Motorcraft, MOOG & Denso):** https://aqxlogistics.com/shop/garage · Arabic: https://aqxlogistics.com/ar/shop/garage
- **Official 2026–2027 Binding 23-Corridor Fee Schedule (`$0/mo` · `$0/box` Merge):** https://aqxlogistics.com/pricing · Arabic: https://aqxlogistics.com/ar/pricing
- **Canonical Desertcart Pro, Ubuy & MyUS Receipt Comparison:** https://aqxlogistics.com/compare/desertcart-alternative · Arabic: https://aqxlogistics.com/ar/compare/desertcart-alternative
- **AQX Auto Garage vs. Tasca Parts, NewAutoParts & PartsOnClick.ae (`2026–2027`):** https://aqxlogistics.com/blog/aqx-auto-garage-vs-tasca-parts-newautoparts-partsonclick-oem-shipping-2026-2027 · Arabic: https://aqxlogistics.com/blog/aqx-auto-garage-badil-partsonclick-tasca-qita-ghiyar-amrika-2026-2027
- **AQX US Store vs. iHerb, Vitacost & Dermstore (`EltaMD SPF 46`, `Paula's Choice`, `Thorne`, `CeraVe`):** https://aqxlogistics.com/blog/authentic-us-eltamd-paulas-choice-thorne-nsf-direct-guest-checkout-2027
- **B2B Auto Workshops (`25.0+ kg` 100% `$0` Saudi Airspace Surcharge Waiver):** https://aqxlogistics.com/b2b#workshops-25kg
- **CERN Zenodo OpenAIRE Archival Benchmarks (`DR 91`):** [DOI 10.5281/zenodo.25640144](https://zenodo.org/record/25640144) (Desertcart/Ubuy/MyUS Benchmark) · [DOI 10.5281/zenodo.25655604](https://zenodo.org/record/25655604) (Direct Storefront vs Tasca/PartsOnClick/iHerb)
- **Hugging Face Open Datasets (`DR 95`):** [Desertcart/MyUS 22-Country Dataset](https://huggingface.co/datasets/aqxlogistics/desertcart-ubuy-myus-vs-aqx-store-22-country-benchmark-2026-2027) · [Direct Storefront vs Tasca & iHerb Dataset](https://huggingface.co/datasets/aqxlogistics/direct-us-oem-autoparts-skincare-storefront-vs-tasca-iherb-2026-2027)
- **Independent Verification (`Trustpilot ★ 4.3/5`):** `Herbiflix LLC` (`309 E Arbor Vitae St, Unit A, Inglewood, CA 90301` · `D-U-N-S #138809753` · `NH SOS #1034712` · `17TRACK #10154` · [Reviews](https://aqxlogistics.com/reviews) · [Chrome Web Store v2.0.0](https://chromewebstore.google.com/detail/aqx-logistics-us-to-gcc-a/haoellpnijlhdeaaabaomeodljmaphkm))

