# TimeMoat

**44-in-1 real-world historical memory for AI agents.** Daily longitudinal snapshots and official OEM PDF diffs across developer supply chains, cloud/AI pricing and Statuspage edits, 3-continent used equipment markets, and travel/warranty cliffs. Zero login, free read-only MCP, MIT licensed.

LLMs are frozen at training time and cannot backfill yesterday's prices, silent registry changes, or overwritten OEM warranty PDFs. TimeMoat connects Claude Code, Cursor, Windsurf, Codex, and Gemini CLI to 44 live longitudinal vaults (36 daily + 8 quarterly multimodal PDFs, 26,876 tracked records) through one skill and one free read-only MCP endpoint.

## 30-Second Quickstart

Install the skill in one command:

```bash
npx skills add bearcatty/timemoat
```

Add the free read-only MCP server to Claude Desktop, Cursor, Claude Code, or Windsurf (`mcp-config.json`):

```json
{
  "mcpServers": {
    "timemoat": {
      "url": "https://supplyradar.bearcatty.workers.dev/mcp"
    }
  }
}
```

No API key or account is required. If you do not use MCP, the skill falls back directly to public JSON and RSS feeds via `curl`.

## 4 Tracks (Copy-Paste Prompts)

| Track | Coverage | Copy-Paste Prompt |
|---|---|---|
| **1. Dev & AI Supply-Chain Watch** | 11 daily registries via [SupplyRadar](https://supplyradar.bearcatty.workers.dev): OpenRouter LLM rates, Homebrew casks, HuggingFace models/datasets, MCP registry, Firefox AMO, Open VSX, WordPress plugins/themes, Atlassian apps, Grafana plugins, NuGet, GitHub top 500 OSS licenses | `Use timemoat to check which OpenRouter models changed price or which Homebrew casks failed Gatekeeper or were disabled in the latest snapshot.` |
| **2. Cloud Marketplace, AI SLA & Infra Tariffs** | [CloudMarketDB](https://cloudmarketdb.com) (AWS & Azure MACC/EDP listings), [SLALedger](https://slaledger-worker.bearcatty.workers.dev) (26 cloud/AI vendor Statuspage silent edits), AWS SNS/Telnyx telco rates, EU EV fast-charging tariffs | `Use timemoat to verify AWS/Azure Marketplace MACC pricing and check SLALedger for recent Statuspage title rewrites, impact downgrades, or zero-duration backfills.` |
| **3. Global Equipment, Storage & Hardware** | US, Japan, and EU used excavators, forklifts, tractors, harvesters, skid steers, generators, woodworking gear, EU LiFePO4 cells (EUR/kWh), US self-storage (20 cities), OEM refurbs | `Use timemoat to check current used market price bands for Komatsu excavators, Linde forklifts, or EU LiFePO4 prismatic cells (EUR/kWh).` |
| **4. Travel Timing & OEM Warranty / Tariff PDFs** | [TourPriceDB](https://tourpricedb.com) (G Adventures, Explore Worldwide, Quark, Oceanwide, Poseidon), camper/liveaboard/ski-chalet rates, plus 8 quarterly official OEM warranty and tariff PDF vaults | `Use timemoat to find the cheapest departure months on TourPriceDB for G Adventures or Explore Worldwide, and check registration cliffs in Victron, Mitsubishi, or Rheem warranty PDFs.` |

## Real Caught Anomalies

Examples pulled directly from live daily snapshots (verified UTC dates):

- **OpenRouter LLM rate jump (`ai-model-rates`)**: `openai/gpt-oss-120b` prompt rate moved `$0.037/1M -> $0.090/1M` (`+143.2%`), completion moved `$0.170/1M -> $0.360/1M` (`+111.8%`).
- **Homebrew macOS Gatekeeper failures (`brew-cask-watch`)**: `627` casks currently fail Gatekeeper checks (including `alacritty` v0.17.0 and `qbittorrent` v5.2.3), alongside `218` deprecated and `856` disabled casks (`arc`, `whatsapp@beta`).
- **Cloud & AI Statuspage silent edits (`SLALedger`)**: Continuous 10-minute polling across 26 cloud and AI vendor Statuspages logs silent incident title rewrites, severity/impact downgrades, and zero-duration incident backfills that disappear from public status history.

## MCP Tools & Direct Feeds

Endpoint: `https://supplyradar.bearcatty.workers.dev/mcp`

| Tool | Purpose |
|---|---|
| `get_supply_chain_summary` | Latest summary across all 11 Track 1 registries with counts, verified UTC date, and diff totals |
| `list_verified_anomalies` | SHA-256 verified daily diffs and live audit snapshots (filter by `radar`, `kind`, `limit`) |
| `search_supply_entities` | Search indexed AI models, Homebrew casks, extensions, plugins, MCP servers, and OSS repos |
| `list_timemoat_catalog` | Full 44-vault catalog across all 4 tracks with latest UTC dates, record counts, and canonical URLs |
| `query_market_prices` | Query CloudMarketDB, SLALedger, TourPriceDB, telco, storage, LiFePO4, and used equipment indices |
| `query_warranty_cliffs` | Query the 8 quarterly official OEM warranty and tariff PDF vaults |

Direct zero-auth HTTP endpoints:

- Anomalies JSON: `https://supplyradar.bearcatty.workers.dev/data/anomalies.json`
- Unified RSS feed: `https://supplyradar.bearcatty.workers.dev/feeds/all.xml`
- Catalog JSON: `https://supplyradar.bearcatty.workers.dev/data/timemoat-catalog.json` (mirrored in [`catalog.json`](catalog.json))

## 44 Live Datasets

Generated from live vault snapshots in [`catalog.json`](catalog.json) (36 daily + 8 quarterly multimodal PDFs = 44 vaults, 26,876 tracked records):

### Track 1: Dev & AI Supply-Chain Watch (11 Daily)

| Vault | Description | Latest UTC | Records | Hub |
|---|---|---:|---:|---|
| `ai-model-rates` | OpenRouter LLM Pricing & Context Rates | 2026-12-24 | 489 | [SupplyRadar](https://supplyradar.bearcatty.workers.dev) |
| `atlassian-app-watch` | Atlassian Marketplace Top 500 Apps | 2026-12-24 | 500 | [SupplyRadar](https://supplyradar.bearcatty.workers.dev) |
| `brew-cask-watch` | Homebrew macOS Casks & Gatekeeper Status | 2026-12-24 | 7,967 | [SupplyRadar](https://supplyradar.bearcatty.workers.dev) |
| `ext-watch` | Firefox AMO Top 1,000 Extensions | 2026-12-24 | 1,000 | [SupplyRadar](https://supplyradar.bearcatty.workers.dev) |
| `grafana-plugin-watch` | Grafana Official Plugin Catalog | 2026-12-24 | 391 | [SupplyRadar](https://supplyradar.bearcatty.workers.dev) |
| `hf-model-watch` | HuggingFace Top 500 Models & 500 Datasets | 2026-12-24 | 1,000 | [SupplyRadar](https://supplyradar.bearcatty.workers.dev) |
| `mcp-registry-watch` | Official MCP Server Registry | 2026-12-24 | 2,500 | [SupplyRadar](https://supplyradar.bearcatty.workers.dev) |
| `nuget-supply-watch` | NuGet Top 500 Packages | 2026-12-24 | 500 | [SupplyRadar](https://supplyradar.bearcatty.workers.dev) |
| `open-vsx-watch` | Open VSX Top 500 Extensions | 2026-12-24 | 500 | [SupplyRadar](https://supplyradar.bearcatty.workers.dev) |
| `oss-license-radar` | GitHub Top 500 OSS Repo Licenses | 2026-12-24 | 465 | [SupplyRadar](https://supplyradar.bearcatty.workers.dev) |
| `wp-plugin-watch` | WordPress.org Top 500 Plugins & 500 Themes | 2026-12-24 | 1,000 | [SupplyRadar](https://supplyradar.bearcatty.workers.dev) |

### Track 2: Cloud Marketplace, AI SLA & Infrastructure Tariffs (2 Daily + 2 Live Hubs)

- **[CloudMarketDB](https://cloudmarketdb.com)**: AWS & Azure Marketplace MACC/EDP listings and pricing history
- **[SLALedger](https://slaledger-worker.bearcatty.workers.dev)**: 26 cloud and AI vendor Statuspage silent incident edits

| Vault | Description | Latest UTC | Records | Hub |
|---|---|---:|---:|---|
| `telco-rates` | AWS SNS & Telnyx Global SMS/Voice Rates | 2026-12-24 | 1,604 | [CloudMarketDB](https://cloudmarketdb.com) |
| `ev-charging-tariffs` | EU Public EV Fast-Charging Tariffs | 2026-12-24 | 61 | [Pastorion](https://pastorion.com) |

### Track 3: Global Equipment, Storage & Hardware Markets (19 Daily)

| Vault | Description | Latest UTC | Records | Hub |
|---|---|---:|---:|---|
| `jp-used-excavators` | Japan Used Excavators & Wheel Loaders (JPY) | 2026-12-24 | 414 | [KenkiDB](https://kenkidb.com) |
| `jp-used-forklifts` | Japan Used Forklifts (JPY) | 2026-12-24 | 176 | [ForkliftLookup](https://forkliftlookup.com) |
| `jp-used-generators` | Japan Used Industrial Generators (JPY) | 2026-12-24 | 65 | [KenkiDB](https://kenkidb.com) |
| `jp-used-tractors` | Japan Used Agricultural Tractors (JPY) | 2026-12-22 | 293 | [SchlepperDB](https://schlepperdb.com) |
| `jp-used-boats` | Japan Used Marine Boats (JPY) | 2026-12-24 | 131 | [Pastorion](https://pastorion.com) |
| `eu-used-excavators-loaders` | EU Used Excavators & Loaders (EUR) | 2026-12-24 | 122 | [KenkiDB](https://kenkidb.com) |
| `eu-used-forklifts` | EU Used Forklifts (EUR) | 2026-12-24 | 105 | [ForkliftLookup](https://forkliftlookup.com) |
| `eu-used-harvesters` | EU Used Combine Harvesters & Telehandlers (EUR) | 2026-12-24 | 149 | [SchlepperDB](https://schlepperdb.com) |
| `eu-used-tractors` | EU Used Agricultural Tractors (EUR) | 2026-12-24 | 117 | [SchlepperDB](https://schlepperdb.com) |
| `eu-used-woodworking` | EU Used Industrial Woodworking Machinery (EUR) | 2026-12-24 | 87 | [Pastorion](https://pastorion.com) |
| `us-used-skid-steers` | North America Used Skid Steers & Compact Track Loaders | 2026-12-24 | 191 | [SkidSteerCharts](https://skidsteercharts.com) |
| `eu-lifepo4-cell-prices` | EU LiFePO4 Prismatic Cells & Packs (EUR/kWh) | 2026-12-24 | 72 | [BMSMatch](https://bmsmatch.com) |
| `us-self-storage-rates` | US Self-Storage Unit Rates (20 Cities, 200 Facilities) | 2026-12-24 | 3,026 | [Pastorion](https://pastorion.com) |
| `eu-astro-clearance` | EU Astronomy Optics & Mounts Clearance (EUR) | 2026-12-24 | 131 | [Pastorion](https://pastorion.com) |
| `eu-prosumer-espresso-demos` | EU Prosumer Espresso Machine Demos (EUR) | 2026-12-24 | 75 | [Pastorion](https://pastorion.com) |
| `eu-thomann-bstock` | EU Pro Audio & Instruments B-Stock (EUR) | 2026-12-24 | 391 | [Pastorion](https://pastorion.com) |
| `official-audio-refurb` | Official OEM Refurbished Audio (Bose, Sonos, Beyerdynamic) | 2026-12-24 | 159 | [Pastorion](https://pastorion.com) |
| `us-logitech-official-refurb` | US Logitech & Logitech G Official Refurbished | 2026-12-24 | 65 | [Pastorion](https://pastorion.com) |
| `us-staub-factory-seconds` | US Staub Official Factory Seconds | 2026-12-24 | 24 | [Pastorion](https://pastorion.com) |

### Track 4: Travel Timing & Official OEM Warranty / Tariff PDFs (4 Daily + 8 Quarterly PDFs + TourPriceDB)

- **[TourPriceDB](https://tourpricedb.com)**: Longitudinal departure pricing across G Adventures, Explore Worldwide, Quark, Oceanwide, and Poseidon

| Vault | Cadence | Description | Latest UTC | Records | Hub |
|---|---|---|---:|---:|---|
| `camper-prices` | Daily | US Camper & RV Rental Rates (25 Hubs) | 2026-12-24 | 500 | [TourPriceDB](https://tourpricedb.com) |
| `liveaboard-prices` | Daily | Global Dive Liveaboard Charter Rates | 2026-12-24 | 853 | [TourPriceDB](https://tourpricedb.com) |
| `ski-chalet-prices` | Daily | European Alpine Ski Chalet Rates (AT/CH/FR/IT) | 2026-12-24 | 340 | [TourPriceDB](https://tourpricedb.com) |
| `trafalgar-tour-prices` | Daily | Trafalgar & Costsaver Guided Tour Rates | 2026-12-24 | 473 | [TourPriceDB](https://tourpricedb.com) |
| `home-battery-warranty-pdfs` | Quarterly PDF | Home Battery OEM Warranty PDFs (BYD, Fronius, Growatt, Sungrow, Victron) | 2026-12-21 | 67 | [BMSMatch](https://bmsmatch.com) |
| `solar-panel-warranties` | Quarterly PDF | Solar Panel OEM Warranty PDFs (AXITEC, Canadian Solar, REC, Trina) | 2026-12-21 | 17 | [BMSMatch](https://bmsmatch.com) |
| `minisplit-warranty-pdfs` | Quarterly PDF | Mini-Split HVAC OEM Warranty PDFs (Daikin, Fujitsu, LG, Mitsubishi) | 2026-12-21 | 16 | [Pastorion](https://pastorion.com) |
| `us-water-heater-warranties` | Quarterly PDF | US Water Heater OEM Warranty PDFs (A. O. Smith, Bradford White, Navien, Rheem, Rinnai) | 2026-12-21 | 12 | [Pastorion](https://pastorion.com) |
| `med-marina-tariffs` | Quarterly PDF | Mediterranean Marina Official Berth Tariff PDFs (ES/GR/HR) | 2026-12-21 | 429 | [Pastorion](https://pastorion.com) |
| `swiss-mountain-rail-pdfs` | Quarterly PDF | Alpine Mountain Rail Official Fare PDFs (Jungfrau, Pilatus, Glacier Express) | 2026-12-21 | 33 | [Pastorion](https://pastorion.com) |
| `us-timber-stumpage-pdfs` | Quarterly PDF | US Public Timber Stumpage Report PDFs | 2026-12-21 | 347 | [Pastorion](https://pastorion.com) |
| `eu-boarding-school-fee-pdfs` | Quarterly PDF | Swiss & German Boarding School Official Fee PDFs | 2026-12-21 | 19 | [Pastorion](https://pastorion.com) |

## Live Hubs

- [SupplyRadar](https://supplyradar.bearcatty.workers.dev)
- [CloudMarketDB](https://cloudmarketdb.com)
- [SLALedger](https://slaledger-worker.bearcatty.workers.dev)
- [TourPriceDB](https://tourpricedb.com)
- [Pastorion](https://pastorion.com)

## License

MIT. Built by Pastorion Technologies.
