# Column Normalization Pipeline

## Purpose

Manifests from different platforms use different column names. The normalization pipeline translates any column naming convention into a fixed set of internal field names that the rest of the tool understands.

---

## Normalization Order (strict)

```
1. Platform detection on ORIGINAL columns
   (fingerprint check before any modifications)

2. Drop 100% empty columns
   (after platform detection so fingerprint still works)

3. Apply platform blocklist
   (remove price-contaminating columns)

4. Apply certain hardcoded platform mappings
   (only structurally certain — e.g. SKU → lot_id for Via Trading)

5. AI mapper on remaining unmapped columns
   (with platform_hint if platform detected)

6. rescue_by_value():
   Pass A — correct wrongly-mapped identifier fields
   Pass B — promote passthrough columns by value pattern
```

---

## Internal Field Names

```
description    product name / title
brand          manufacturer / brand name
qty            quantity / units
unit_retail    price per single unit (brand new retail / MSRP)
ext_retail     extended retail = unit price × quantity
asin           Amazon ASIN — exactly 10 chars starting with B
upc            UPC barcode — exactly 12 digits
ean            EAN barcode — exactly 13 digits (not ISBN)
isbn           ISBN — 10 or 13 digits starting with 978/979
category       product category
subcategory    product subcategory
lot_id         lot / pallet / location identifier
condition      item condition
color          color variant
size           size variant
item_number    SKU / model number / internal reference
functionality  functional status notes
notes          general notes
style          style number
```

---

## MAPPING_SYSTEM Prompt Rules

The AI mapper prompt (`pricing/prompts.py`) explicitly defines identifier fields to prevent misclassification:

- `asin` → 10 chars starting with B (Amazon ASIN)
- `upc` → exactly 12 digits
- `ean` → exactly 13 digits (not ISBN)
- `isbn` → 10 or 13 digits starting with 978/979
- `lot_id` → auction identifier, NOT a product barcode

This prevents the AI from mapping `EAN` → `lot_id` because both are "identifiers".

---

## Platform Profiles

Profiles serve protection and context only. Design principle: only hardcode what is guaranteed across ALL manifests from a platform. Leave everything else to AI mapper.

### Via Trading

```python
"mapping":        {"SKU": "lot_id"},     # only certain structural mapping
"mapping_hint":   "Subcategory2 often contains brand...",
"blocklist":      {YourUnitPrice, YourEXTPrice, price, PricePercent, ...},
"pricer_exclude": {AppxWholesaleValue, YourUnitPrice, price, ...},
"value_blocklist":{"brand": {"TL"}},     # TL = internal placeholder, not real brand
"classifier_context": None,
```

### B-Stock

```python
"mapping":        {},                    # AI handles all mapping
"blocklist":      set(),
"pricer_exclude": set(),
"classifier_context": "B-Stock lots are typically customer returns..."
```

---

## Platform Profile Fields

| Field | Purpose |
|-------|---------|
| `fingerprint` | Set of column names to detect this platform |
| `mapping` | Certain structural mappings only |
| `mapping_hint` | Context string passed to AI mapper |
| `blocklist` | Columns never mapped to internal fields |
| `pricer_exclude` | Columns never sent to AI pricer (sent to classifier only) |
| `value_blocklist` | `{field: {values}}` — strip placeholder values per field per item |
| `classifier_context` | String injected into classification prompt |
| `descriptions` | Column descriptions for Platform Guide sheet |

---

## rescue_by_value() — Two Passes

### Pass A: Correct wrongly-mapped identifiers

Checks already-mapped identifier fields (`asin`, `upc`, `ean`, `isbn`, `lot_id`) against value patterns. If values don't match the claimed field type → corrects the mapping.

Example:
```
AI maps "EAN" → "lot_id"
rescue_by_value Pass A: lot_id values are 13-digit numbers
→ Detected as EAN pattern
→ Corrected: lot_id → ean
→ Terminal: "🔍 Value correction: 'lot_id' → 'ean' (values match ean pattern)"
```

### Pass B: Promote passthrough columns

Scans every unmapped (passthrough) column for identifier patterns:

| Pattern | Threshold | Promoted to |
|---------|----------|------------|
| `^B[A-Z0-9]{9}$` | 80% | `asin` |
| `^\d{12}$` | 80% | `upc` |
| `^\d{13}$` (not 978/979) | 80% | `ean` |
| `^\d{13}$` (978/979 prefix) | 80% | `isbn` |
| `^\d{9}[\dX]$` | 80% | `isbn` |

Handles manifests where barcodes are in columns named `"Item #"`, `"Code"`, `"Reference"`, etc.

---

## AI Mapping Cache

`ai_mapping_cache.db` stores mapping results under two keys:

1. **Full key:** `hash(sorted all column names)` — exact format match
2. **Mapped key:** `hash(only columns that mapped to internal fields)` — partial match

The mapped key enables cache hits when two manifests have the same core columns but different passthrough columns.

Terminal output:
```
🗄️  Column mapping: cache hit (free, seen this format before)
🤖  New manifest format detected. Asking AI for column mapping...
✅  Mapped 7/11 columns. Saved to cache — next time is free.
```

---

## col_map: Original Column Name Preservation

`col_map` maps internal field → original manifest column name:

```python
col_map = {
    "description": "Title",          # original name preserved
    "brand":       "Manufacturer",
    "qty":         "Quantity",
}
```

This is used by the Glossary sheet to show clients their original column names.
Built using `pre_rename_cols` (captured just before renaming) zipped with `renamed_df.columns`.

---

## Passthrough Columns

Columns not mapped to any internal field are kept as passthrough. They appear:
- In the Inventory sheet (grey, with original name in subtitle)
- In the Glossary sheet (marked "not mapped — kept as-is")
- Sent to the AI classifier as `_extra_` fields for brand/condition signals