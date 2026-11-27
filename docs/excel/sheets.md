# Excel Report Sheets

## Report Modes

| Feature | simple | full |
|---------|--------|------|
| Dashboard | ✅ | ✅ |
| Inventory | ✅ | ✅ |
| eBay Comps | if ai+ebay | if ai+ebay |
| Bid Analysis | ❌ | ✅ |
| Glossary | ✅ | ✅ |
| Platform Guide | if detected | if detected |
| Amber financial columns | ❌ | ✅ |

**Sheet order:** Dashboard → Inventory → eBay Comps → Bid Analysis → Glossary → Platform Guide

Set `MODE = "full"` or `MODE = "simple"` at the top of `run.py`.
Set `PRICING_MODE = "ai+ebay"` for eBay Comps sheet to appear.

---

## Dashboard Sheet

Key cell: `D3` = Est. Resale Value (anchor for all downstream formulas).

```
R1    Title banner
R2    KPI labels:   A=SKU lines  B=Total units  C=Brand-new retail
                    D=Est. Resale Value  E=% of retail  F=Verdict
R3    KPI values — navy A/B/C, purple D/E/F with CF color coding
R5    Settings header
R6    Shipping Cost ($)              → C6   yellow editable
R7    Additional Fees ($)            → C7   yellow editable
R8    Target Margin (%)              → C8   yellow editable (default 20%)
R9    Global Price Override (%)      → C9   yellow editable (blanks per-item prices)
R11   Ceiling Bid Calculator header
R12   Ceiling Bid - Total ($)        = ROUND((D3-C6-C7)*(1-C8),2)
R13   Ceiling Bid Landed Cost ($)    = C12+C6+C7
R14   Ceiling Bid % of Retail        = C13/SUM(Ext.Retail)
R15   Ceiling Bid / Unit avg ($)     = C13/SUM(Qty)
R16   Net Profit at Ceiling ($)      = D3-C13
R17   ROI at Ceiling %               = C16/C13
R19   Ceiling Bid Decision header
R20   Live decision text (updates as user enters bid in Bid Analysis)
R22+  Lot Breakdown table
```

---

## eBay Comps Sheet (ai+ebay mode only)

Only present when `PRICING_MODE=ai+ebay` and at least one item has eBay comp data.

Shows the actual eBay sold listings used to calculate each item's median price.
Grouped by item — one teal group header per eBay-selected item with data.

### Structure

```
For each eBay-selected item with comps:

  [GROUP HEADER — bold teal background]
  ITEM NAME IN CAPS  —  N comps  —  median $X.XX

  [COLUMN HEADERS — mid teal background]
  Listing Title | Sold Price | Condition | Seller Feedback | View on eBay

  [DATA ROWS — alternating white / light teal]
  Full title text | $XXX.XX | Pre-Owned | 84,800 / 99.9% | View →

  [GAP ROW]
  (thin white separator before next group)
```

### Columns

| Column | Width | Notes |
|--------|-------|-------|
| Listing Title | 130+ (auto-fit) | Full eBay listing title |
| Sold Price | 14 | `$#,##0.00` format, bold |
| Condition | 16 | eBay condition label (Pre-Owned, Brand New, etc.) |
| Seller Feedback | 20 | `score / positive%` e.g. `84,800 / 99.9%` |
| View on eBay | 14 | Clickable `View →` link to actual eBay sold listing |

### How it connects to Inventory

The eBay Results column in the Inventory sheet shows `"N comps →"` as a clickable
internal hyperlink. Clicking jumps directly to the first data row of that item's
group in the eBay Comps sheet.

`comps_row_map` is built by `write_ebay_comps()` and passed to `write_inventory()`.

---

## Bid Analysis Sheet (full mode)

```
R1    Title
R3    Settings header
R4    My Planned Bid ($)    → C4   yellow editable
R6    Financial Analysis header
R7    Total Cost - Landed Cost ($)   = C4 + Dashboard!C6 + Dashboard!C7
R8    You Are Buying at % of Retail  = C7/SUM(Ext.Retail)
R9    Cost / Unit avg ($)            = C7/SUM(Qty)
R10   Total Net Profit ($)           = Dashboard!D3 - C7
R11   Net Margin %                   = C10/Dashboard!D3
R12   ROI %                          = C10/C7
R14   Comparison header
R15   Column headers: Metric | Your Bid | Ceiling Bid | My Bid - Ceiling
R16-22 Comparison rows (7 metrics)
R24   Decision header
R25   Decision verdict (CF: green/amber/red)
R26   Cost + profit summary
R27   Guidance line
```

**Safety Buffer:** 0.15 hardcoded internally. Tight = within 15% of ceiling.

---

## Inventory Sheet

### Two-Row Header

Row 1: Tool column name (bold, colored by style family)
Row 2: Original manifest column name in parentheses (italic, lighter shade)

### Column Groups

**Manifest columns (navy):** Lot ID, Item Description, Brand, Color, Size,
Qty ✏ editable, Unit Retail ($) ✏ editable, Ext. Retail ($), + any unmapped
passthrough columns (navy)

**Tool computed (purple):**

| Column | Subtitle | Formula / Behavior | Editable |
|--------|---------|-------------------|---------|
| Est. Resale Value / Unit ($) | `(AI estimate — updates with My Price or Global %)` | `=IF(my_price<>"", my_price, IF(Dashboard!$C$9<>"", ROUND(unit_retail*C9,2), ai_price))` | ❌ (read formula) |
| My Price | `(your price overrides all) ✏ editable` | Client fills in — highest priority override | ✅ white bg, purple header |
| Source | `(price origin)` | `=IF(my_price<>"","manual $", IF(Dashboard!$C$9<>"","global %", ai_source))` | ❌ |
| % of Retail | `(estimate vs retail)` | = est_price / unit_retail | ❌ |
| Resale Value ($) | `(total est. revenue)` | = est_price × qty | ❌ |
| Rating | — | High/Medium/Low based on % of retail | ❌ |

**eBay columns (teal font, ai+ebay mode):**

| Column | Subtitle | Behavior |
|--------|---------|---------|
| eBay Sold Median ($) | `(reference only — eBay sold median)` | Dollar value if data exists. "No data" (grey italic) if selected but no results. Empty if not selected. Red bold + comment if divergence >30%. |
| eBay Results | `(results after filtering)` | `"N comps →"` clickable hyperlink to eBay Comps sheet. Green ≥8, amber 4-7, red 1-3. "not selected" (grey italic) / "0 results" (grey italic). |

**Financial columns (amber, full mode only):**

| Column | Subtitle | Formula |
|--------|---------|---------|
| Total Cost / Item | `(Landed Cost)` | = (ext_retail/SUM(ext_retail)) × Landed Cost |
| Net Profit / Item | `(Net Profit / Unit)` | = est_price - proportional_cost |
| Profitability (ROI%) | `(ROI %)` | = net_profit / proportional_cost |
| Profitable? | `(YES / TIGHT / NO)` | CF: green/amber/red |

### Rating Thresholds

- **High value** ≥ 40% of retail
- **Medium value** ≥ 25% of retail
- **Low value** < 25% of retail

### My Price Priority Logic

1. My Price (client fills in) → highest priority
2. Global % Override (Dashboard C9)
3. AI estimate (preserved as reference)

### eBay Divergence Indicator

When eBay median differs from AI price by more than 30%, the eBay Sold Median cell shows:
- Red bold font
- Excel comment with direction: "⚠️ eBay price is X% ABOVE/BELOW AI estimate — [guidance]"

---

## Source Column Values

| Value | Meaning |
|-------|---------|
| `ai` | AI priced within Python matrix bounds |
| `calc` | Python matrix formula (UNKNOWN condition or GENERIC brand) |
| `cached` | Returned from pricing_cache.db |
| `manual $` | Client typed a price into My Price column |
| `global %` | Dashboard C9 (Global Price Override) is active |

---

## Glossary Sheet

Disclaimer at top (grey italic, `F9F9F9` bg).

4 columns: Term | Full Name | What It Means | Formula / How It Is Calculated

Sections with section headers:
- **YOUR MANIFEST DATA** — dynamic, built from actual manifest columns. Shows original column name → what it means → notes. Passthrough columns shown as "(not mapped)".
- **TOOL ESTIMATES** — Est. Resale Value, My Price, Source, % of Retail, Resale Value, Rating, Note
- **eBay SOLD DATA** — conditional on `has_ebay_data`, teal header `0F6E56`; eBay Sold Median and eBay Results with full explanations
- **LOT SUMMARY** — conditional on `_has_lots`
- **DASHBOARD SETTINGS** — Shipping, Fees, Target Margin, Global % Override
- **CEILING BID CALCULATOR** — all 6 rows
- **FINANCIAL ANALYSIS — BID ANALYSIS SHEET** — full mode only
- **FINANCIAL ANALYSIS — INVENTORY AMBER COLUMNS** — full mode only

---

## Platform Guide Sheet

Appears automatically when manifest matches a known platform (Via Trading, B-Stock).

3 columns: Column Name in Manifest | Maps To | In Our Tool

Shows every original column, its internal mapping, and its meaning.
Excluded (blocklisted) columns shown in grey with "Excluded" label.
Sheet is read-only (protected).