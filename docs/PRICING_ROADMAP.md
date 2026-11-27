Pricing Model Roadmap — Liquidation Manifest Analyzer
Last updated: July 2026
________________________________________
What This System Does
Takes a liquidation manifest (Excel, PDF, CSV, image) → estimates what each item sells for secondhand on eBay → gives the reseller a maximum safe bid before the auction closes.
Handles 100% of items including generics, discontinued products, and items with no eBay listings. Real eBay sold data used where available (ai+ebay mode). AI classification and Python matrix cover everything else.
________________________________________
Core Principles
1. Provider pattern for everything external eBay API, AI provider, vision — all behind abstract interfaces. Swap source = one file + one .env line. Zero changes to pricing logic.
Two separate provider roles:
•	API_PROVIDER → mapping + classification + pricing (currently OpenAI GPT-4o-mini)
•	VISION_PROVIDER → image reading (currently Groq Llama 4 Scout, free)
2. Zero I/O in core/pricing.py Pure functions only. All external calls at the edges.
3. Classification is separate from pricing The matrix exists independently of any API. If all APIs fail the matrix still produces prices.
4. 100% completion or no report Every item must reach a final price through a legitimate path. No fallbacks, no silent substitutions, no partial reports. If the system cannot price every item → hard stop, clear error, no report.
5. Classification failure = hard stop Full failure or partial failure — both are hard stops. Partial classification is worse than no report because there is no way to tell the client which prices are real and which are defaults.
6. Two-level retry for completeness
•	Level 1 — inside the provider (provider-specific): handles truncation, rate limits, network hiccups
•	Level 2 — inside orchestration (provider-agnostic): after provider returns, checks completeness. Missing or invalid → retry up to 3 rounds → still not 100% → hard stop
7. Conservative bias
•	Unknown brand → KNOWN (not GENERIC) — KNOWN is safer default
•	UNKNOWN condition → simple average of all 4 known conditions
•	When ranges overlap → use lower third for GENERIC items
8. Price never exceeds retail With one exception: when eBay data confirms retail is understated, eBay median becomes the anchor instead of retail.
9. Price cache stores only results worth reusing
Source	Cache?	Reason
ai	✅	AI result, worth short-term reuse (3-day TTL)
calc	❌	Pure Python — recalculate instantly
cached	—	Already from cache
10. eBay cache is the long-term moat Both ebay_cache and ebay_listing_cache are permanent append-only tables. No TTL deletion ever. Re-fetch decision based on newest row age (90 days). All listing data (kept and dropped by AI filter) preserved forever as price trend dataset. Over time: multiple rows per cache_key with different fetch_dates = price history.
11. All prices labeled transparently price_source on every item. Always know exactly how the price was derived:
•	"ai" — AI picked price within Python matrix bounds (MAJOR/KNOWN)
•	"calc" — Python matrix only, no AI (UNKNOWN condition or GENERIC brand)
•	"cached" — returned from pricing_cache.db
12. Simulation removed entirely PRICING_PROVIDER=simulation raises EnvironmentError on startup. provider=None raises EnvironmentError.
13. Prompts live in pricing/support/prompts.py — not in providers All business logic prompts (classify, price, vision, mapping, analyze, reformulate) live in pricing/support/prompts.py. Switching API provider = new provider file only. Zero prompt changes.
Known architectural debt: providers currently import from pricing/support/prompts.py directly. Correct design is for pipelines to pass prompt strings to providers as arguments. Deferred to Stage 2.
14. Condition grouping before classification Items grouped by raw manifest condition field value before sending to AI. Each group classified in separate batches. Prevents minority conditions (OPEN_BOX, NEW) from being drowned by majority (RETURNS) in large batches.
15. Send everything visible in Inventory to classifier and pricer Concept: send everything shown in Inventory to the model, exclude only pipeline noise. No hardcoded field lists — dynamic exclude approach via _CLASSIFY_EXCLUDE and _PRICING_EXCLUDE. New ManifestRow fields flow automatically to both prompts.
_CLASSIFY_EXCLUDE: id, ext_retail, lot_id, _cls, _ebay_selected, floor, ceiling → unit_retail kept — price tier helps brand/category judgment
_PRICING_EXCLUDE: id, unit_retail, ext_retail, lot_id, _cls, _ebay_selected, floor, ceiling → unit_retail excluded — already in header as retail
Exception: pricer_exclude strips price-contaminating columns (auction prices, wholesale costs).
16. No hints — condition from data only Condition determined from:
1.	Manifest condition field
2.	Condition keywords in any manifest field
3.	Client description (pallet_description.txt)
4.	Platform context When none exist → UNKNOWN. No guessing from qty or retail price.
17. Clean layer boundaries (SOLID)
•	pricing/ never imports from parsers/
•	Platform-specific data passed as parameters
•	Platform knowledge lives in platform_profiles.py only
•	pipeline/classifier.py receives platform_context as string
•	Exporters stay pure — no SQLite access, data flows through report object
18. Manifest data accepted as-is The tool does not correct client category errors. Brand tier inferred independently of manifest category.
19. Collision-safe cache keys Cache key includes raw manifest condition: _content_key(description, brand, condition). Prevents two identical items (same description + brand) with different conditions from overwriting each other in the cache. UPC will be added in Stage 2.
20. Surrogate item identity item_id (UUID4) assigned once per ManifestRow after merge. Never derived from content. Separate from _content_key (cross-run cache reuse) — two different concerns. Used for exact per-line DB traceability in Stage 2.
________________________________________
Storage Architecture
Five files, each with one clear responsibility:
ai_mapping_cache.db     ← column name → internal field (permanent, no TTL)
pricing_cache.db        ← classifications (permanent) + prices (3-day TTL)
                           + ebay_raw_staging (ephemeral, crash recovery)
ebay_cache.db           ← ebay_cache (permanent append-only, 90-day refetch window)
                           + ebay_listing_cache (permanent append-only, never deleted)
columns_cache.db        ← manifest column relevance cache (permanent, no TTL)
pricing_log.db          ← [PLANNED] every item ever priced (permanent)
ebay_cache table: One row per fetch per query — append only. Re-fetch decision: SELECT newest row → if older than 90 days, re-fetch.
ebay_listing_cache table: One row per listing per fetch — append only. Stores: title, price, seller_score, seller_positive, condition, condition_id, url, kept_by_ai. url field = direct link to actual eBay sold listing (used in eBay Comps sheet). Long-term calibration moat — accumulates real market data forever.
ebay_raw_staging table (inside pricing_cache.db): Ephemeral crash recovery. run_id = hash(manifest_path + config + date). Rows survive crashes, deleted after AI filter completes. cleanup_stale() removes rows older than 2 hours on every run start.
________________________________________
The Three Classification Dimensions
CONDITION — 5 tiers:
•	NEW — factory sealed, overstock, shelf pull. Must be explicitly stated.
•	OPEN_BOX — opened but unused, like new, grade A, fully functional.
•	RETURNS — customer returns, used, untested, ungraded.
•	DAMAGED — broken, defective, salvage, parts only.
•	UNKNOWN — no condition info anywhere.
CATEGORY — 8 tiers: ELECTRONICS | APPAREL | HOME | TOYS | HEALTH | SPORTS | MEDIA | MIXED RULE: manifest category starting with "Electronics ->" = ALWAYS ELECTRONICS
BRAND — 3 tiers:
•	MAJOR — buyers seek this brand by name and pay premium. Default → KNOWN if uncertain.
•	KNOWN — real brand with genuine market identity. Default. Most liquidation items.
•	GENERIC — buyers search product type not brand. Only when confident adds zero buyer value.
________________________________________
Full Pricing Pipeline
Step 1 — Column Mapping Two-stage normalization:
1.	Platform detection on original columns
2.	Drop 100% empty columns
3.	Apply platform blocklist + hardcoded mapping
4.	AI mapper for remaining unmapped columns
5.	rescue_by_value() — Pass A (correction) + Pass B (promotion) Result cached permanently in ai_mapping_cache.db.
Step 2 — Pre-Classification No hints. Platform context injected if platform detected. Client description reformulated and injected if provided.
Step 3 — Condition-Based Grouping Items grouped by raw manifest condition field value BEFORE classification.
Step 4 — Item Payload Building All fields included. Two exclusion mechanisms:
•	pricer_exclude — strips price-contaminating columns from AI pricer only
•	value_blocklist — strips specific placeholder values from specific fields
Step 5 — AI Classification GPT-4o-mini (temperature=0, deterministic). Two-level retry until 100% valid results. Hard stop if not achieved. Dynamic max_tokens = min(batch*60+300, 4096).
Step 6 — Condition Resolution for UNKNOWN price = (NEW + OPEN_BOX + RETURNS + DAMAGED) / 4 — simple equal-weight average. Source: calc.
Step 7 — Python Matrix 120-cell matrix from 3 tables: _BASE × _CAT_ADJ × _BRAND_ADJ.
Step 8 — Price Routing
UNKNOWN condition  → condition_resolver → calc
GENERIC brand      → apply_price lower third → calc
MAJOR / KNOWN      → GPT-4o-mini within Python bounds → ai
Any item           → _content_key(description, brand, condition) cache check first
Dynamic max_tokens = min(batch*25+200, 4096). Slim items before batch — strip _cls, _ebay_selected only. char_budget=8000 is sole batch size control (no max_batch cap).
Step 9 — eBay Market Data (ai+ebay mode only)
Selection strategies:
•	Strategy A: EBAY_TOP_N — top N most expensive items by retail
•	Strategy B: EBAY_MIN_RETAIL — all items above retail threshold
Per selected item:
1.	Check ebay_cache — if fresh (within 90 days), use cached median + load comps from ebay_listing_cache
2.	Check ebay_raw_staging — if crash recovery, resume from staged data
3.	Fetch from Apify (caffein.dev actor, count=25, daysToScrape=90, sortOrder=endedRecently)
4.	Filter isBestOfferAccepted=true listings (asking price not accepted price)
5.	Stage results immediately after fetch (crash recovery)
6.	Chunked AI title filter — GPT-4o-mini, 3 criteria (product match, seller trust, price validity), batch=20
7.	IQR outlier removal (strip top/bottom 15%), compute median of cleaned results
8.	Write to ebay_cache (append) + ebay_listing_cache (append, with url field)
9.	Clean staging rows
eBay result is reference only — attached as ebay_median. Does not override AI price. Divergence >30% flagged with directional comment in Excel.
________________________________________
Batch Architecture (Updated)
char_budget=8000 — sole batch size control. max_batch removed. Each batch fills up to 8000 chars with complete items. No item ever split. New fields in ManifestRow automatically adjust batch sizes.
Dynamic max_tokens:
•	Classification: min(len(batch) * 60 + 300, 4096)
•	Classification retry: min(len(missing) * 60 + 300, 4096)
•	Pricing: min(len(batch) * 25 + 200, 4096)
Slim items for pricing: Only _cls and _ebay_selected stripped before batching. Everything else (all manifest fields, passthrough columns) passes through to prompt.
________________________________________
eBay Pipeline Design Decisions
Decision	Choice	Reason
Actor	caffein.dev/Apify	Same developer as SoldComps, cheaper, better output fields
Sort order	endedRecently	Freshest sales within window
Days to scrape	90	Wider window improves sample for slow-moving items
Count	25	Buffers against BO filter + AI filter removing some results
isBestOfferAccepted	Excluded client-side	Apify has no excludeBestOffer param; asking price ≠ accepted price
Price field	totalPrice	Includes shipping; avoids currency-matching edge case
AI filter model	GPT-4o-mini	Better instruction following for 3-criteria evaluation
Batch size	20 items per call	~500 titles per call within token limits
Rate limit handling	30s sleep + one retry	Transient — worth one retry before marking as no data
Empty results	No caching (deferred)	Currently re-fetches every run
Marketplace	ebay.com + ebay.co.uk	AU excluded — proxy geo-leak bug
________________________________________
Provider Architecture
Current: OpenAI GPT-4o-mini (classification + pricing + eBay title filter)
•	Cost: ~$0.001-0.035 per manifest depending on size
•	Deterministic at temperature=0
•	500 RPM — no aggressive throttling needed
•	response_format: json_object — clean JSON
•	char_budget=8000, no max_batch cap
•	Dynamic max_tokens per call
Current: Groq Llama 4 Scout (vision only, free)
Current: Apify caffein.dev (eBay market data)
•	oTtB3VgfuE9GtxQt2 actor
•	Cost: ~$0.004 per result (~$0.10 per 25-result fetch)
________________________________________
Build Status
Block 1 — Foundation ✅ COMPLETE
•	pricing/logic/matrix.py — category multiplier architecture, 120 cells
•	pricing/logic/condition_resolver.py — UNKNOWN simple average
•	Simulation removed entirely
Block 2 — Classification ✅ COMPLETE
•	pricing/pipeline/classifier.py — condition grouping, classify, Level 2 retry
•	pricing/data/pricing_cache.py — unified cache (classifications + prices) 
o	_content_key includes condition — collision-safe
o	generate_item_id() → UUID4 for Stage 2
•	pricing/support/prompts.py — all prompts extracted, provider-agnostic 
o	_CLASSIFY_EXCLUDE, _PRICING_EXCLUDE separate sets
o	_build_item_entry() shared builder — dynamic, no hardcoded field lists
•	providers/openai_provider.py — GPT-4o-mini, json_object mode 
o	char_budget=8000, no max_batch
o	Dynamic max_tokens
o	Slim items (pipeline fields only stripped)
•	core/models.py — ManifestRow.item_id UUID4 added
•	Column mapping with two-stage normalization
•	Platform profiles: B-Stock, Via Trading
Block 3 — eBay Market Data ✅ COMPLETE
•	Full eBay pipeline with crash recovery, AI filter, comps sheet
•	eBay Comps sheet with teal group headers, clickable View → links
•	Divergence detection >30%
Reporting Updates ✅ COMPLETE
•	My Price column added to Inventory (3-priority formula)
•	Terminology updated (Ceiling Bid, Est. Resale Value, Resale Value)
•	Glossary restructured (YOUR MANIFEST DATA, TOOL ESTIMATES, eBay SOLD DATA sections)
•	Disclaimer added to Glossary
•	Passthrough columns now navy (was grey)
•	Color updates: unit_retail deeper blue, ebay_median deeper teal
Block 4 — Reporting Additions (DEFERRED)
•	Category diversity score → Dashboard
•	MSRP flags → Inventory (INFLATED_MSRP / RETAIL_UNDERSTATED)
Block 5 — Storage (DEFERRED)
•	pricing_log.db — every item ever priced, permanent
________________________________________
Known Limitations (Accepted)
Via Trading GENERIC:40-60% — TL items + abbreviated descriptions.
GPT-4o-mini non-determinism on ambiguous items — temperature=0 but some items with weak signals may vary. Explicit brands always stable.
Empty results not cached — zero-result items re-fetch from Apify every run. Empty result caching with 7-day TTL is deferred.
Sheet protection removed — openpyxl not compatible with Excel on Windows. Stage 2 will use XML manipulation.
Cache hits on comps use most recent fetch_date group — get_listing_history() returns newest-first. If a re-fetch produced different kept listings, the most recent group is used.
________________________________________
Deferred Items (Noted for Future)
•	Empty result caching — zero-result items with 7-day TTL
•	Multi-chunk AI filter test — needs EBAY_TOP_N > 20 manifest
•	Fallback retry with longer daysToScrape for zero-result items
•	Providers importing prompts directly — architectural debt, fix in Stage 2
•	EbayFilterProvider ABC — filter_ebay_titles on wrong ABC
•	pricing_log.db — organic calibration dataset accumulation
•	Matrix calibration from real eBay data (needs 10+ rows per cell)
•	MSRP flags (INFLATED_MSRP / RETAIL_UNDERSTATED)
•	Category diversity score on Dashboard
•	Async eBay pipeline (Stage 2 — Celery + PostgreSQL)
•	Sheet protection via XML manipulation
•	UUID4 full DB implementation (generate_item_id() ready, schema not built)
•	UPC in content_key (deferred until reliably present across manifests)
________________________________________
Future Roadmap
Phase 2 (500-2,000 data points):
•	Cell-by-cell matrix calibration from ebay_listing_cache
•	MSRP flags surfaced in reports
•	Brand value scoring from eBay performance data
•	ASIN-based classification bypass
•	Sell-through rate and velocity
Phase 3 (2,000+ data points, 70+ calibrated cells):
•	XGBoost trained on pricing log
•	Coverage map auto-calibration
•	Turnover time estimates
•	Seasonal demand flags
Stage 2 (web app):
•	PostgreSQL replaces SQLite (concurrent users)
•	Celery job queue for async eBay pipeline
•	Client manual price corrections as data source
•	Platform profiles expanded as new platforms encountered
•	Full UUID4 item_id DB schema (generate_item_id() already in place)
Stage 3 (credits-based SaaS):
•	Credits system ($1/manifest → $79/month tiers)
•	Manifest history
•	API access
•	Price trend analytics from accumulated ebay_listing_cache data
________________________________________
Unit Economics (Stage 1 Reference)
Per manifest (EBAY_TOP_N=3):
•	Apify: 3 fetches × 25 results × $0.004 = ~$0.30
•	OpenAI classification: ~$0.01-0.02 per manifest
•	OpenAI eBay filter: ~$0.01 per filter call
•	Total variable cost: ~$0.35-0.50 per manifest
Per manifest (EBAY_TOP_N=10):
•	Apify: ~$1.00
•	OpenAI: ~$0.03
•	Total: ~$1.03-1.10 per manifest
Fiverr takes 20% of each order. Floor pricing:
•	Basic (AI only, top 3 eBay): minimum $8 to break even → price at $15-25
•	Standard (top 10 eBay): minimum $12 → price at $35-50
•	Premium (top 25-30 eBay): minimum $20 → price at $65-75

