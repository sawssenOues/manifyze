# Liquidation Manifest Analyzer — Documentation Index

## What This Is

A Python tool for Amazon/B-Stock/Via Trading liquidation resellers. Parses manifest
files in any format, estimates secondhand eBay market prices using AI classification
and real eBay sold data, and outputs a professional Excel report with ceiling bid
calculations.

**Core value:** Know your maximum safe bid before the auction closes.

---

## Documentation Structure

```
docs/
├── index.md                        ← this file
├── PROJECT_REPORT.md               ← full technical report (start here)
│
├── architecture/
│   ├── overview.md                 ← system design, data flow, layer responsibilities
│   ├── file_structure.md           ← complete annotated file tree
│   └── provider_pattern.md         ← ABCs, adding new providers, prompt architecture
│
├── pricing/
│   ├── overview.md                 ← full pricing pipeline, price sources, failure handling
│   ├── classification.md           ← condition/category/brand tiers, matrix, ratings
│   └── cache_strategy.md           ← cache files, key normalization, what gets cached
│
├── excel/
│   ├── sheets.md                   ← all sheets, columns, formulas
│   └── color_system.md             ← color reference table + semantics
│
├── parsers/
│   └── normalization.md            ← column mapping pipeline, platform profiles
│
└── api/
    └── env_reference.md            ← all .env variables with current values
```

---

## Quick Start

```bash
pip install -r requirements.txt

# Configure .env
API_PROVIDER=openai
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-4o-mini
VISION_PROVIDER=groq
GROQ_API_KEY=gsk-...
GROQ_VISION_MODEL=meta-llama/llama-4-scout-17b-16e-instruct
APIFY_API_KEY=apify_api_...
PRICING_CACHE_TTL_DAYS=3
EBAY_REFETCH_DAYS=90
PRICING_MODE=ai+ebay
EBAY_TOP_N=3

# Run
python run.py --input manifest.xlsx --output report.xlsx
python run.py --input manifest.png  --output report.xlsx
python run.py --input manifest.csv  --output report.xlsx
python run.py --input manifest.pdf  --output report.xlsx
```

---

## Supported Input Formats

| Format | Extensions | Notes |
|--------|-----------|-------|
| Excel | `.xlsx` `.xls` `.xlsm` | Picks best sheet automatically |
| CSV / TSV | `.csv` `.tsv` `.txt` | Auto-detects delimiter |
| PDF | `.pdf` | Bordered tables + word-position clustering |
| Image | `.jpg` `.jpeg` `.png` `.webp` | Groq vision (free) |

---

## AI Providers

| Role | Provider | Cost |
|------|----------|------|
| Classification + Pricing + Mapping + eBay Filter | OpenAI GPT-4o-mini | ~$0.001-0.035/manifest |
| Vision (image reading) | Groq Llama 4 Scout | Free |
| eBay Sold Data | Apify caffein.dev actor | ~$0.30-1.10/manifest |

---

## Pricing Modes

| Mode | Description | Cost |
|------|------------|------|
| `ai` | AI matrix only, 100% item coverage | ~$0.001-0.035 |
| `ai+ebay` | AI matrix + real eBay sold data for top N items | ~$0.35-1.10 |

Set in `run.py`: `PRICING_MODE = "ai+ebay"` and `EBAY_TOP_N = 3`

---

## Optional: Client Lot Description

Create `pallet_description.txt` in project root to provide condition context:

```
All items are customer returns. Electronics lot from Amazon warehouse.
Mix of open box and untested returns.
```

Improves condition classification accuracy when manifest has no condition column.

---

## Caches

```
ai_mapping_cache.db    column mapping (permanent) — delete to re-map columns
pricing_cache.db       classifications (permanent) + prices (3-day TTL) + eBay staging
ebay_cache.db          eBay medians + full listing history (permanent, never deleted)
columns_cache.db       column relevance cache (permanent)
```

All files created at project root (same level as `run.py`).