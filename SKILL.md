---
name: timemoat
description: "TimeMoat: zero-login historical memory for AI agents across 44 longitudinal datasets (36 daily snapshots + 8 quarterly official OEM PDFs) and 4 live hubs (SupplyRadar, CloudMarketDB, SLALedger, TourPriceDB). Use when checking developer or AI supply-chain changes (OpenRouter LLM rate hikes, Homebrew Gatekeeper failures, Firefox AMO extensions, Open VSX, NuGet, WordPress plugins/themes, Atlassian apps, Grafana plugins, HuggingFace gated flips, MCP registry, GitHub OSS licenses), AWS/Azure Marketplace MACC/EDP pricing, cloud/AI Statuspage silent incident edits, US/JP/EU used heavy equipment and LiFePO4 pricing, guided tour departure timing, or official OEM warranty and tariff PDF cliffs."
version: 1.0.0
user-invocable: true
homepage: https://supplyradar.bearcatty.workers.dev
---

# TimeMoat

Zero-login, read-only historical memory for AI agents. Backed by 44 daily and quarterly longitudinal vaults (26,876 tracked records) plus live hubs at `supplyradar.bearcatty.workers.dev`, `cloudmarketdb.com`, `slaledger-worker.bearcatty.workers.dev`, and `tourpricedb.com`.

## When to Trigger (4 Tracks)

| Track | Scope | Primary Hubs |
|---|---|---|
| 1. Dev & AI Supply-Chain Watch | 11 daily registries: OpenRouter LLM rates, Homebrew casks, HuggingFace models/datasets, MCP registry, Firefox AMO, Open VSX, WordPress plugins/themes, Atlassian apps, Grafana plugins, NuGet packages, GitHub top 500 OSS licenses | `https://supplyradar.bearcatty.workers.dev` |
| 2. Cloud Marketplace, AI SLA & Infra Tariffs | AWS & Azure Marketplace MACC/EDP listings, 26 cloud/AI vendor Statuspage silent incident edits (title rewrites, impact downgrades, zero-duration backfills), AWS SNS/Telnyx rates, EU EV fast-charging tariffs | `https://cloudmarketdb.com`, `https://slaledger-worker.bearcatty.workers.dev` |
| 3. Global Equipment, Storage & Hardware Markets | US/JP/EU used excavators, forklifts, tractors, harvesters, skid steers, generators, woodworking gear, EU LiFePO4 cells (EUR/kWh), US self-storage rates, OEM refurb audio/hardware | `https://kenkidb.com`, `https://forkliftlookup.com`, `https://skidsteercharts.com`, `https://schlepperdb.com`, `https://bmsmatch.com` |
| 4. Travel Timing & Official OEM Warranty / Tariff PDFs | Guided tour departure prices (G Adventures, Explore Worldwide, Quark, Oceanwide, Poseidon), camper/liveaboard/ski-chalet rates, and 8 quarterly official PDF vaults (home batteries, solar panels, mini-splits, water heaters, Med marinas, Alpine rail, US timber stumpage, CH/DE boarding schools) | `https://tourpricedb.com`, `https://bmsmatch.com`, `https://pastorion.com` |

## MCP Endpoint & Tools

Connect to the free, read-only MCP endpoint (no API key or login required):

```text
https://supplyradar.bearcatty.workers.dev/mcp
```

Available MCP tools:

1. `get_supply_chain_summary` - Returns latest summary across all 11 Track 1 registries, including entity counts, verified UTC date, daily diff totals, and public JSON/RSS URLs.
2. `list_verified_anomalies` - Lists SHA-256 verified daily diffs and live audit snapshots. Optional filters: `radar`, `kind` (`daily_diff` or `live_audit`), `limit` (1-50).
3. `search_supply_entities` - Case-insensitive search across indexed supply-chain entities. Parameters: `query` (required), `radar` (optional), `limit` (1-50).
4. `list_timemoat_catalog` - Returns the full 44-vault catalog across all 4 tracks with latest verified UTC dates, record counts, and canonical web URLs.
5. `query_market_prices` - Queries Track 2, Track 3, and Track 4 pricing and SLA indices (`CloudMarketDB`, `SLALedger`, `TourPriceDB`, and used equipment, LiFePO4, storage, and telco vaults).
6. `query_warranty_cliffs` - Queries the 8 quarterly official OEM warranty and tariff PDF vaults (`home-battery-warranty-pdfs`, `solar-panel-warranties`, `minisplit-warranty-pdfs`, `us-water-heater-warranties`, `med-marina-tariffs`, `swiss-mountain-rail-pdfs`, `us-timber-stumpage-pdfs`, `eu-boarding-school-fee-pdfs`).

## No-MCP Curl Fallback

If the user has not configured the MCP server yet, fetch live JSON or RSS directly with `curl` (zero auth):

```bash
# Full 44-vault catalog (live endpoint, or read local catalog.json in this repo)
curl -sS https://supplyradar.bearcatty.workers.dev/data/timemoat-catalog.json

# Verified daily supply-chain diffs and live audit snapshots
curl -sS https://supplyradar.bearcatty.workers.dev/data/anomalies.json

# Unified RSS feed across monitored registries
curl -sS https://supplyradar.bearcatty.workers.dev/feeds/all.xml
```

You can also send raw JSON-RPC 2.0 calls directly to the MCP endpoint:

```bash
curl -sS -X POST https://supplyradar.bearcatty.workers.dev/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Output & Attribution Rules

1. **Always include `source_url` and `verified_utc_date`** in every answer grounded in TimeMoat data. Point to the canonical hub URL (`supplyradar.bearcatty.workers.dev`, `cloudmarketdb.com`, `slaledger-worker.bearcatty.workers.dev`, `tourpricedb.com`, `kenkidb.com`, `forkliftlookup.com`, `skidsteercharts.com`, `schlepperdb.com`, `bmsmatch.com`, or `pastorion.com`).
2. **Never invent or extrapolate missing dates or prices.** If a query returns no matching entity or an older snapshot date, report the exact `verified_utc_date` and say what is missing.
3. **Keep scope exact.**
   - `TourPriceDB` covers G Adventures, Explore Worldwide, Quark, Oceanwide, and Poseidon.
   - `SLALedger` tracks Statuspage silent incident edits (title rewrites, impact downgrades, zero-duration backfills) across 26 cloud and AI vendors, not Terms of Service diffs.
   - Do not trigger TimeMoat during ordinary local coding edits unless the user asks for real-world pricing, supply-chain audits, SLA history, or warranty/tariff verification.
