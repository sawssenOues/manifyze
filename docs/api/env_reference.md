# .env Variable Reference

## Complete .env File

```ini
# ── API Provider ──────────────────────────────────────────────────────────────
API_PROVIDER=openai
# Controls which provider handles classification, pricing, column mapping,
# and eBay title filtering.
# Options: openai | groq
# Note: groq does not support filter_ebay_titles() — use openai for ai+ebay mode

VISION_PROVIDER=groq
# Controls which provider reads image manifests.
# Options: groq
# Default: groq (Llama 4 Scout — free)

# ── OpenAI API ────────────────────────────────────────────────────────────────
OPENAI_API_KEY=sk-...
# Required when API_PROVIDER=openai

OPENAI_MODEL=gpt-4o-mini
# Model for classification, pricing, column mapping, eBay title filter
# Default: gpt-4o-mini (~$0.001-0.035/manifest AI cost)

# ── Groq API ──────────────────────────────────────────────────────────────────
GROQ_API_KEY=gsk-...
# Required for vision (image manifests). Free tier at console.groq.com

GROQ_MODEL=llama-3.1-8b-instant
# Text model — used only if API_PROVIDER=groq (fallback)

GROQ_VISION_MODEL=meta-llama/llama-4-scout-17b-16e-instruct
# Vision model for reading image manifests
# Always Groq regardless of API_PROVIDER

GROQ_CHAR_BUDGET=6000
# Max chars per Groq API request (controls batch sizing)

GROQ_MAX_BATCH=15
# Max items per Groq batch
# OpenAI uses 40 items/batch — this only applies to Groq

# ── Apify / eBay ──────────────────────────────────────────────────────────────
APIFY_API_KEY=apify_api_...
# Required when PRICING_MODE=ai+ebay in run.py
# Get key at console.apify.com

EBAY_RESULTS_PER_QUERY=25
# Number of sold listings to fetch per item from Apify
# Default: 25 (buffers against BO filter + AI filter removing some results)

EBAY_DAYS_TO_SCRAPE=90
# How many days back to look for sold listings
# Default: 90 (wider window improves sample for slow-moving items)

EBAY_MIN_FEEDBACK_SCORE=10
# Minimum seller feedback score to include a listing
# Default: 10 (excludes near-zero-feedback sellers)

EBAY_REFETCH_DAYS=90
# How many days before a cached eBay result is considered stale
# Default: 90 (re-fetch if newest ebay_cache row older than 90 days)

EBAY_PIPELINE_LOG=false
# Set to true to write detailed per-item log to ebay_pipeline_log.txt
# Logs: raw listings, AI filter decisions, kept/dropped, median per item
# Default: false (terminal output only)

# ── Pricing Cache ─────────────────────────────────────────────────────────────
PRICING_CACHE_TTL_DAYS=3
# How many days before a cached AI price expires
# Default: 3 (classifications never expire — only prices)
```

---

## run.py Settings (not .env)

These are set directly in `run.py`, not in `.env`:

```python
MODE         = "full"      # "simple" | "full"
                           # full adds: Bid Analysis sheet, financial columns
PRICING_MODE = "ai+ebay"   # "ai" | "ai+ebay"
                           # ai+ebay fetches real eBay sold data for top items
EBAY_TOP_N   = 3           # top N items by retail price for eBay lookup
                           # set to None to use EBAY_MIN_RETAIL instead
EBAY_MIN_RETAIL = None     # alternative: all items above this retail price
```

---

## Removed Variables (do not use)

| Variable | Reason |
|----------|--------|
| `PRICING_PROVIDER` | Replaced by `API_PROVIDER` |
| `GROQ_BATCH_SIZE` | Replaced by `GROQ_MAX_BATCH` |
| `GROQ_SLEEP_BETWEEN_CALLS` | Removed — Groq rate limiter hardcoded in provider |
| `GROQ_COOLDOWN_EVERY_N_CALLS` | Removed — same |
| `GROQ_COOLDOWN_SECONDS` | Removed — same |
| `EBAY_CACHE_TTL_HOURS` | Replaced by `EBAY_REFETCH_DAYS` |

---

## Variable Notes

### `API_PROVIDER` vs `VISION_PROVIDER`

- `API_PROVIDER` — classification, pricing, column mapping, eBay title filter
- `VISION_PROVIDER` — image reading only
- Independent. Default: OpenAI for API, Groq for vision.
- For `ai+ebay` mode, `API_PROVIDER` must be `openai` — Groq does not support eBay title filtering.

### eBay variables only apply in `ai+ebay` mode

When `PRICING_MODE=ai` in `run.py`, all `EBAY_*` variables are ignored. No Apify calls made.

### File encoding

`.env` must be UTF-8 or UTF-16. The tool reads it manually (no python-dotenv dependency) and handles BOM variants common on Windows.

### Cost estimate per manifest

| Mode | Config | Approx cost |
|------|--------|------------|
| `ai` | any | $0.001–0.035 |
| `ai+ebay` | EBAY_TOP_N=3 | $0.35–0.50 |
| `ai+ebay` | EBAY_TOP_N=10 | $1.00–1.10 |
| `ai+ebay` | EBAY_TOP_N=25 | $2.50–2.75 |

Apify cost: ~$0.004 per result × 25 results = ~$0.10 per item fetched.
OpenAI cost: ~$0.01–0.03 per manifest regardless of mode.