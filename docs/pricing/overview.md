# Pricing Pipeline Overview

## What This System Does

Takes a liquidation manifest (Excel, PDF, CSV, image) → estimates what each item sells for secondhand → gives the reseller a maximum safe bid before the auction closes.

Handles 100% of items including generics, discontinued products, and items with no eBay listings. Real eBay sold data used where available (`ai+ebay` mode). AI classification and Python matrix cover everything else.

---

## Pricing Modes

```python
PRICING_MODE = "ai"        # AI matrix only — fast, cheap, 100% coverage
PRICING_MODE = "ai+ebay"   # AI matrix + real eBay sold data for top items
```

**"ai" mode:**
- All items priced via AI matrix (classify → calc or ai)
- No external eBay API calls
- Cost: ~$0.001-0.035/manifest

**"ai+ebay" mode:**
- Top N items by retail (or all above threshold) get real eBay sold data
- eBay query generated during classification (stored permanently)
- caffein.dev/Apify fetches recent sold listings → AI title filter → IQR → median
- eBay median is reference only — does not replace AI price
- Divergence >30% between AI price and eBay median flagged with comment in Excel
- Cost: ~$0.35-1.10/manifest depending on EBAY_TOP_N

---

## Why Not Pure eBay Scraping

eBay scraping was evaluated and rejected:
- 20-40% of liquidation items have no eBay listings (generic brands, discontinued, bundles)
- Reliable proxy infrastructure costs $20-50/month before any revenue
- eBay ToS prohibits automated scraping
- HTML changes periodically — maintenance burden

AI pricing covers 100% of items at near-zero cost. caffein.dev/Apify provides real sold data for high-value items where it matters most.

---

## Full Pipeline

```
get_prices(rows, provider, pricer_exclude, value_blocklist, platform_context)
│
├── 1. BUILD ITEMS
│      _build_items(rows, pricer_exclude, value_blocklist)
│      All fields included. Two exclusions:
│        pricer_exclude — price-contaminating column names stripped from pricer only
│        value_blocklist — placeholder values stripped per field per item
│
├── 2. EBAY SELECTION (ai+ebay mode only)
│      select_ebay_items(items, top_n, min_retail)
│      Strategy A: EBAY_TOP_N — top N most expensive by retail
│      Strategy B: EBAY_MIN_RETAIL — all items above threshold
│
├── 3. AI PIPELINE (ai_pipeline.py)
│   │
│   ├── 3a. CACHE LOOKUP
│   │       pricing_cache.db — classifications (permanent), prices (3-day TTL)
│   │       → hit: return instantly, no API call
│   │       → miss: add to uncached list
│   │
│   ├── 3b. AI CLASSIFICATION (GPT-4o-mini, temperature=0)
│   │       classify_items(items, manifest_source, client_description, platform_context)
│   │       → {item_id: {condition, category, brand, ebay_query}}
│   │       ebay_query generated at zero extra cost — same batch, same API call
│   │       Two-level retry → HARD STOP on full or partial failure
│   │
│   ├── 3c. CONDITION RESOLUTION
│   │       UNKNOWN → condition_resolver.py
│   │       price = (NEW + OPEN_BOX + RETURNS + DAMAGED) / 4
│   │       Source: "calc"
│   │
│   ├── 3d. PYTHON MATRIX
│   │       matrix.get_price_range(condition, category, brand, retail) → (floor, ceiling)
│   │       GENERIC → apply_price lower third → final price, no API call
│   │       MAJOR/KNOWN → pass floor/ceiling to AI pricing
│   │
│   ├── 3e. AI PRICING (MAJOR/KNOWN only)
│   │       provider.price_items(items_with_bounds)
│   │       AI picks price within Python-calculated floor/ceiling
│   │       Hard clamp: price = max(floor, min(ai_price, ceiling))
│   │
│   └── 3f. CACHE WRITE
│           ai prices → pricing_cache.db (3-day TTL)
│           calc prices → never cached
│
└── 4. EBAY PIPELINE (ebay_pipeline.py, ai+ebay mode only)
    │
    ├── 4a. CACHE CHECK
    │       ebay_cache.db — if fresh (within 90 days): use cached median
    │       Load comps from ebay_listing_cache for eBay Comps sheet
    │
    ├── 4b. RESUME CHECK
    │       ebay_raw_staging — if crash recovery: skip already-fetched items
    │
    ├── 4c. APIFY FETCH (per item)
    │       caffein.dev actor, count=25, daysToScrape=90, sortOrder=endedRecently
    │       Insert to staging immediately after each fetch (crash-safe)
    │       Filter isBestOfferAccepted=true listings
    │
    ├── 4d. AI TITLE FILTER (chunked, GPT-4o-mini)
    │       3 criteria: product match, seller trust, price validity
    │       batch_size=20, chunked if >20 items selected
    │       HARD STOP if filter fails after MAX_RETRIES
    │
    ├── 4e. MEDIAN CALCULATION
    │       IQR outlier removal (strip top/bottom 15%)
    │       Median of cleaned results
    │
    ├── 4f. PERMANENT CACHE WRITE
    │       ebay_cache — append new row (never replace old rows)
    │       ebay_listing_cache — all listings with kept_by_ai flag + url field
    │
    └── 4g. STAGING CLEANUP
            delete_run(run_id) after AI filter completes
```

---

## Price Sources

| Source | Meaning | Cached? |
|--------|---------|---------|
| `ai` | MAJOR/KNOWN — AI picked price within Python bounds | ✅ 3-day TTL |
| `calc` | UNKNOWN condition or GENERIC brand — Python matrix only | ❌ Never |
| `cached` | Returned from pricing_cache.db | — already stored |

---

## eBay Data in the Report

**eBay Sold Median column** — reference only, never overrides AI price. Shows what similar items actually sold for on eBay recently. Red bold + comment when divergence >30%.

**eBay Results column** — shows `"N comps →"` as a clickable internal hyperlink. Clicking jumps to the eBay Comps sheet showing the exact listings used to calculate the median.

**eBay Comps sheet** — one group per eBay-selected item:
- Bold teal group header: ITEM NAME — N comps — median $X.XX
- One row per kept listing: title, sold price, condition, seller feedback, View → link
- `View →` links to the actual eBay sold listing URL from Apify
- Only present when `PRICING_MODE=ai+ebay` and at least one item has data

---

## Failure Handling

| Failure | Response |
|---------|----------|
| API key missing or invalid | Hard stop, clear error |
| Classification fully fails | Hard stop |
| Classification partially fails | Hard stop — partial = untrustworthy |
| Pricing AI misses items | Python midpoint of bounds (calc) |
| Pricing AI completely fails | Python midpoint for all AI items |
| Apify rate limited | 30s sleep + one retry, then mark RATE_LIMITED |
| Apify fetch error | Mark FETCH_ERROR, continue pipeline |
| Apify 0 results | Mark thin market, no data for that item |
| AI title filter fails | Hard stop — wrong eBay data is worse than no data |

---

## pricer_exclude vs value_blocklist

**pricer_exclude** (column-level):
Strips entire columns from the pricer payload.
Classifier still receives them — useful for condition/brand inference.
Example: Via Trading `YourUnitPrice` stripped from pricer, kept for classifier.

**value_blocklist** (value-level, field-specific):
Strips specific placeholder values from specific fields, per item.
Example: Via Trading `{"brand": {"TL"}}` — when brand=TL, field sent as empty. AI infers from description.

---

## Terminal Output

```
[pricing] Mode: ai+ebay
[pricing] eBay selection: 3/48 items selected (top 3 by retail price)
[classifier] Platform   : unknown — no context
[classifier] Client desc: none
[pricing] Classification: all cache hits — no API call needed
[pricing] Conditions : {'RETURNS': 46, 'OPEN_BOX': 2}
[pricing] Brands     : {'KNOWN': 28, 'MAJOR': 20}
[pricing] Categories : {'ELECTRONICS': 36, 'HOME': 6, 'TOYS': 1, 'MIXED': 1, 'HEALTH': 3}
[pricing] Unknown: 0 (weighted avg) | Calc: 0 (Python formula) | AI pricing: 0 items
[pricing] Cache hits : 48 item(s) — free, instant
[ebay] Provider ready — caffein.dev (count=25, days=90, min_feedback=10)
[pricing] eBay fetching: 3 items...
[pricing] eBay [1/3] Ray-Ban Meta Wayfarer Large Smart Glasses wit -> cache hit
[pricing] eBay [2/3] Ray-Ban Meta Wayfarer Gen 2 RW4012 Transition -> cache hit
[pricing] eBay [3/3] AMD 100-100000910WOF Ryzen 7 7800X3D 4.2 GHz  -> cache hit
[pricing] eBay results: 3/3 have data
```

eBay pipeline logger (set `EBAY_PIPELINE_LOG=true` in .env) writes detailed per-item log to `ebay_pipeline_log.txt` including all raw listings, AI filter decisions, and final status per item.

---

## run.py Configuration

```python
MODE         = "full"       # "simple" | "full"
PRICING_MODE = "ai+ebay"   # "ai" | "ai+ebay"
EBAY_TOP_N   = 3            # top N items by retail for eBay lookup
EBAY_MIN_RETAIL = None      # alternative: all items above this retail price
```

`MODE="full"` adds: Bid Analysis sheet, financial columns (Landed Cost, Net Profit/Unit, ROI%, Profitable?).
`MODE="simple"` skips financial columns — cleaner for quick analysis.