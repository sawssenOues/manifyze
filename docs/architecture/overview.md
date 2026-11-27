# Architecture Overview

## System Design Principles

1. **Loose coupling** — parsers know nothing about pricing, pricing knows nothing about Excel, providers know nothing about manifests.

2. **Provider abstraction** — all external API calls go through provider instances created in `run.py` and passed down. Three independent providers: API (OpenAI), Vision (Groq), eBay (Apify).

3. **Zero I/O in business logic** — `core/pricing.py` contains only pure functions. No API calls, no file reads, no database access.

4. **Clean layer boundaries** — `pricing/` never imports from `parsers/`. Platform-specific data flows downward as parameters, never pulled across layer boundaries.

5. **Platform knowledge in one place** — `platform_profiles.py` owns all platform-specific knowledge. `classifier.py` receives `platform_context` as a plain string — knows nothing about platforms.

6. **Exporters stay pure** — no SQLite access in exporters. All data flows through `ManifestReport` object. `ebay_comps` field carries listing detail from pipeline to exporter.

---

## Data Flow

```
run.py
  │
  ├── get_provider()               OpenAI GPT-4o-mini instance
  ├── get_vision_provider()        Groq Llama 4 Scout instance
  │
  ├── load(filepath, provider, vision_provider)
  │     └── readers/[format]_reader.py
  │           └── normalization/pipeline.py
  │                 ├── detect_platform()           fingerprint match
  │                 ├── drop 100% empty columns
  │                 ├── apply blocklist + hardcoded mapping
  │                 ├── ai_normalizer.ai_normalize_columns()
  │                 │     ├── check ai_mapping_cache.db
  │                 │     └── provider.map_columns(hint=)
  │                 └── rescue_by_value()
  │                       ├── Pass A: correct wrongly-mapped identifiers
  │                       └── Pass B: promote by value pattern
  │
  ├── build_report(rows, col_map, passthrough, platform, provider, pricing_mode)
  │     └── core/pricing.py  (bridge — zero I/O)
  │           ├── get_pricer_exclude(platform)
  │           ├── get_classifier_context(platform)
  │           ├── pricing.get_prices(rows, provider, ..., pricing_mode, ebay_top_n)
  │           │     │
  │           │     ├── _build_items()           all fields, strip contaminating
  │           │     ├── select_ebay_items()       [ai+ebay mode] top N by retail
  │           │     │
  │           │     ├── ai_pipeline.run()
  │           │     │     ├── pricing_cache.db check
  │           │     │     ├── condition grouping  separate batch per condition value
  │           │     │     ├── classifier.classify_items()
  │           │     │     │     └── provider.classify_items()   GPT-4o-mini
  │           │     │     ├── condition_resolver()  UNKNOWN → simple average
  │           │     │     ├── matrix.py             floor/ceiling per item
  │           │     │     ├── GENERIC → calc        Python formula, no API
  │           │     │     ├── MAJOR/KNOWN → ai      provider.price_items()
  │           │     │     └── pricing_cache.db write
  │           │     │
  │           │     ├── ebay_pipeline.run()       [ai+ebay mode]
  │           │     │     ├── ebay_cache.db check → load comps from ebay_listing_cache
  │           │     │     ├── ebay_raw_staging check (crash recovery)
  │           │     │     ├── Apify fetch per item → insert to staging
  │           │     │     ├── AI title filter (GPT-4o-mini, batch=20)
  │           │     │     ├── IQR median calculation
  │           │     │     ├── ebay_cache + ebay_listing_cache write (permanent)
  │           │     │     └── staging cleanup
  │           │     │
  │           │     └── attach eBay results to price_map
  │           │           (median, result_count, comps per item)
  │           │
  │           ├── build ebay_comps_map from price_map["comps"]
  │           └── ManifestReport(ebay_comps=ebay_comps_map, ...)
  │
  └── export(report, path, mode)
        ├── write_ebay_comps()    [when has_ebay_data] → comps_row_map
        ├── write_inventory(comps_row_map)
        ├── write_dashboard()
        ├── write_bid_analysis()  [full mode]
        └── write_glossary()
```

---

## Layer Responsibilities

| Layer | Files | Knows About | Does NOT Know |
|-------|-------|-------------|---------------|
| Entry | `run.py` | providers, loader, pricing, exporter | internal logic |
| Parsing | `parsers/` | file formats, normalization | pricing, Excel |
| Normalization | `parsers/normalization/` | column names, platform profiles, provider | pricing, Excel |
| Core bridge | `core/pricing.py` | platform profiles, pricing interface | Excel, file formats |
| Pricing orchestration | `pricing/__init__.py` | ai_pipeline, ebay_pipeline | parsers, Excel |
| AI pipeline | `pricing/ai_pipeline.py` | classify, matrix, cache | eBay, Excel |
| eBay pipeline | `pricing/ebay_pipeline.py` | Apify, staging, filter, cache | AI pricing, Excel |
| Data layer | `pricing/data/` | SQLite only | business logic |
| Logic layer | `pricing/logic/` | pure Python calculations | I/O of any kind |
| Provider | `providers/` | API calls, rate limits | pricing logic, manifests |
| Export | `exporters/excel/` | Excel, report data | parsing, pricing, SQLite |
| Core models | `core/models.py` | data shapes | everything else |

---

## Provider Instance Lifecycle

Three provider instances, created at startup and passed to components:

```python
# run.py
provider        = get_provider()         # OpenAI GPT-4o-mini
vision_provider = get_vision_provider()  # Groq Llama 4 Scout
# EbayProvider instantiated inside ebay_pipeline.py (reads APIFY_API_KEY)

rows   = load(filepath, provider=provider, vision_provider=vision_provider)
report = build_report(rows, ..., provider=provider, pricing_mode=pricing_mode)
```

- Vision provider → only image readers
- API provider → column mapping + classification + pricing + eBay title filter
- eBay provider → instantiated inside ebay_pipeline, reads APIFY_API_KEY from env
- No component instantiates its own API client (except EbayProvider by design)