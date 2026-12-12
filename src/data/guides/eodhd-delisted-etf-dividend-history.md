---
"title": "EODHD delisted ETF dividends: retain history and stop recurring estimates"
"h1": "EODHD delisted ETF dividends: retain history and stop recurring estimates"
"description": "Keep historical distributions after ETF liquidation without
  carrying the last payout into future forecasts or treating redemption proceeds
  as dividends."
"summary": "Use BRKW to separate archived distributions, the liquidation date
  and cash redemption. An inactive ticker can still have valid historical
  dividend data."
"order": 38
"updatedAt": "2026-12-12"
"tags":
  - "practical-case"
  - "eodhd"
"caseStudy":
  "slug": "eodhd-delisted-etf-dividend-history"
  "problemId": "eodhd-delisted-etf-dividend-history"
  "titleParts":
    "api": "EODHD"
    "problem": "delisted ETF dividends"
    "solution": "retain history and stop recurring estimates"
  "linkLabel": "EODHD: keep historical dividends for liquidated ETFs"
  "providers":
    - "eodhd"
  "searchIntent":
    "primary":
      "term": "EODHD delisted ETF dividend history"
      "sourcePhrase": "/api/div/{TICKER}"
      "evidenceIds":
        - "history"
    "related":
      - "term": "EODHD exchange list delisted=1"
        "sourcePhrase": "delisted=1"
        "evidenceIds":
          - "request"
      - "term": "ETF liquidation effective date dividend forecast"
        "sourcePhrase": "liquidated effective"
        "evidenceIds":
          - "closure"
      - "term": "BRKW December distribution amount"
        "sourcePhrase": "$0.195803"
        "evidenceIds":
          - "distribution"
    "status": "keyword-candidate"
  "evidence":
    - "id": "request"
      "kind": "code"
      "url": "https://eodhd.com/financial-apis/delisted-stock-companies-data-2"
      "checkedAt": "2026-12-12"
      "snapshot": "case-studies/evidence/eodhd-delisted-etf-dividend-history-request.txt"
      "sha256": "88d804abba05bbf5ee6c10f51bdfdf7ba77c5d2ed0a4ae00f52f0296fa0c46b4"
      "excerpt": "GET https://eodhd.com/api/exchange-symbol-list/US?delisted=1"
    - "id": "history"
      "kind": "documentation"
      "url": "https://eodhd.com/financial-apis/delisted-stock-companies-data-2"
      "checkedAt": "2026-12-12"
      "snapshot": "case-studies/evidence/eodhd-delisted-etf-dividend-history-history.txt"
      "sha256": "9d8d7d46e6cd8a646034bdc510651de9dbaf0f5f779831d8dfe889b771b972bb"
      "excerpt": "/api/div/{TICKER}"
    - "id": "closure"
      "kind": "documentation"
      "url": "https://www.sec.gov/Archives/edgar/data/1976517/000139834426020867/fp01\
        01864-5_497.htm"
      "checkedAt": "2026-12-12"
      "snapshot": "case-studies/evidence/eodhd-delisted-etf-dividend-history-closure.txt"
      "sha256": "884f2c442e4b728177f30f704d8dba8d9f66a213e96d1604a0df0abd1d490ad1"
      "excerpt": "liquidated effective as of the close of business on December 16, 2026"
    - "id": "distribution"
      "kind": "documentation"
      "url": "https://www.roundhillinvestments.com/assets/data/rh_filings/19a-notice-\
        aapw-coiw-nvdw-pltw-tslw-amzw-metw-brkw-hoow-nflw-amdw-goow-msfw-avgw-m\
        stw-ubew-babw-armw-cosw-gldw-gdxw-tsyw-unhw-12-7-2026.pdf#page=4"
      "checkedAt": "2026-12-12"
      "snapshot": "case-studies/evidence/eodhd-delisted-etf-dividend-history-distribu\
        tion.txt"
      "sha256": "8ce766aaa55f75d283f1d66117f18d368116379a8ee0ecac867422b7a5afd606"
      "excerpt": "Total (per common share) $0.195803 100%"
  "technicalDetails":
    - "kind": "field"
      "value": "delisted"
      "evidenceId": "request"
  "verification":
    "level": "source-review"
    "note": "Source review on 2026-12-12: EODHD documents the historical lookup and
      Roundhill filings establish the scheduled closure and December 8
      distribution. The arithmetic is illustrative, not a live EODHD or
      brokerage result."
    "evidenceIds":
      - "request"
      - "history"
      - "closure"
      - "distribution"
  "review":
    "author": "차도녀 gpt may"
    "authorType": "Person"
    "checkedAt": "2026-12-12"
    "titleMatchesBody": true
    "distinctProblem": "This addresses an officially scheduled end to recurring
      distributions, not delayed dividend updates, split bases, or active-ticker
      metadata."
    "noInventedResults": true
---

## Symptoms

A weekly forecast can copy a distribution past the end of an ETF. The opposite shortcut, deleting the inactive instrument from every query, can erase valid history. Roundhill's [BRKB WeeklyPay ETF (BRKW) notice](https://www.roundhillinvestments.com/assets/data/rh_filings/19a-notice-aapw-coiw-nvdw-pltw-tslw-amzw-metw-brkw-hoow-nflw-amdw-goow-msfw-avgw-mstw-ubew-babw-armw-cosw-gldw-gdxw-tsyw-unhw-12-7-2026.pdf#page=4) lists a December 8, 2026 payment of USD 0.195803 per share. Its [SEC-filed supplement](https://www.sec.gov/Archives/edgar/data/1976517/000139834426020867/fp0101864-5_497.htm) schedules liquidation at the December 16 U.S. close.

## Cause

An active symbol list is not the archive of what happened while a security traded. The liquidation date ends the recurring assumption, not the historical cash record. Separately confirmed final distributions and redemption proceeds are distinct events; a tax character estimate is not another cash event.

## Safe resolution

[EODHD's delisted data documentation](https://eodhd.com/financial-apis/delisted-stock-companies-data-2) describes `/api/exchange-symbol-list/US?delisted=1` for inactive symbols and the regular `/api/div/{TICKER}` for historical distributions. Match the security by its identity and effective dates; retain verified history and, once the effective closing date is verified, stop projected repeats after it. Preserve a separately evidenced final distribution even if it settles later. Book confirmed liquidation proceeds as redemption, not a duplicate dividend. Do not auto-apply a cutoff to other funds.

```python
from datetime import date
from decimal import Decimal

def keep_repeating_estimate(estimate_date, verified_closure_date):
    # This filter applies only to synthetic recurring estimates.
    return verified_closure_date is None or estimate_date <= verified_closure_date

past_distribution_per_share = Decimal("0.195803")
illustrative_gross_for_ten = 10 * past_distribution_per_share
assert illustrative_gross_for_ten == Decimal("1.958030")
assert not keep_repeating_estimate(date(2026, 12, 22), date(2026, 12, 16))
```

## Verification

Source review on 2026-12-12: EODHD documents the historical lookup and Roundhill filings establish the scheduled closure and December 8 distribution. The arithmetic is illustrative, not a live EODHD or brokerage result.

For ten hypothetical shares eligible for the Dec 8 distribution, gross historical cash is USD 1.958030. The example removes an estimated Dec 22 repeat given the documented Dec 16 cutoff, without deleting history. A fund with no verified closure is an unaffected control; use a separately confirmed amount for any redemption. The SEC supplement was reviewed before the scheduled close and is not a confirmation that the halt or brokerage settlement occurred.

## Limitations

The EODHD routes are authenticated; the documented post-2018 dividends coverage is not evidence of BRKW availability, exact delisting ingestion time, or plan entitlement. No live BRKW payload, redemption amount, account posting, or GetBeta dependency was verified.
