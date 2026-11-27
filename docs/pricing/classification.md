# Classification System

## How Items Are Classified

GPT-4o-mini receives ALL available fields per item and returns four values.
No hints. No pre-filtering. AI sees full item context and decides holistically.

---

## Four Output Fields

| Field | Values | Notes |
|-------|--------|-------|
| `condition` | NEW / OPEN_BOX / RETURNS / DAMAGED / UNKNOWN | Hard stop if invalid |
| `category` | ELECTRONICS / APPAREL / HOME / TOYS / HEALTH / SPORTS / MEDIA / MIXED | Hard stop if invalid |
| `brand` | MAJOR / KNOWN / GENERIC | Hard stop if invalid |
| `ebay_query` | 5-7 word eBay search string | Best-effort, never triggers retry |

---

## CONDITION Tier

| Tier | Signals | Notes |
|------|---------|-------|
| `NEW` | factory sealed, overstock, shelf pull, new in box | Must be explicitly stated |
| `OPEN_BOX` | open box, like new, grade A, fully functional | Must be explicitly stated |
| `RETURNS` | customer returns, untested, used, ungraded | Must be explicitly stated |
| `DAMAGED` | broken, defective, salvage, cracked, parts only | Must be explicitly stated |
| `UNKNOWN` | no condition info anywhere | Default when not clearly stated |

**Signal hierarchy (strongest to weakest):**
1. Condition field explicit text
2. Client description (pallet_description.txt)
3. Platform context (e.g. B-Stock = typically returns)
4. Condition keywords in ANY item field (description, notes, functionality)
→ Nothing found → UNKNOWN. No guessing. No hints from qty or retail price.

**Key rule:** Do NOT infer RETURNS from liquidation context alone. UNKNOWN is correct when no signal exists.

---

## CATEGORY Tier

| Tier | Covers |
|------|--------|
| `ELECTRONICS` | phones, computers, cameras, audio, TVs, video games, gaming, printers, networking, wearables, smart home. **RULE: "Electronics ->" in manifest category = ALWAYS ELECTRONICS** |
| `APPAREL` | clothing, shoes, accessories, jewelry, watches, costumes, eyewear |
| `HOME` | appliances, furniture, kitchen, garden, tools, building, rugs, mattresses, sewing machines |
| `TOYS` | toys, games, kids, baby, playsets, dolls, figurines |
| `HEALTH` | beauty, personal care, cosmetics, supplements, vision & optical |
| `SPORTS` | sports, outdoors, automotive, fitness, exercise |
| `MEDIA` | books, DVDs, music, office supplies, shredders |
| `MIXED` | genuinely mixed lots — use only when truly ambiguous |

**Important:** The tool accepts manifest category data as-is and does not correct client errors. Brand tier (MAJOR/KNOWN/GENERIC) is inferred independently of manifest category. A Ray-Ban Smart Glasses item categorized as Health & Beauty by the client is priced as HEALTH — the tool does not override this.

---

## BRAND Tier

| Tier | Definition | Default |
|------|-----------|---------|
| `MAJOR` | Buyers seek this brand by name and pay premium for it. Name alone justifies higher secondhand price. | — |
| `KNOWN` | Real brand with genuine market identity. Buyers recognize it and factor it into decision. | **Default when uncertain** |
| `GENERIC` | Buyers search product type not brand name. Truly commodity. | Only when confident |

**Brand inference rule:** Use ALL available information — description, model number, UPC, category, subcategory, any extra fields — to identify brand using product knowledge proactively. Many brands are identifiable from product names even without an explicit brand field.

Example anchors (not exhaustive):
- MAJOR: Apple, Samsung, Sony, Nintendo, Razer, Nike, Lego, Disney, Dell, HP, Dyson, Nerf, Hasbro, AMD, Microsoft, Starlink, Ray-Ban, Janome
- KNOWN: B.Toys, Bendon, Lenovo, ASUS, JBL, Bose, VIZIO, Onn, Mainstays, Pen+Gear, BackBone, HORI, RIG
- GENERIC: Dimple, Hi Flding Mattress, unbranded white-label items with no market identity

**GENERIC is rare.** Most liquidation items have some brand identity. When uncertain → KNOWN.

---

## ebay_query Field

Generated during classification at zero extra API cost — same batch, same call.

```json
{
  "condition":  "RETURNS",
  "category":   "ELECTRONICS",
  "brand":      "MAJOR",
  "ebay_query": "Ray-Ban Meta Wayfarer Large Smart Glasses"
}
```

Rules the AI follows:
- Use ALL available fields (description, brand, category, subcategory, notes, any extra field)
- Format: Brand + product type + key distinguishing spec
- 5-7 words maximum
- Do NOT invent details not in the item data
- Do NOT include condition words (new, used, refurbished)
- Do NOT include internal part numbers or SKU codes

Stored permanently in `pricing_cache.db` classifications table alongside condition/category/brand.
Used in Block 3 eBay pipeline — passed directly to caffein.dev Apify search.

If `ebay_query` is missing from AI response → empty string stored, non-blocking.
Classifier retry logic never triggered by missing `ebay_query`.

---

## Condition Resolution for UNKNOWN

When classification returns UNKNOWN condition:

```python
price = (apply_price(NEW, cat, brand, retail)
       + apply_price(OPEN_BOX, cat, brand, retail)
       + apply_price(RETURNS, cat, brand, retail)
       + apply_price(DAMAGED, cat, brand, retail)) / 4
```

Simple equal-weight average. More honest than probability-weighted approach which requires unverifiable assumptions about condition distribution. Source: `calc`.

---

## Pricing Matrix Architecture

120 cells computed from 3 tables:

```python
_BASE = {
    NEW:      (0.55, 0.70),
    OPEN_BOX: (0.40, 0.55),
    RETURNS:  (0.25, 0.38),
    DAMAGED:  (0.07, 0.16),
    UNKNOWN:  (0.30, 0.44),
}

_CAT_ADJ = {
    # (NEW, OPEN_BOX, RETURNS, DAMAGED, UNKNOWN) multipliers
    ELECTRONICS: (1.10, 1.10, 1.10, 1.15, 1.10),
    HOME:        (0.95, 0.95, 0.92, 0.90, 0.93),
    TOYS:        (0.90, 0.90, 0.90, 0.85, 0.90),
    SPORTS:      (0.88, 0.88, 0.88, 0.85, 0.88),
    APPAREL:     (0.82, 0.80, 0.78, 0.75, 0.80),
    HEALTH:      (0.82, 0.35, 0.28, 0.20, 0.45),  # safety drop on opened items
    MEDIA:       (0.55, 0.52, 0.48, 0.45, 0.50),
    MIXED:       (0.88, 0.86, 0.84, 0.80, 0.86),
}

_BRAND_ADJ = {MAJOR: 1.06, KNOWN: 1.00, GENERIC: 0.94}
```

Max brand gap: 7% (MAJOR to GENERIC) — defensive against misclassification impact.

---

## Sample Matrix Values (approximate)

| Condition | Category | MAJOR | KNOWN | GENERIC |
|-----------|---------|-------|-------|---------|
| NEW | ELECTRONICS | 61-77% | 58-72% | 54-68% |
| OPEN_BOX | ELECTRONICS | 44-61% | 42-57% | 39-53% |
| RETURNS | ELECTRONICS | 27-42% | 26-40% | 24-37% |
| UNKNOWN | ELECTRONICS | ~42% avg | ~40% avg | ~37% avg |
| NEW | TOYS | 50-63% | 47-59% | 44-56% |
| RETURNS | APPAREL | 19-30% | 18-28% | 17-26% |
| DAMAGED | HEALTH | 1-3% | 1-3% | 1-3% |

---

## How Price Is Calculated

**GENERIC items — Python formula, no API:**
```python
pct = floor_pct + (ceiling_pct - floor_pct) * 0.30
price = round(retail * pct, 2)
# Lower third of range — conservative bias
```

**MAJOR/KNOWN items — AI pricing within bounds:**
```python
floor   = retail * floor_pct
ceiling = retail * ceiling_pct
# AI receives floor + ceiling → picks price within them
# Hard clamp: price = max(floor, min(ai_price, ceiling))
# Price can never exceed retail
```

---

## Rating Thresholds

Applied to `% of retail` (est. market price / unit retail):

| Rating | Threshold |
|--------|-----------|
| **High value** | ≥ 40% of retail |
| **Medium value** | ≥ 25% of retail |
| **Low value** | < 25% of retail |

Industry context: 40%+ = worth bidding confidently, 25-40% = evaluate carefully, <25% = risky.

---

## Two-Level Retry

**Level 1 — inside the provider:**
Handles truncation (fewer items returned than sent), rate limits, network errors.
Provider-specific implementation.

**Level 2 — inside classifier.py:**
After provider returns, checks every item has a valid result.
Missing or invalid → retry up to `MAX_RETRIES=3` rounds.
Still not 100% → hard stop.

**Hard stop on partial failure:**
Partial classification is worse than no report. There is no way to tell the client which prices are reliable and which are defaults. 100% or nothing.

---

## Known Limitations

**Via Trading GENERIC:40-60%**
Items with TL in brand field + abbreviated descriptions (e.g. "15 IPS INTEL I5 305") cannot be reliably identified. TL is stripped via value_blocklist but descriptions lack sufficient brand signal. These price at GENERIC/UNKNOWN matrix rates (conservative). Accepted limitation.

**GPT-4o-mini non-determinism on ambiguous items**
Even at temperature=0, some items with weak signals produce different brand results across runs. Items with explicit brands (Samsung, Apple, Sony) are always stable. GENERIC count for ambiguous manifests may vary 40-60 between runs.

**Manifest data accepted as-is**
The tool does not correct client category errors. Brand tier is inferred independently but manifest category is used as-is for matrix pricing.