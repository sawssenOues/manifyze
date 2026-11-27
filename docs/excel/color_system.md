# Color System

All colors defined in `exporters/excel/styles.py` and `exporters/excel/ebay_comps_sheet.py`.

## Color Reference

| Constant | Hex | Used For |
|----------|-----|---------|
| `C_DARK_BLUE` | `1E3A5F` | Title banners, section headers, navy manifest columns |
| `C_MID_BLUE` | `2E75B6` | KPI label backgrounds |
| `C_LIGHT_BLUE` / `C_BLUE_TINT` | `BDD7EE` / `EBF2FF` | KPI value backgrounds |
| `C_NAVY_COL` | `4A7AB5` | Mapped manifest column headers (navy) |
| `C_UNIT_RETAIL_BG` | `BFDBFE` | unit_retail column background (deeper blue) |
| `C_PURPLE` | `6B21A8` | Tool-computed values (font color) |
| `C_PUR_RO` | `EDD9FF` | Tool-computed read-only background |
| `C_PUR_ED` | `D8B4FE` | Tool-computed editable (Est. Resale Value) |
| `C_AMBER_HDR` | `92400E` | Bid planning headers and financial column font |
| `C_AMBER_CELL` | `FEF3C7` | Amber financial column backgrounds |
| `C_YELLOW` | `FFFDE7` | Editable settings cells (Dashboard yellow inputs) |
| `C_WHITE` | `FFFFFF` | Default row background / My Price column / Qty column |
| `C_GREY_BG` | `F2F2F2` | Alternating row background (even rows) |
| `C_RATING_HIGH_BG` | `DCFCE7` | High value rating background |
| `C_RATING_HIGH_TXT` | `166534` | High value rating text |
| `C_RATING_MID_BG` | `FEF9C3` | Medium value rating background |
| `C_RATING_MID_TXT` | `854D0E` | Medium value rating text |
| `C_RATING_LOW_BG` | `FEE2E2` | Low value rating background |
| `C_RATING_LOW_TXT` | `9C0006` | Low value rating text |

### eBay Comps Sheet Colors (defined in `ebay_comps_sheet.py`)

| Constant | Hex | Used For |
|----------|-----|---------|
| `_TEAL_HDR` | `0F6E56` | Group header row background (bold teal) |
| `_TEAL_COL` | `1D9E75` | Column header row background (mid teal) |
| `_TEAL_ROW` | `E1F5EE` | Alternating data row background (light teal) |
| `_TEAL_TXT` | `FFFFFF` | White text on teal header rows |
| `_TEAL_LINK` | `0F6E56` | "View →" hyperlink text color |

### eBay Teal in Inventory (defined in `styles.py`)

| Constant | Hex | Used For |
|----------|-----|---------|
| `C_TEAL_FONT` | `0F6E56` | eBay column headers font color |
| `C_TEAL_BG` | `C6EAE0` | eBay Sold Median column background (deeper teal) |

---

## Color Semantics

| Color | Meaning |
|-------|---------|
| Navy | "This came from the manifest" |
| Purple | "The tool computed this" |
| Purple editable | "The tool computed this, but you can override it" |
| White (editable) | "You fill this in — My Price, Qty, Unit Retail" |
| Amber | "This is about your bid and financial planning" |
| Yellow | "Edit this setting — everything recalculates" |
| Teal | "This is eBay market data" |
| Green/Red | Alert only — Rating, Profitable?, comparison differences |

---

## Row 2 Subtitles (Inventory)

All tool-computed and eBay columns have a subtitle row explaining what the column contains.
Editable columns include ✏ suffix in subtitle.

| Column | Subtitle |
|--------|---------|
| Est. Resale Value / Unit | `(AI estimate — updates with My Price or Global %)` |
| My Price | `(your price overrides all) ✏ editable` |
| Source | `(price origin)` |
| % of Retail | `(estimate vs retail)` |
| Resale Value ($) | `(total est. revenue)` |
| eBay Sold Median ($) | `(reference only — eBay sold median)` |
| eBay Results | `(results after filtering)` |
| Qty | `(OriginalColName) ✏ editable` |
| Unit Retail ($) | `(OriginalColName) ✏ editable` |

Additional subtitles shown for all passthrough/extra columns using the original manifest column name, e.g. `(Functionality)`, `(Model)`.

---

## Background Color by Column Type

| Column Type | Header BG | Data BG |
|-------------|-----------|---------|
| Mapped manifest columns | Navy `4A7AB5` | White / grey alternating |
| Passthrough (unmapped) columns | Navy `4A7AB5` | White / grey alternating |
| unit_retail | Navy `4A7AB5` | Deeper blue `BFDBFE` |
| ebay_median | Teal font `0F6E56` | Deeper teal `C6EAE0` |
| est_price | Purple `6B21A8` | Purple `D8B4FE` |
| My Price | Purple `6B21A8` | White `FFFFFF` (input area) |
| Qty | Navy `4A7AB5` | White `FFFFFF` (input area) |
| Amber financial | Amber `92400E` | Amber `FEF3C7` |