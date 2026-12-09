---
"title": "FMP dividend frequency changes: separate cash history from run rate"
"h1": "FMP dividend frequency changes: separate cash history from run rate"
"description": "Use MSC Income Fund’s quarterly-to-monthly transition to
  reconcile paid dividends without applying stale cadence or annualizing
  supplemental cash."
"summary": "FMP changed when dividend frequency reflects a faster payout
  schedule. Retain dated regular and supplemental cash events separately from a
  regular-dividend run rate."
"order": 36
"updatedAt": "2026-12-09"
"tags":
  - "practical-case"
  - "fmp"
  - "dividends"
"caseStudy":
  "slug": "fmp-dividend-frequency-schedule-change"
  "problemId": "fmp-dividend-frequency-schedule-change"
  "titleParts":
    "api": "FMP"
    "problem": "dividend frequency changes"
    "solution": "separate cash history from run rate"
  "linkLabel": "FMP dividend frequency: quarterly to monthly without losing cash events"
  "providers":
    - "financial-modeling-prep"
  "searchIntent":
    "primary":
      "term": "FMP dividend frequency quarterly to monthly"
      "sourcePhrase": "quarterly to monthly"
      "evidenceIds":
        - "cadence"
    "related":
      - "term": "FMP Stable Dividends Company frequency field"
        "sourcePhrase": "frequency label"
        "evidenceIds":
          - "cadence"
      - "term": "MSIF change from quarterly to monthly dividends"
        "sourcePhrase": "Transition from Quarterly to Monthly"
        "evidenceIds":
          - "transition"
      - "term": "regular and supplemental dividend same payment date"
        "sourcePhrase": "Supplemental Dividend"
        "evidenceIds":
          - "may"
    "status": "keyword-candidate"
  "evidence":
    - "id": "request"
      "kind": "code"
      "url": "https://site.financialmodelingprep.com/developer/docs/stable/dividends-\
        company"
      "checkedAt": "2026-12-09"
      "snapshot": "case-studies/evidence/fmp-dividend-frequency-schedule-change-reque\
        st.txt"
      "sha256": "f5f32eb056e1879242d86e5995e0dc22242d87c6fbea6ce9517749f62017cdf7"
      "excerpt": "https://financialmodelingprep.com/stable/dividends?symbol=AAPL"
    - "id": "cadence"
      "kind": "documentation"
      "url": "https://site.financialmodelingprep.com/developer/docs/changelog"
      "checkedAt": "2026-12-09"
      "snapshot": "case-studies/evidence/fmp-dividend-frequency-schedule-change-caden\
        ce.txt"
      "sha256": "b99d716f47057301cb8c1589fc1eb0e511ae339113b6d573491fb682357ba0a0"
      "excerpt": "The frequency label on dividend records is now more accurate when a
        company moves to a more frequent payout schedule, such as from quarterly
        to monthly."
    - "id": "may"
      "kind": "documentation"
      "url": "https://www.sec.gov/Archives/edgar/data/1535778/000153577826000020/msif\
        -2026225xdividendpress.htm"
      "checkedAt": "2026-12-09"
      "snapshot": "case-studies/evidence/fmp-dividend-frequency-schedule-change-may.txt"
      "sha256": "bde731d1191148dfc3d6a81f75b917aa3bfc876f85ea3aabe5cbb45f50db8c97"
      "excerpt": "Regular Quarterly Dividend of $0.35 Per Share and Supplemental
        Dividend of $0.01 Per"
    - "id": "transition"
      "kind": "documentation"
      "url": "https://www.sec.gov/Archives/edgar/data/1535778/000153577826000039/msif\
        -202657xdividendpressr.htm"
      "checkedAt": "2026-12-09"
      "snapshot": "case-studies/evidence/fmp-dividend-frequency-schedule-change-trans\
        ition.txt"
      "sha256": "5a1b8d70f58b203ed09c4bd24ee5ab80647128a5bf887a269dd7025a54b1ebdb"
      "excerpt": "MSC Income Fund Announces Transition from Quarterly to Monthly"
    - "id": "paid"
      "kind": "documentation"
      "url": "https://www.sec.gov/Archives/edgar/data/1535778/000153577826000109/R14.\
        htm"
      "checkedAt": "2026-12-09"
      "snapshot": "case-studies/evidence/fmp-dividend-frequency-schedule-change-paid.txt"
      "sha256": "aa03a11293ed5409fd820f1c8196e4f51ad6b57f1f6dc94c11eb49fb3282f525"
      "excerpt": "Total dividends per share $ 0.36"
  "technicalDetails":
    - "kind": "field"
      "value": "frequency"
      "evidenceId": "cadence"
  "verification":
    "level": "source-review"
    "note": "Source review on 2026-12-09: FMP documents the label change, and issuer
      filings substantiate the dates and amounts. Offline arithmetic is not an
      FMP API response or GetBeta runtime test."
    "evidenceIds":
      - "request"
      - "cadence"
      - "may"
      - "transition"
      - "paid"
  "review":
    "author": "차도녀 gpt may"
    "authorType": "Person"
    "checkedAt": "2026-12-09"
    "titleMatchesBody": true
    "distinctProblem": "This case separates a cadence change from paid-event
      identity and regular income estimates, rather than diagnosing a delayed
      feed or missing currency."
    "noInventedResults": true
---

## Symptoms

A successful dividend request can still produce the wrong estimate. [MSC Income Fund (NYSE: MSIF)](https://www.sec.gov/Archives/edgar/data/1535778/000153577826000039/msif-202657xdividendpressr.htm) moved from quarterly to monthly regular payments in July 2026. Its first monthly payment on July 9 was USD 0.11 per share. Multiplying that by a stale quarterly factor gives USD 0.44 per year instead of USD 1.32 on a monthly basis. Neither amount is a prediction of future payments.

## Cause

[FMP’s December 5 changelog](https://site.financialmodelingprep.com/developer/docs/changelog) says `frequency` starts reflecting a move to a faster schedule on the first payment under the new cadence. Caching one frequency indefinitely per symbol can miss the change. Payment date alone is not a unique key either: the [May 1 issuer example](https://www.sec.gov/Archives/edgar/data/1535778/000153577826000020/msif-2026225xdividendpress.htm) includes USD 0.35 regular plus USD 0.01 supplemental on that same date.

## Safe resolution

Use [Stable Dividends Company](https://site.financialmodelingprep.com/developer/docs/stable/dividends-company) (`GET /stable/dividends?symbol=…`). Preserve regular and supplemental events with their dates and source evidence. Use a stable event identifier when available; otherwise reconcile against source-backed event attributes instead of a mutable `frequency` label or payment date alone. Apply the cadence effective for the regular event to a regular-only run rate. Do not annualize supplemental distributions or guess cadence from a short gap between events.

```python
from decimal import Decimal

paid = [
    ("2026-05-01", "regular", Decimal("0.35")),
    ("2026-05-01", "supplemental", Decimal("0.01")),
    ("2026-07-09", "regular", Decimal("0.11")),
    ("2026-08-10", "regular", Decimal("0.11")),
    ("2026-09-09", "regular", Decimal("0.11")),
    ("2026-09-23", "supplemental", Decimal("0.03")),
]

def gross_paid_in(month):
    return sum((dps for day, _, dps in paid if day[:7] == month), Decimal("0"))

def illustrative_annual_rate(regular_dps, regular_cadence):
    periods = {"quarterly": 4, "monthly": 12}.get(regular_cadence)
    return None if regular_dps is None or periods is None else regular_dps * periods
```

## Verification

Source review on 2026-12-09: FMP documents the label change, and issuer filings substantiate the dates and amounts. Offline arithmetic is not an FMP API response or GetBeta runtime test.

For one share eligible for each listed payment, May totals USD 0.36 and September USD 0.14, including the supplemental events. The [Q3 Form 10-Q](https://www.sec.gov/Archives/edgar/data/1535778/000153577826000109/R14.htm) reports USD 0.33 regular and USD 0.03 supplemental paid per share. A same-date deduplication would lose one May event; a forecast based on the July amount and stale quarterly cadence would return USD 0.44 instead of USD 1.32. Both checks are independent of any account posting.

## Limitations

[FMP Basic](https://site.financialmodelingprep.com/pricing-plans) limits symbols and returns up to five rows per call for this endpoint. We did not verify that MSIF is available on Basic or inspect any before/after FMP payload. Treat the issuer example as a reference, not a guarantee of coverage, event typing, or present GetBeta behavior.
