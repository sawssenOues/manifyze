# Complete File Structure

```
liquidation_manifest_analyzer/
│
├── run.py                          Entry point. PRICING_MODE="ai"|"ai+ebay", EBAY_TOP_N=3
├── .env                            API keys and configuration. Never commit to git.
├── pallet_description.txt          Optional client lot description for classification context.
├── requirements.txt
├── ai_mapping_cache.db             SQLite: column name → internal field mapping (permanent).
├── pricing_cache.db                SQLite: classifications (permanent) + prices (3-day TTL)
│                                           + ebay_raw_staging (ephemeral crash recovery).
│                                   Cache key includes condition — prevents collision between
│                                   identical items with different conditions.
├── ebay_cache.db                   SQLite: eBay medians + full listing history (permanent,
│                                           append-only, never deleted).
├── columns_cache.db                SQLite: column relevance cache (permanent).
│
└── liquidation_analyzer/
    │
    ├── core/
    │   ├── models.py               ManifestRow, EnrichedRow, LotSummary, ManifestReport.
    │   │                           ManifestRow.item_id: UUID4 assigned once after merge —
    │   │                           globally unique surrogate key for Stage 2 DB traceability.
    │   │                           EnrichedRow.item_id: proxy to source.item_id.
    │   │                           ManifestReport.ebay_comps carries comp data to exporters.
    │   │                           Rating thresholds: HIGH≥40%, MEDIUM≥25%, LOW<25%.
    │   └── pricing.py              Bridge layer: build_report().
    │                               Extracts pricer_exclude, value_blocklist, platform_context.
    │                               Builds ebay_comps_map from price_map, passes to ManifestReport.
    │                               PURE FUNCTIONS — zero I/O constraint must be preserved.
    │
    ├── providers/
    │   ├── __init__.py             get_provider() + get_vision_provider() + get_ebay_provider()
    │   ├── base.py                 Abstract base classes:
    │   │                           VisionProvider — read_image()
    │   │                           MappingProvider — map_columns(hint=), analyze_columns(),
    │   │                                             reformulate_description()
    │   │                           PricingProvider — classify_items(), price_items(),
    │   │                                             filter_ebay_titles() (non-abstract default)
    │   │                           MarketDataProvider — get_sold_prices()
    │   ├── groq_provider.py        Groq: vision (Llama 4 Scout) + mapping only.
    │   │                           Owns rate limiter for Groq calls.
    │   ├── openai_provider.py      OpenAI GPT-4o-mini: classification + pricing + mapping
    │   │                           + eBay title filter.
    │   │                           json_object mode. char_budget=8000 (sole batch size control,
    │   │                           no max_batch cap). Dynamic max_tokens per call:
    │   │                           classify: min(batch*60+300, 4096)
    │   │                           pricing:  min(batch*25+200, 4096)
    │   │                           Slim items before pricing batch — strips _cls, _ebay_selected
    │   │                           (pipeline fields), passes everything else to build_pricing_prompt.
    │   │                           500 RPM, no cooldown.
    │   └── ebay_provider.py        Apify caffein.dev actor: eBay sold data.
    │                               EbayRateLimitError (retryable) + EbayFetchError (non-retryable).
    │                               _call_apify() blocking HTTP, no polling.
    │
    ├── pricing/
    │   ├── __init__.py             Thin orchestrator — calls ai_pipeline + ebay_pipeline.
    │   │                           Attaches eBay results (median, result_count, comps) to
    │   │                           price_map before returning.
    │   ├── ai_pipeline.py          classify → matrix → AI price → cache.
    │   │                           Full AI pricing flow end-to-end.
    │   │                           Cache calls pass condition for collision-safe lookup.
    │   ├── ebay_pipeline.py        fetch → stage → filter → median → cache.
    │   │                           Absorbs ebay_title_filter.py.
    │   │                           Cache hit path loads comps from ebay_listing_cache.
    │   │                           Returns {item_id: {median, result_count,
    │   │                                              no_data_reason, comps}}.
    │   │
    │   ├── data/
    │   │   ├── __init__.py
    │   │   ├── pricing_cache.py    Unified SQLite: classifications (permanent) +
    │   │   │                       prices (3-day TTL).
    │   │   │                       _content_key(description, brand, condition) — all three
    │   │   │                       in key to prevent collision on identical items with
    │   │   │                       different conditions.
    │   │   │                       _price_key(description, brand, category, condition).
    │   │   │                       generate_item_id() → UUID4 for Stage 2 DB traceability.
    │   │   │                       classifications table includes ebay_query field.
    │   │   ├── ebay_cache.py       ebay_cache + ebay_listing_cache — both permanent.
    │   │   │                       CACHE_PATH: 4 levels up from pricing/data/ = project root.
    │   │   │                       save_listings() stores url + kept_by_ai per listing.
    │   │   │                       get_listing_history() used by cache hit path for comps.
    │   │   │                       Auto-migration on startup (schema version detection).
    │   │   ├── ebay_staging.py     Crash recovery: ebay_raw_staging in pricing_cache.db.
    │   │   │                       run_id = hash(manifest+config+date).
    │   │   │                       Rows survive crashes, deleted after AI filter completes.
    │   │   └── columns_cache.py    Column relevance cache.
    │   │                           CACHE_PATH: 4 levels up from pricing/data/ = project root.
    │   │
    │   ├── logic/
    │   │   ├── __init__.py
    │   │   ├── matrix.py           120-cell matrix, category multiplier architecture.
    │   │   │                       _BASE × _CAT_ADJ × _BRAND_ADJ = all 120 cells.
    │   │   ├── condition_resolver.py UNKNOWN = (NEW+OPEN_BOX+RETURNS+DAMAGED)/4.
    │   │   └── market_decision.py  select_ebay_items() — Strategy A (top_n) / B (min_retail).
    │   │                           has_significant_divergence() — >30% threshold.
    │   │
    │   ├── pipeline/
    │   │   ├── __init__.py
    │   │   └── classifier.py       Condition grouping, classify, Level 2 retry.
    │   │                           detect_manifest_source(), build_context_summary().
    │   │                           Returns 4 fields: condition, category, brand, ebay_query.
    │   │
    │   └── support/
    │       ├── __init__.py
    │       ├── prompts.py          ALL prompts — provider-agnostic.
    │       │                       CLASSIFY_SYSTEM, PRICING_SYSTEM, MAPPING_SYSTEM,
    │       │                       VISION_PROMPT, ANALYZE_SYSTEM, REFORMULATE_SYSTEM.
    │       │                       _CLASSIFY_EXCLUDE, _PRICING_EXCLUDE — separate exclude sets.
    │       │                       _build_item_entry(item, header, exclude) — shared builder.
    │       │                       build_classify_prompt() — sends everything except
    │       │                         _CLASSIFY_EXCLUDE. unit_retail kept (price tier signal).
    │       │                       build_pricing_prompt() — sends everything except
    │       │                         _PRICING_EXCLUDE. unit_retail excluded (already in header).
    │       │                       Both prompts: dynamic, no hardcoded field lists.
    │       │                       New ManifestRow fields flow automatically.
    │       └── ebay_pipeline_logger.py  Toggle logger (EBAY_PIPELINE_LOG=true in .env).
    │                               Writes ebay_pipeline_log.txt with per-item detail.
    │
    ├── parsers/
    │   ├── loader.py               Routes by extension. Returns 5-tuple:
    │   │                           (rows, col_map, passthrough, col_order, platform).
    │   ├── readers/
    │   │   ├── csv_reader.py       CSV/TSV/TXT. Auto-detects delimiter.
    │   │   ├── excel_reader.py     XLSX/XLS/XLSM. Picks best sheet/header row.
    │   │   ├── pdf_reader.py       Bordered tables → word-position clustering fallback.
    │   │   └── image_reader.py     Uses vision_provider.read_image() (Groq, free).
    │   └── normalization/
    │       ├── pipeline.py         Shared pipeline for all readers.
    │       │                       Order: platform detect → drop empties → blocklist →
    │       │                       hardcoded map → AI mapper → rescue_by_value.
    │       ├── ai_normalizer.py    Provider-agnostic column mapping.
    │       │                       Permanent SQLite cache (ai_mapping_cache.db).
    │       ├── platform_profiles.py B-Stock, Via Trading profiles.
    │       │                       get_pricer_exclude(), get_classifier_context().
    │       └── rule_normalizer.py  COLUMN_ALIASES + rescue_by_value():
    │                                 Pass A — correct wrongly-mapped identifiers
    │                                 Pass B — promote passthrough by value pattern
    │
    └── exporters/
        └── excel/
            ├── __init__.py         export() entry point.
            │                       Creates eBay Comps sheet when report.has_ebay_data.
            │                       Passes comps_row_map to write_inventory().
            ├── styles.py           Shared colors, fills, borders, fonts.
            ├── column_registry.py  Column definitions: key, header, width, format.
            │                       my_price added after est_price (style=locked, width=28).
            │                       my_price in TOOL_OUTPUT_KEYS and COMPUTED_KEYS.
            ├── dashboard_sheet.py  KPIs, settings, ceiling bid calculator.
            │                       Terminology: Est. Resale Value (was Est. Market Value),
            │                       Resale Value (was Market Value), Ceiling Bid (was MAX BID).
            ├── bid_analysis_sheet.py Financial analysis (full mode).
            ├── inventory_sheet.py  All items. "N comps →" hyperlink to Comps sheet.
            │                       My Price column: white bg, purple header, editable.
            │                       Est. Resale Value: 3-priority formula
            │                         (my_price → global% → ai_price).
            │                       Source formula updated for My Price priority.
            │                       comps_row_map parameter for internal hyperlinks.
            │                       Min row height 30px.
            ├── ebay_comps_sheet.py Teal group headers, one row per kept listing,
            │                       clickable View → links to actual eBay sold listings.
            │                       Returns comps_row_map {item_id: row_number}.
            ├── lot_table.py        Lot breakdown table in dashboard.
            └── glossary_sheet.py   Restructured into sections:
                                    YOUR MANIFEST DATA, TOOL ESTIMATES, eBay SOLD DATA,
                                    LOT SUMMARY, DASHBOARD SETTINGS, CEILING BID CALCULATOR,
                                    FINANCIAL ANALYSIS sheets.
                                    Disclaimer added at top (grey italic, F9F9F9 bg).
                                    Platform Guide sheet also protected (read-only).
```

---

## Cache Files

| File | Tables | TTL | Location |
|------|--------|-----|----------|
| `ai_mapping_cache.db` | mappings | Permanent | Project root |
| `pricing_cache.db` | classifications (permanent) + prices (3-day) + ebay_raw_staging (ephemeral) | Mixed | Project root |
| `ebay_cache.db` | ebay_cache (permanent) + ebay_listing_cache (permanent) | Never deleted | Project root |
| `columns_cache.db` | pricing_columns | Permanent | Project root |

**ebay_cache.db path:** 4 levels up from `pricing/data/ebay_cache.py` to reach project root.

---

## Removed/Obsolete Files

| File | Status |
|------|--------|
| `pricing/simulation.py` | Removed — simulation mode eliminated |
| `pricing/prompts.py` | Moved → `pricing/support/prompts.py` |
| `pricing/classifier.py` | Moved → `pricing/pipeline/classifier.py` |
| `pricing/matrix.py` | Moved → `pricing/logic/matrix.py` |
| `pricing/condition_resolver.py` | Moved → `pricing/logic/condition_resolver.py` |
| `pricing/market_decision.py` | Moved → `pricing/logic/market_decision.py` |
| `pricing/pricing_cache.py` | Moved → `pricing/data/pricing_cache.py` |
| `pricing/ebay_cache.py` | Moved → `pricing/data/ebay_cache.py` |
| `pricing/ebay_staging.py` | Moved → `pricing/data/ebay_staging.py` |
| `pricing/columns_cache.py` | Moved → `pricing/data/columns_cache.py` |
| `pricing/ebay_pipeline_logger.py` | Moved → `pricing/support/ebay_pipeline_logger.py` |
| `pricing/ebay_title_filter.py` | Absorbed into `pricing/ebay_pipeline.py` |