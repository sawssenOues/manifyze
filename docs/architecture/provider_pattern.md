# Provider Pattern

## Why It Exists

The tool makes four types of external API calls: vision (image reading), mapping (column names), pricing (classify + price), and eBay title filtering. Without abstraction, each would hardcode a specific API. With the provider pattern: one file per provider, one line in `.env` to switch.

---

## Abstract Base Classes (`providers/base.py`)

```python
class VisionProvider(ABC):
    def read_image(self, image_path: str) -> dict:
        # Returns {"columns": [...], "rows": [[...], ...]}

class MappingProvider(ABC):
    def map_columns(self, columns: list[str],
                    sample_rows: list,
                    hint: str = "") -> dict:
        # Returns {"Original Col": "internal_field", ...}
        # hint: platform-specific context

    def analyze_columns(self, columns: list[str]) -> list[str]:
        # Returns list of columns useful for pricing

    def reformulate_description(self, raw_text: str) -> str:
        # Cleans pallet_description.txt content

class PricingProvider(ABC):
    def classify_items(self, items: list[dict]) -> dict[str, dict]:
        # Returns {item_id: {condition, category, brand, ebay_query}}

    def price_items(self, items: list[dict]) -> dict[str, float]:
        # Returns {item_id: price} for MAJOR/KNOWN items only

    @property
    def ebay_filter_batch_size(self) -> int:
        # Max items per filter_ebay_titles() call — override per provider
        return 20  # safe default

    def filter_ebay_titles(self, batches: list[dict]) -> dict[str, list[int]]:
        # Non-abstract — raises NotImplementedError if provider doesn't support it
        # Only OpenAIProvider overrides this (Groq not supported)
        # Returns {item_id: [indices to KEEP]}

class MarketDataProvider(ABC):
    def get_sold_prices(self,
                        query: str,
                        marketplace: str = "US",
                        max_results: int = 20) -> list[float]:
        # Returns list of eBay sold prices for the query
        # Empty list if no results or API error — never raises
        # marketplace: "US" | "UK" (AU excluded — proxy geo-leak bug)
```

**Note:** `filter_ebay_titles()` is on `PricingProvider` (not a separate ABC) for pragmatic reasons. This is known architectural debt — a separate `EbayFilterProvider` ABC would be cleaner. Deferred to Stage 2.

---

## Current Implementations

### OpenAIProvider (`providers/openai_provider.py`)

Implements: `MappingProvider` + `PricingProvider` (NOT VisionProvider)

- Model: `gpt-4o-mini` (reads `OPENAI_MODEL` from .env)
- `response_format: {"type": "json_object"}` — guaranteed valid JSON
- 500 RPM — no sleep/cooldown needed
- Batch size: 40 items (classification), 20 items (eBay filter)
- `ebay_filter_batch_size = 20`
- Uses `urllib.request` — no openai SDK dependency
- Retry on 429 with exponential backoff
- Raises `RuntimeError` immediately on 401/403

### GroqProvider (`providers/groq_provider.py`)

Implements: `VisionProvider` + `MappingProvider` + `PricingProvider`

- Currently used for: **vision only** (`VISION_PROVIDER=groq`)
- Rate limiter: sleep 1.5s after each call, 30s cooldown every 20 calls
- Does NOT implement `filter_ebay_titles()` — raises `NotImplementedError`
- Use `API_PROVIDER=openai` for `ai+ebay` mode (Groq cannot filter eBay titles)

### EbayProvider (`providers/ebay_provider.py`)

Implements: `MarketDataProvider`

- Actor: `caffein.dev~ebay-sold-listings` on Apify (`oTtB3VgfuE9GtxQt2`)
- Raises `EbayRateLimitError` on HTTP 429 — retryable (30s sleep + one retry)
- Raises `EbayFetchError` on other HTTP errors — non-retryable
- `_call_apify()` — blocking HTTP call, no polling
- Config: `APIFY_API_KEY`, `EBAY_RESULTS_PER_QUERY=25`, `EBAY_DAYS_TO_SCRAPE=90`

---

## Adding a New Provider

1. Create `providers/newprovider.py`:

```python
from .base import MappingProvider, PricingProvider

class NewProvider(MappingProvider, PricingProvider):
    def __init__(self):
        api_key = os.environ.get("NEWPROVIDER_API_KEY")
        if not api_key:
            raise EnvironmentError("NEWPROVIDER_API_KEY not set")

    def map_columns(self, columns, sample_rows, hint=""):
        ...

    def classify_items(self, items):
        ...

    def price_items(self, items):
        ...

    # Optional: override if provider supports eBay title filtering
    @property
    def ebay_filter_batch_size(self) -> int:
        return 20

    def filter_ebay_titles(self, batches):
        ...
```

2. Register in `providers/__init__.py`:

```python
elif name == "newprovider":
    from .newprovider import NewProvider
    return NewProvider()
```

3. Update `.env`:

```
API_PROVIDER=newprovider
NEWPROVIDER_API_KEY=...
```

**Zero changes** to parsers, pricing logic, Excel exporter, or any other file.

---

## Prompts Live in `pricing/support/prompts.py`

All business logic prompts (`CLASSIFY_SYSTEM`, `PRICING_SYSTEM`, `MAPPING_SYSTEM`, etc.) live in `pricing/support/prompts.py`, NOT in provider files. Provider files contain only API call mechanics.

Switching provider = new provider file only. Zero prompt changes needed.

_Known architectural debt: providers currently import from `pricing/support/prompts.py` directly. The correct design is for pipelines to pass prompt strings as arguments to provider methods, making providers completely independent of the pricing layer. Deferred to Stage 2._