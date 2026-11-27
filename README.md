# Liquidation Manifest Analyzer

> Know your ceiling bid before the auction closes.

A Python tool for Amazon/B-Stock/Via Trading liquidation resellers. Upload a manifest
in any format — it parses it, classifies every item using AI, estimates secondhand
eBay prices, and outputs a professional Excel report with ceiling bid calculations.

---

## Quick Start

```bash
# Install dependencies
pip install -r requirements.txt

# Configure .env
API_PROVIDER=openai
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-4o-mini
VISION_PROVIDER=groq
GROQ_API_KEY=gsk-...
GROQ_VISION_MODEL=meta-llama/llama-4-scout-17b-16e-instruct
PRICING_CACHE_TTL_DAYS=3

# Run
python run.py --input manifest.xlsx --output report.xlsx
python run.py --input manifest.png  --output report.xlsx
python run.py --input manifest.csv  --output report.xlsx
python run.py --input manifest.pdf  --output report.xlsx
```

---

## Supported Input Formats

| Format | Extension | Notes |
|--------|-----------|-------|
| Excel | .xlsx .xls .xlsm | Picks best sheet automatically |
| CSV / TSV | .csv .tsv .txt | Auto-detects delimiter |
| PDF | .pdf | Bordered tables + word-position clustering |
| Image | .png .jpg .jpeg .webp | Groq vision (free) |

---

## Output

Professional multi-sheet Excel report:

- **Dashboard** — KPIs, ceiling bid calculator, lot breakdown
- **Bid Analysis** — financial analysis based on your planned bid
- **Inventory** — every item with AI price estimate, source, rating
- **Glossary** — all terms and formulas explained
- **Platform Guide** — column mapping for known platforms (B-Stock, Via Trading)

---

## AI Providers

| Role | Provider | Cost |
|------|----------|------|
| Classification + Pricing | OpenAI GPT-4o-mini | ~$0.001-0.035/manifest |
| Vision (image reading) | Groq Llama 4 Scout | Free |
| Column mapping | OpenAI GPT-4o-mini | ~$0.0001/new format |

---

## Classification

Each item classified on 3 dimensions:

**Condition:** NEW | OPEN_BOX | RETURNS | DAMAGED | UNKNOWN
**Category:** ELECTRONICS | APPAREL | HOME | TOYS | HEALTH | SPORTS | MEDIA | MIXED
**Brand:** MAJOR | KNOWN | GENERIC

Results cached permanently — same manifest format = instant, free.

---

## Caches

```
ai_mapping_cache.db   column mapping (permanent)
pricing_cache.db      classifications (permanent) + prices (3-day TTL)
```

Delete these to force fresh classification.

---

## Platform Support

| Platform | Detection | Notes |
|----------|-----------|-------|
| B-Stock | Auto | Standard format |
| Via Trading | Auto | Blocklist applied, TL brand stripped |
| Unknown | Auto | AI maps columns |

---

## Optional: Client Lot Description

Create `pallet_description.txt` in the project root to provide context:

```
All items are customer returns. Electronics lot from Amazon warehouse.
Mix of open box and untested returns.
```

This improves condition classification accuracy.