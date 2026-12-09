---
name: "EODHD"
provider: "EOD Historical Data"
category: "market-data"
status: "active"
officialDocs: "https://eodhd.com/financial-apis/api-for-historical-data-and-volumes"
homepage: "https://eodhd.com/"
baseUrl: "https://eodhd.com/api"
auth: "API token in the api_token query parameter"
versioning: "Endpoint-family paths; many core REST endpoints do not use a global version prefix."
resourceGroups: ["End-of-day history", "Fundamentals", "Splits and dividends", "Intraday and live", "News and calendars"]
pagination: "Endpoint-specific; time series use date ranges while list resources document their own paging fields."
errors: "HTTP status codes are used; the EOD documentation identifies 401 for an invalid API token."
webhooks: "No general webhook product was confirmed in the reviewed official documentation."
sdks: ["Python", "R", "Node.js", "PHP", "Java"]
summary: "A broad financial-data API covering end-of-day prices, fundamentals, corporate actions, intraday data, news, and more."
pricing: "Free trial tier plus paid personal and commercial plans; entitlements differ by dataset."
rateLimit: "Plan-based daily and per-minute limits."
formats: ["JSON", "CSV"]
protocols: ["REST", "WebSocket"]
bestFor:
  - "Global end-of-day history"
  - "Dividends and splits"
  - "A single vendor spanning several market datasets"
cautions:
  - "Personal plans are not a substitute for a commercial data license."
  - "Real-time coverage and exchange entitlements vary by plan."
  - "Dividend payment-date coverage is uneven: a September 2026 bulk pull of /api/div found paymentDate null in about 6,700 records across 2,792 symbols, with Korean listings most affected (reported to EODHD support). Treat payment-date fields as coverage-dependent, not guaranteed."
  - "Some dividend records pair an ex-date with an earlier payment date (observed September 2026, reported to support). Validate date ordering before building payment calendars."
  - "For ETFs, the EOD close's session basis — regular vs extended hours, primary vs consolidated — is not fully documented, and the isPrimary flag's meaning for a given listing is ambiguous (queried October 2026). Confirm methodology before comparing closes against issuer NAV."
verifiedAt: "2026-09-13"
sourceUrls:
  - "https://eodhd.com/financial-apis/api-for-historical-data-and-volumes"
  - "https://eodhd.com/pricing"
mutableFacts:
  - key: "base-url"
    label: "Base URL"
    value: "https://eodhd.com/api"
    sourceUrl: "https://eodhd.com/financial-apis/api-for-historical-data-and-volumes"
    verifiedAt: "2026-09-13"
  - key: "authentication"
    label: "Authentication"
    value: "API token in the api_token query parameter"
    sourceUrl: "https://eodhd.com/financial-apis/api-for-historical-data-and-volumes"
    verifiedAt: "2026-09-13"
  - key: "pricing"
    label: "Pricing"
    value: "Free trial tier plus paid personal and commercial plans with dataset-specific entitlements"
    sourceUrl: "https://eodhd.com/pricing"
    verifiedAt: "2026-09-13"
  - key: "rate-limits"
    label: "Rate limits"
    value: "The free EOD allowance is 20 calls per day; paid limits depend on plan"
    sourceUrl: "https://eodhd.com/financial-apis/api-for-historical-data-and-volumes"
    verifiedAt: "2026-09-13"
  - label: "Free allowance"
    value: "20 API calls per day with a one-year EOD history window"
    sourceUrl: "https://eodhd.com/pricing"
    verifiedAt: "2026-09-13"
  - label: "Paid entry point"
    value: "EOD Historical Data — All World is listed at USD 19.99/month on monthly billing"
    sourceUrl: "https://eodhd.com/pricing"
    verifiedAt: "2026-09-13"
tags: ["stocks", "etfs", "fundamentals", "dividends", "historical-data"]
---

## What it covers

EODHD exposes a family of market-data endpoints rather than one narrow feed. The EOD endpoint returns daily, weekly, or monthly OHLCV history; the wider catalog adds fundamentals, dividends, splits, intraday prices, calendars, exchange metadata, news, and selected real-time feeds.

## Request shape

```bash
curl "https://eodhd.com/api/eod/AAPL.US?api_token=<redacted>
```

The EOD endpoint defaults to CSV. Set `fmt=json` when a JSON response is easier to consume. Keep the token server-side even though query-string authentication is supported.

## Python example: keep both dividend amount bases

In [dividend-history JSON](https://eodhd.com/financial-apis/api-splits-dividends#dividends-history-api), `unadjustedValue` is the dividend per share in payout-period share units; `value` is split-adjusted. Use the former with eligible shares on the original basis. Keep the provider's `currency` as supplied; a listing's quote currency is not proof of payment currency.

```python
import httpx
from decimal import Decimal

BASE = "https://eodhd.com/api"

def decimal_or_none(value):
    return None if value is None or value == "" else Decimal(str(value))

def parse_dividend(row):
    return {
        "ex_date": row.get("date"),
        "payment_date": row.get("paymentDate"),
        "payout_period_dps": decimal_or_none(row.get("unadjustedValue")),
        "split_adjusted_dps": decimal_or_none(row.get("value")),
        "currency": row.get("currency") or None,
    }

def get_dividends(symbol: str, token: str) -> list[dict]:
    response = httpx.get(
        f"{BASE}/div/{symbol}",
        params={"api_token": token, "fmt": "json"},
        timeout=30,
    )
    response.raise_for_status()
    return [parse_dividend(row) for row in response.json()]
```

Missing amounts or dates stay unknown; zero is not missing. Do not substitute adjusted DPS for missing payout-period DPS or default a missing currency to USD. For example, a synthetic row with `currency: "GBP"` remains GBP.

[Apple's May 14, 2020 distribution](https://investor.apple.com/dividend-history/default.aspx) paid USD 0.82 per then-current share. The May 8 ex-date row in the vendor's published example pairs 0.82 with an adjusted 0.205 after the 4-for-1 split. Ten eligible original shares give USD 8.20 gross, not USD 2.05. On a consistently adjusted basis, 40 shares × USD 0.205 also gives USD 8.20. This is a gross entitlement example, not a broker posting after withholding or FX conversion.

Reviewed 2026-12-09 against the endpoint documentation and Apple's published record; no live API request. For missing events rather than amount basis, see the [EODHD dividend delay and cache guide](../../guides/eodhd-dividend-delay-cache-refresh/).

## Key endpoints

| Endpoint | Description |
|----------|-------------|
| `GET /api/eod/{symbol}` | End-of-day OHLCV |
| `GET /api/real-time/{symbol}` | Real-time quote |
| `GET /api/div/{symbol}` | Dividend history |
| `GET /api/splits/{symbol}` | Stock splits |
| `GET /api/fundamentals/{symbol}` | Fundamentals data |
| `GET /api/news` | Financial news |
| `GET /api/eod-bulk-last-day/{exchange}` | Bulk EOD for exchange |
| `GET /api/screener` | Stock screener |

## Decision notes

EODHD is a practical fit when a product wants broad market coverage from one integration. Before production use, match every required dataset to the actual plan and license; a personal subscription does not automatically grant redistribution rights.

Field-level spot checks are worth the effort: dividend date fields and close-price session definitions have shown gaps in practice, so validate the exact fields a product depends on against a second source before treating them as authoritative.

**Real-world data quality notes (observed September–October 2026):**
- Bulk dividend queries returned `paymentDate: null` for thousands of rows (Korean listings most affected)
- Some rows have payment dates earlier than ex-dates — validate chronology
- `isPrimary` flag meaning for a given listing is ambiguous — confirm methodology before comparing closes
