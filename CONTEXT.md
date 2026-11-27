# Liquidation Manifest Analyzer — Project Context

## Business Overview

Tool for Amazon/B-Stock/liquidation resellers. Parses manifest → AI classifies
items → estimates secondhand eBay prices using real sold data → outputs Excel
auction decision report with clickable eBay comp references.

- **Stage 1:** Fiverr manual service (current — $15-75/order)
- **Stage 2:** Flask web app with free tier
- **Stage 3:** Credits-based SaaS

**Base:** Tunisia | **Market:** US/EU resellers
**Core value:** "Know your ceiling bid before the auction closes."

---

## Project Structure

```
liquidation_manifest_analyzer/
├── run.py                          Entry point. PRICING_MODE="ai"|"ai+ebay", EBAY_TOP_N=3
├── .env                            API keys + config
├── pallet_description.txt          Client lot description (optional)
├── ai_mapping_cache.db             Column name → internal field (permanent)
├── pricing_cache.db                Classifications (permanent) + prices (3-day TTL)
│                                   + ebay_raw_staging (ephemeral crash recovery)
│                                   Cache key includes condition (collision-safe)
├── ebay_cache.db                   eBay medians + full listing history (permanent)
├── columns_cache.db                Column relevance cache (permanent)
│
└── liquidation_analyzer/
    ├── core/
    │   ├── models.py               ManifestRow (+ item_id UUID4), EnrichedRow, ManifestReport
    │   │                           ManifestReport.ebay_comps carries comp data to exporters
    │   └── pricing.py              build_report() — bridge layer
    │                               Builds ebay_comps_map, passes to ManifestReport
    │                               PURE FUNCTIONS — zero I/O constraint must be preserved
    │
    ├── providers/
    │   ├── __init__.py             get_provider() + get_vision_provider() + get_ebay_provider()
    │   ├── base.py                 VisionProvider, MappingProvider, PricingProvider,
    │   │                           MarketDataProvider ABCs
    │   ├── groq_provider.py        Vision (Llama 4 Scout) + mapping only
    │   ├── openai_provider.py      Classification + pricing + eBay filter (GPT-4o-mini)
    │   │                           char_budget=8000 (sole batch control, no max_batch)
    │   │                           Dynamic max_tokens per call type
    │   │                           Slim items before pricing (strip pipeline fields only)
    │   └── ebay_provider.py        Apify caffein.dev — eBay sold data
    │                               EbayRateLimitError + EbayFetchError exceptions
    │
    ├── pricing/
    │   ├── __init__.py             Thin orchestrator — calls ai_pipeline + ebay_pipeline
    │   │                           Attaches eBay results to price_map (median, comps)
    │   ├── ai_pipeline.py          classify → matrix → AI price → cache
    │   │                           Condition passed to all cache calls
    │   ├── ebay_pipeline.py        fetch → stage → filter → median → cache
    │   │                           Absorbs ebay_title_filter.py
    │   │                           Cache hit path loads comps from ebay_listing_cache
    │   │
    │   ├── data/
    │   │   ├── pricing_cache.py    Classifications (permanent) + prices (3-day TTL)
    │   │   │                       _content_key includes condition (collision fix)
    │   │   │                       _price_key includes condition
    │   │   │                       generate_item_id() → UUID4 for Stage 2
    │   │   ├── ebay_cache.py       ebay_cache + ebay_listing_cache (permanent append-only)
    │   │   │                       CACHE_PATH: 4 levels up = project root
    │   │   ├── ebay_staging.py     Crash recovery staging (ephemeral, per-run)
    │   │   └── columns_cache.py    Column relevance cache
    │   │
    │   ├── logic/
    │   │   ├── matrix.py           120-cell matrix, category multiplier architecture
    │   │   ├── condition_resolver.py UNKNOWN = (NEW+OPEN_BOX+RETURNS+DAMAGED)/4
    │   │   └── market_decision.py  select_ebay_items(), has_significant_divergence()
    │   │
    │   ├── pipeline/
    │   │   └── classifier.py       Condition grouping, classify, Level 2 retry
    │   │                           detect_manifest_source(), build_context_summary()
    │   │
    │   └── support/
    │       ├── prompts.py          ALL prompts — provider-agnostic
    │       │                       Separate _CLASSIFY_EXCLUDE and _PRICING_EXCLUDE sets
    │       │                       _build_item_entry() shared by both prompt builders
    │       │                       Dynamic field sending — no hardcoded field lists
    │       │                       New ManifestRow fields flow automatically
    │       └── ebay_pipeline_logger.py  Toggle logger (EBAY_PIPELINE_LOG=true)
    │
    ├── parsers/
    │   ├── loader.py               Routes by extension, accepts vision_provider
    │   ├── readers/
    │   │   ├── csv_reader.py
    │   │   ├── excel_reader.py
    │   │   ├── pdf_reader.py
    │   │   └── image_reader.py     Uses vision_provider (Groq)
    │   └── normalization/
    │       ├── pipeline.py         Two-stage: rule-based first, AI on unmapped only
    │       ├── ai_normalizer.py    AI mapping, permanent cache
    │       ├── rule_normalizer.py  COLUMN_ALIASES + rescue_by_value()
    │       │                       Pass A: correct wrongly-mapped identifiers
    │       │                       Pass B: promote by value pattern
    │       └── platform_profiles.py B-Stock, Via Trading profiles
    │
    └── exporters/excel/
        ├── __init__.py             Creates eBay Comps sheet when has_ebay_data
        │                           Passes comps_row_map to write_inventory()
        ├── styles.py
        ├── column_registry.py      my_price added, TOOL_OUTPUT_KEYS updated
        ├── dashboard_sheet.py      Terminology updated (Ceiling Bid, Est. Resale Value)
        ├── bid_analysis_sheet.py
        ├── inventory_sheet.py      My Price column added, 3-priority est_price formula
        ├── ebay_comps_sheet.py     Teal headers, View → links to eBay listings
        ├── lot_table.py
        └── glossary_sheet.py       Restructured sections, disclaimer added
```

---

## Data Flow

```
run.py
  → provider      = get_provider()          OpenAI GPT-4o-mini
  → vision_prov   = get_vision_provider()   Groq Llama 4 Scout
  → load(filepath, provider, vision_prov)
  → build_report(rows, provider, pricing_mode, ebay_top_n, ...)
      → get_prices(rows, provider,           pricing/__init__.py
                   pricer_exclude,
                   value_blocklist,
                   platform_context,
                   pricing_mode,
                   ebay_top_n)
          → ai_pipeline.run()                classify + price all items
          → ebay_pipeline.run()              [ai+ebay] fetch + filter + median
      → build ebay_comps_map
      → ManifestReport(ebay_comps=ebay_comps_map)
  → export(report, path, mode)
      → write_ebay_comps() → comps_row_map
      → write_inventory(comps_row_map)
      → write_dashboard(), write_bid_analysis(), write_glossary()
```

---

## Provider Architecture

Three providers per run:

```
API_PROVIDER=openai    → OpenAI GPT-4o-mini
                          classification + pricing + eBay title filter + mapping
VISION_PROVIDER=groq   → Groq Llama 4 Scout (free)
                          image reading only
APIFY (auto)           → EbayProvider — Apify caffein.dev actor
                          instantiated inside ebay_pipeline when PRICING_MODE=ai+ebay
```

**Switching provider:** create new file in `providers/`, change `.env`. Zero other changes.

---

## AI Pricing Pipeline

```
1. Build items — all fields, strip pricer_exclude + value_blocklist
2. Cache check — _content_key(description, brand, condition) — collision-safe
3. Condition grouping — separate AI call per condition value
4. AI Classification (GPT-4o-mini, temperature=0) — condition, category, brand, ebay_query
   Two-level retry, hard stop on failure
5. Condition resolution — UNKNOWN → simple average of 4 conditions
6. Python matrix — floor/ceiling per (condition, category, brand)
7. Price routing:
   UNKNOWN  → condition_resolver → calc
   GENERIC  → apply_price lower third → calc
   MAJOR/KNOWN → GPT-4o-mini within matrix bounds → ai
8. Slim items before pricing — strip _cls, _ebay_selected (pipeline noise only)
   Everything else (all manifest fields) passed to build_pricing_prompt
9. Cache write — ai prices only (3-day TTL), calc never cached
```

---

## Prompt Architecture

Both `build_classify_prompt` and `build_pricing_prompt` use `_build_item_entry(item, header, exclude)`.

**Concept:** send everything shown in Inventory to the model, exclude only pipeline noise.

**`_CLASSIFY_EXCLUDE`:** `id`, `ext_retail`, `lot_id`, `_cls`, `_ebay_selected`, `floor`, `ceiling`
→ `unit_retail` kept — price tier helps brand/category judgment

**`_PRICING_EXCLUDE`:** `id`, `unit_retail`, `ext_retail`, `lot_id`, `_cls`, `_ebay_selected`, `floor`, `ceiling`
→ `unit_retail` excluded — already in header as `retail`

New fields added to `ManifestRow` automatically flow to both prompts — no code changes needed.

---

## Classification System

**CONDITION:** NEW | OPEN_BOX | RETURNS | DAMAGED | UNKNOWN

Signal hierarchy: condition field → client description → platform context → any field keywords → UNKNOWN.
No hints. Manifest data accepted as-is.

**CATEGORY:** ELECTRONICS | APPAREL | HOME | TOYS | HEALTH | SPORTS | MEDIA | MIXED

**BRAND:** MAJOR | KNOWN (default when uncertain) | GENERIC (only when truly commodity)

ebay_query generated during classification at zero extra cost — stored permanently.

---

## Pricing Matrix

120 cells from 3 tables: `_BASE × _CAT_ADJ × _BRAND_ADJ`

Base: NEW 55-70%, OPEN_BOX 40-55%, RETURNS 25-38%, DAMAGED 7-16%
Category multipliers: ELECTRONICS ×1.10, HEALTH opened ×0.28-0.35 (safety drop)
Brand: MAJOR×1.06, KNOWN×1.00, GENERIC×0.94 (max 7% gap)

Rating: HIGH ≥40% | MEDIUM ≥25% | LOW <25%

---

## Excel Report

**Sheet order:** Dashboard → Inventory → eBay Comps → Bid Analysis → Glossary → Platform Guide

**Terminology (updated):**
- Est. Resale Value (was Est. Market Value / Est. Market Price)
- Resale Value (was Market Value)
- Ceiling Bid (was MAX BID)

**My Price column:** added after Est. Resale Value. White bg, purple header, editable.
Priority: My Price → Global % Override → AI estimate.

**Glossary restructured:** YOUR MANIFEST DATA, TOOL ESTIMATES, eBay SOLD DATA, LOT SUMMARY,
DASHBOARD SETTINGS, CEILING BID CALCULATOR, FINANCIAL ANALYSIS sections.
Disclaimer added at top.

**Sheet protection:** Removed — openpyxl protection not compatible with Excel on Windows.
Accepted for Stage 1. Stage 2 will use XML manipulation.

**Color system:**
- Navy `4A7AB5` — manifest data (including passthrough columns — was grey)
- Purple `6B21A8` — tool-computed
- Teal `0F6E56` — eBay market data
- Amber `92400E` — bid planning
- Yellow — editable settings
- White — editable input cells (My Price, Qty, Unit Retail)
- unit_retail bg: deeper blue `BFDBFE`
- ebay_median bg: deeper teal `C6EAE0`

---

## Cache Key Architecture (Updated)

**Old:** `_cls_key(description, brand)` — no condition → collision bug on identical items
with different conditions.

**New:** `_content_key(description, brand, condition)` — condition included, collision-free.
`_price_key(description, brand, category, condition)` — same.

**item_id UUID4:** Added to `ManifestRow` via `field(default_factory=_new_item_id)`.
Generated once after merge. Used for exact per-line traceability in Stage 2.
Separate from `_content_key` — content key for cache reuse, UUID for DB identity.

---

## .env Configuration (Current)

```ini
API_PROVIDER=openai
VISION_PROVIDER=groq
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-4o-mini
GROQ_API_KEY=gsk-...
GROQ_VISION_MODEL=meta-llama/llama-4-scout-17b-16e-instruct
APIFY_API_KEY=apify_api_...
PRICING_CACHE_TTL_DAYS=3
EBAY_REFETCH_DAYS=90
EBAY_PIPELINE_LOG=false
```

Dead variables (remove from .env):
`GROQ_SLEEP_BETWEEN_CALLS`, `GROQ_COOLDOWN_EVERY_N_CALLS`, `GROQ_COOLDOWN_SECONDS`

run.py settings (not .env):
```python
PRICING_MODE = "ai+ebay"   # "ai" | "ai+ebay"
EBAY_TOP_N   = 3           # top N items by retail for eBay lookup
MODE         = "full"      # "simple" | "full"
```

---

## Key Rules & Constraints

- `core/pricing.py` — zero I/O, always stays pure (bridge only)
- `pricing/` — never imports from `parsers/`
- Exporters — never access SQLite; data flows through ManifestReport object
- `classifier.py` — no platform knowledge, receives platform_context as string
- Platform knowledge lives in `platform_profiles.py` only
- All prompts in `pricing/support/prompts.py` — provider files contain only API mechanics
- Manifest data accepted as-is — tool does not correct client category errors
- Condition grouping before classification — always
- No hints — condition from data only
- Classification failure = hard stop, never silent fallback
- eBay data = reference only, never overrides AI price
- Both eBay caches = permanent append-only, never deleted
- ebay_comps carried through ManifestReport, never fetched by exporters
- Cache keys include condition — collision-safe for identical items with different conditions
- item_id UUID4 on ManifestRow — stable surrogate key for Stage 2

---

## Known Limitations (Accepted)

- **Via Trading GENERIC:40-60%** — TL items + abbreviated descriptions
- **GPT-4o-mini non-determinism** — ambiguous items may vary; explicit brands always stable
- **No condition data = UNKNOWN:100** — correct; client provides via pallet_description.txt
- **Empty results not cached** — zero-result items re-fetch every run (deferred)
- **Sheet protection removed** — openpyxl incompatible with Excel; Stage 2 will use XML
- **Hints dead code removed** — `_build_hints` removed from classifier

---

## Technical Debt (Deferred to Stage 2)

- Providers importing prompts directly from pricing/support/prompts.py
- filter_ebay_titles() on wrong ABC (PricingProvider, should be separate interface)
- Empty result caching with 7-day TTL
- Async eBay pipeline (Celery + PostgreSQL for concurrent users)
- Sheet protection via XML manipulation
- UUID4 item_id full DB implementation (generate_item_id() ready, schema not built yet)
- UPC in content_key (deferred until UPC reliably present across manifests)