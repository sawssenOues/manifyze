# Liquidation Manifest Analyzer
## Technical Project Report

**Version:** 5.0
**Date:** July 2026
**Stage:** Stage 1 — Fiverr Manual Service

---

## 1. Project Overview

The Liquidation Manifest Analyzer parses liquidation manifest files in any format,
classifies each item using AI, estimates secondhand eBay resale prices using real
sold data where available, and outputs a professional Excel report with ceiling bid
calculations and clickable eBay comp references.

**Input:** Manifest file (Excel, CSV, PDF, or image)
**Output:** Excel report with AI price estimates, real eBay sold comps, ceiling bid, per-item profitability

**Core value:** *Know your maximum safe bid before the auction closes.*

---

## 2. Business Context

| Stage | Description | Status |
|-------|------------|--------|
| Stage 1 | Fiverr manual service ($15-75/order) | Active |
| Stage 2 | Flask web app | Planned |
| Stage 3 | Credits-based SaaS | Planned |

---

## 3. System Architecture

Five principles:
1. **Loose coupling** — parsers know nothing about pricing, pricing knows nothing about Excel
2. **Provider abstraction** — all API calls go through injected providers, one line in `.env` to switch
3. **Zero I/O in business logic** — `core/pricing.py` contains only pure functions
4. **Clean layer boundaries** — `pricing/` never imports from `parsers/`
5. **Exporters stay pure** — no SQLite access in exporters; data flows through ManifestReport object

---

## 4. File Structure

```
liquidation_manifest_analyzer/
├── run.py
├── .env
├── pallet_description.txt
├── ai_mapping_cache.db
├── pricing_cache.db                condition included in cache keys (collision-safe)
├── ebay_cache.db
├── columns_cache.db
│
└── liquidation_analyzer/
    ├── core/
    │   ├── models.py               ManifestRow (+ item_id UUID4), EnrichedRow, ManifestReport
    │   │                           EnrichedRow.item_id proxies source.item_id
    │   └── pricing.py              Bridge layer — pure functions, zero I/O
    │
    ├── providers/
    │   ├── openai_provider.py      GPT-4o-mini — classification + pricing + eBay filter
    │   │                           char_budget=8000 (sole batch control, no max_batch cap)
    │   │                           Dynamic max_tokens: classify min(n*60+300,4096)
    │   │                                               pricing  min(n*25+200,4096)
    │   │                           Slim items: strip _cls/_ebay_selected only
    │   ├── groq_provider.py        Vision (Llama 4 Scout) + mapping
    │   └── ebay_provider.py        Apify caffein.dev — eBay sold data
    │
    ├── pricing/
    │   ├── ai_pipeline.py          classify → matrix → AI price → cache
    │   │                           condition passed to all cache calls
    │   ├── ebay_pipeline.py        fetch → stage → filter → median → cache
    │   │
    │   ├── data/
    │   │   ├── pricing_cache.py    _content_key(description, brand, condition)
    │   │   │                       _price_key(description, brand, category, condition)
    │   │   │                       generate_item_id() → UUID4 for Stage 2
    │   │   ├── ebay_cache.py       permanent append-only
    │   │   ├── ebay_staging.py     crash recovery staging
    │   │   └── columns_cache.py
    │   │
    │   ├── logic/
    │   │   ├── matrix.py           120-cell pricing matrix
    │   │   ├── condition_resolver.py
    │   │   └── market_decision.py
    │   │
    │   ├── pipeline/
    │   │   └── classifier.py
    │   │
    │   └── support/
    │       ├── prompts.py          ALL prompts — provider-agnostic
    │       │                       _CLASSIFY_EXCLUDE, _PRICING_EXCLUDE — separate sets
    │       │                       _build_item_entry(item, header, exclude) — shared
    │       │                       Dynamic field sending — no hardcoded field lists
    │       └── ebay_pipeline_logger.py
    │
    ├── parsers/
    │   ├── loader.py
    │   ├── readers/                csv, excel, pdf, image
    │   └── normalization/
    │       ├── pipeline.py
    │       ├── ai_normalizer.py
    │       ├── platform_profiles.py
    │       └── rule_normalizer.py
    │
    └── exporters/excel/
        ├── dashboard_sheet.py      Ceiling Bid, Est. Resale Value terminology
        ├── inventory_sheet.py      My Price column, 3-priority est_price formula
        ├── ebay_comps_sheet.py     teal group headers + View → links
        ├── bid_analysis_sheet.py
        ├── glossary_sheet.py       Restructured sections + disclaimer
        ├── column_registry.py      my_price added
        └── styles.py
```

---

## 5. Data Flow

```
run.py
  → load(filepath, provider, vision_provider)
      → normalization/pipeline.py

  → build_report(...)
      → core/pricing.py (bridge):
          → get_prices(rows, provider, ...)
              → ai_pipeline.run():
                  → _content_key(description, brand, condition) cache check
                  → condition grouping → classify → matrix
                  → slim items (strip _cls/_ebay_selected)
                  → price_items() → cache write (condition in key)
              → ebay_pipeline.run() [ai+ebay]:
                  → ebay_cache check → load comps
                  → Apify fetch → stage → AI filter → IQR median
                  → ebay_cache + ebay_listing_cache write
          → ManifestReport(ebay_comps=ebay_comps_map)

  → export(report, path, mode)
      → write_ebay_comps() → comps_row_map
      → write_inventory(comps_row_map)
      → write_dashboard(), write_bid_analysis(), write_glossary()
```

---

## 6. Provider Architecture

**OpenAIProvider** (classification, pricing, mapping, eBay filter):
- `json_object` mode
- `char_budget=8000`, no `max_batch` cap
- Dynamic `max_tokens`
- Slim items before pricing (pipeline fields only)
- 500 RPM, no throttling

**GroqProvider** — vision only (free)

**EbayProvider** — Apify caffein.dev actor

All prompts in `pricing/support/prompts.py` — switching provider = new file + `.env` change.

---

## 7. Normalization Pipeline

```
1. Platform detection
2. Drop 100% empty columns
3. Blocklist + hardcoded mapping
4. AI mapper
5. rescue_by_value(): Pass A (correction) + Pass B (promotion)
```

---

## 8. Platform Profiles

**Via Trading:** pricer_exclude (price columns), value_blocklist (TL brand)
**B-Stock:** classifier_context ("customer returns...")

---

## 9. AI Pricing Pipeline

```
_content_key(description, brand, condition) cache check — collision-safe

condition grouping → AI classification (dynamic max_tokens)
  → {condition, category, brand, ebay_query}

condition_resolver() → UNKNOWN = avg(NEW, OPEN_BOX, RETURNS, DAMAGED)

matrix.py → floor/ceiling per (condition, category, brand)

Slim items: strip _cls, _ebay_selected only
  Everything else — all manifest fields — reaches build_pricing_prompt

GENERIC/UNKNOWN → calc
MAJOR/KNOWN    → ai (GPT-4o-mini, dynamic max_tokens, char_budget=8000)

cache write → ai prices only, condition in key
```

---

## 10. eBay Market Data Pipeline

```
select_ebay_items() → top N or above threshold

Per item:
  1. ebay_cache check (90-day) → load comps from ebay_listing_cache
  2. ebay_raw_staging check (crash recovery)
  3. Apify fetch (count=25, daysToScrape=90)
  4. isBestOfferAccepted filter
  5. AI title filter (batch=20, 3 criteria)
  6. IQR median (strip 15%/85%)
  7. ebay_cache + ebay_listing_cache write (append)
  8. Build comps → ManifestReport.ebay_comps
  9. Staging cleanup
```

---

## 11. Classification System

**CONDITION:** NEW | OPEN_BOX | RETURNS | DAMAGED | UNKNOWN
**CATEGORY:** ELECTRONICS | APPAREL | HOME | TOYS | HEALTH | SPORTS | MEDIA | MIXED
**BRAND:** MAJOR | KNOWN (default) | GENERIC

No hints. Manifest data accepted as-is.

---

## 12. Pricing Matrix

120 cells: `_BASE × _CAT_ADJ × _BRAND_ADJ`

Base (KNOWN): NEW 55-70%, OPEN_BOX 40-55%, RETURNS 25-38%, DAMAGED 7-16%
ELECTRONICS ×1.10 | HEALTH opened ×0.28-0.35
MAJOR×1.06 | KNOWN×1.00 | GENERIC×0.94

Rating: HIGH ≥40% | MEDIUM ≥25% | LOW <25%

---

## 13. Caching Architecture

| File | Key | TTL |
|------|-----|-----|
| `ai_mapping_cache.db` | hash(sorted columns) | Permanent |
| `pricing_cache.db` | `_content_key(desc, brand, condition)` | Mixed |
| `ebay_cache.db` | hash(query + marketplace) | Never deleted |
| `columns_cache.db` | hash(sorted columns) | Permanent |

**Key design:**
- `_content_key(description, brand, condition)` — condition prevents collision
- `_price_key(description, brand, category, condition)`
- `generate_item_id()` → UUID4 surrogate key (Stage 2 DB identity)

---

## 14. Excel Report

**Sheet order:** Dashboard → Inventory → eBay Comps → Bid Analysis → Glossary → Platform Guide

**Terminology (v5.0):**
- Est. Resale Value (was Est. Market Value)
- Resale Value (was Market Value)
- Ceiling Bid (was MAX BID)

**My Price column (new):**
Priority: My Price → Global % Override → AI estimate
Formula: `=IF(my_price<>"", my_price, IF(Dashboard!$C$9<>"", ROUND(unit_retail*C9,2), ai_price))`

**Glossary restructured:**
YOUR MANIFEST DATA | TOOL ESTIMATES | eBay SOLD DATA | LOT SUMMARY |
DASHBOARD SETTINGS | CEILING BID CALCULATOR | FINANCIAL ANALYSIS
Disclaimer added at top.

**Color updates:**
- Passthrough columns: navy `4A7AB5` (was grey)
- unit_retail background: deeper blue `BFDBFE`
- ebay_median background: deeper teal `C6EAE0`
- My Price / Qty: white (editable input areas)

**Source values:** `ai` | `calc` | `cached` | `manual $` | `global %`

---

## 15. Configuration Reference

```ini
API_PROVIDER=openai
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-4o-mini
VISION_PROVIDER=groq
GROQ_API_KEY=gsk-...
GROQ_VISION_MODEL=meta-llama/llama-4-scout-17b-16e-instruct
APIFY_API_KEY=apify_api_...
PRICING_CACHE_TTL_DAYS=3
EBAY_REFETCH_DAYS=90
EBAY_PIPELINE_LOG=false
```

run.py settings:
```python
PRICING_MODE = "ai+ebay"
EBAY_TOP_N   = 3
MODE         = "full"
```

Removed dead variables: `OPENAI_MAX_BATCH`, `GROQ_SLEEP_BETWEEN_CALLS`, `GROQ_COOLDOWN_*`

---

## 16. Design Decisions

**Condition in cache key:** Fixes collision bug where two identical items (same description + brand)
with different conditions overwrote each other. `_content_key` now includes raw manifest condition.

**UUID4 item_id:** Surrogate key on `ManifestRow`, generated once after merge. Separate from
`_content_key` — content key for cache reuse, UUID for DB traceability.

**`max_batch` removed:** `char_budget=8000` is sole batch control. Batch size adapts to item
content size naturally. Dynamic `max_tokens` handles output side.

**Slim items for pricing:** Only `_cls` and `_ebay_selected` stripped before batching.
Fixed truncation bug — bloated dicts (577 chars) caused empty responses; slim (280 chars) resolved it.

**Dynamic exclude approach for prompts:** `_build_item_entry(item, header, exclude)` shared by both
prompts. No hardcoded field lists. New ManifestRow fields flow automatically. `unit_retail` kept
in classification (price tier signal), excluded from pricing (already in header as `retail`).

**My Price column:** Client priority override. Source column updates automatically.
AI estimate preserved as reference even when My Price active.

**Glossary as dynamic documentation:** YOUR MANIFEST DATA section built from actual manifest
columns at export time — different every manifest.

**Sheet protection removed:** openpyxl incompatible with Excel on Windows. Deferred to Stage 2 XML fix.

---

## 17. Known Limitations

- Via Trading GENERIC:40-60% — TL items + abbreviated descriptions
- GPT-4o-mini non-determinism on ambiguous items (cache locks in first result)
- Empty results not cached — zero-result items re-fetch every run
- Sheet protection removed — Stage 2 XML fix

---

## 18. Roadmap

### Completed in this version (v5.0)
- Cache collision fix (condition in `_content_key` and `_price_key`)
- UUID4 `item_id` on `ManifestRow` + `EnrichedRow.item_id` proxy
- `max_batch` removed — `char_budget` sole control
- Dynamic `max_tokens` for all AI calls
- Slim items for pricing (pipeline fields only stripped)
- Dynamic prompt field sending (`_CLASSIFY_EXCLUDE`, `_PRICING_EXCLUDE`, `_build_item_entry`)
- `_condition` bug fixed → `condition` in pricing prompt
- `unit_retail` now sent to classification
- My Price column + 3-priority `est_price` formula
- Glossary restructured + disclaimer
- Terminology update (Ceiling Bid, Est. Resale Value, Resale Value)
- Color updates (passthrough navy, deeper blues/teals, white editable areas)

### Deferred
- Empty result caching (7-day TTL)
- Sheet protection via XML manipulation
- UUID4 full DB schema (generate_item_id() ready)
- UPC in content_key
- MSRP flags, category diversity score
- pricing_log.db
- Matrix calibration from real eBay data

### Stage 2 — Flask Web App
- PostgreSQL, Celery, full UUID4 DB schema
- Client price corrections as calibration data

### Stage 3 — Credits-based SaaS
- Credits system, manifest history, API access
- Price trend analytics from ebay_listing_cache