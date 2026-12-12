---
"title": "Alpaca Activity SSE missing net_amount: reconcile before posting cash"
"h1": "Alpaca Activity SSE missing net_amount: reconcile before posting cash"
"description": "Recover from missing Alpaca Broker Activity SSE amounts without
  turning unknown cash into zero or booking a replay twice."
"summary": "Treat an incomplete Broker activity as pending. Keep the SSE resume
  cursor separate from the activity key that prevents duplicate cash postings."
"order": 37
"updatedAt": "2026-12-12"
"tags":
  - "practical-case"
  - "alpaca"
"caseStudy":
  "slug": "alpaca-activity-sse-missing-net-amount"
  "problemId": "alpaca-activity-sse-missing-net-amount"
  "titleParts":
    "api": "Alpaca Activity SSE"
    "problem": "missing net_amount"
    "solution": "reconcile before posting cash"
  "linkLabel": "Alpaca Broker SSE: recover missing settlement amounts"
  "providers":
    - "alpaca"
  "searchIntent":
    "primary":
      "term": "Alpaca Activity SSE net_amount missing"
      "sourcePhrase": "missing net_amount"
      "evidenceIds":
        - "incident"
    "related":
      - "term": "Alpaca Broker Activity SSE endpoint"
        "sourcePhrase": "GET /v2beta1/events/activities"
        "evidenceIds":
          - "endpoint"
      - "term": "Alpaca ref_id deduplicate activity"
        "sourcePhrase": "ref_id"
        "evidenceIds":
          - "identity"
      - "term": "Alpaca SSE event_id resume cursor"
        "sourcePhrase": "event_id"
        "evidenceIds":
          - "cursor"
    "status": "keyword-candidate"
  "evidence":
    - "id": "endpoint"
      "kind": "code"
      "url": "https://docs.alpaca.markets/us/docs/activity-sse"
      "checkedAt": "2026-12-12"
      "snapshot": "case-studies/evidence/alpaca-activity-sse-missing-net-amount-endpo\
        int.txt"
      "sha256": "cf079910e8b770accf29f1398237150f2e1409889f494c20cae0c22af1029af9"
      "excerpt": "GET /v2beta1/events/activities"
    - "id": "identity"
      "kind": "documentation"
      "url": "https://docs.alpaca.markets/us/docs/activity-sse"
      "checkedAt": "2026-12-12"
      "snapshot": "case-studies/evidence/alpaca-activity-sse-missing-net-amount-ident\
        ity.txt"
      "sha256": "c191c4375272187b74cd8401dd58ac825fef3df329c981c6b6758c53751b537d"
      "excerpt": "Use `ref_id` as your deduplication key."
    - "id": "cursor"
      "kind": "documentation"
      "url": "https://docs.alpaca.markets/us/docs/activity-sse"
      "checkedAt": "2026-12-12"
      "snapshot": "case-studies/evidence/alpaca-activity-sse-missing-net-amount-cursor.txt"
      "sha256": "2dbe835b385821ef30fab7b3aa459c00a75c8d2981fc6ec49a3e0eac83418563"
      "excerpt": "last successfully processed `event_id`"
    - "id": "incident"
      "kind": "documentation"
      "url": "https://alpaca.statuspage.io/incidents/rdrx4t6p9qb9"
      "checkedAt": "2026-12-12"
      "snapshot": "case-studies/evidence/alpaca-activity-sse-missing-net-amount-incid\
        ent.txt"
      "sha256": "3bbfb5d56c03bfd1a261460d8b0b1bfba707869bef059e810f96f04a68794e9c"
      "excerpt": "Journals, fees, and cash deposits are missing net_amount."
    - "id": "backfill"
      "kind": "documentation"
      "url": "https://alpaca.statuspage.io/incidents/rdrx4t6p9qb9"
      "checkedAt": "2026-12-12"
      "snapshot": "case-studies/evidence/alpaca-activity-sse-missing-net-amount-backf\
        ill.txt"
      "sha256": "589a1200e2ec37734b4957d3f55868ba322f2866e7b9cedaf43b8e824adc7f48"
      "excerpt": "Backfill of events completed."
  "technicalDetails":
    - "kind": "field"
      "value": "net_amount"
      "evidenceId": "incident"
    - "kind": "field"
      "value": "ref_id"
      "evidenceId": "identity"
    - "kind": "field"
      "value": "event_id"
      "evidenceId": "cursor"
  "verification":
    "level": "source-review"
    "note": "Source review on 2026-12-12: Alpaca confirms missing amounts and
      completed backfill. The replay sequence is an offline illustration, not an
      actual backfill payload or a database durability test."
    "evidenceIds":
      - "endpoint"
      - "identity"
      - "cursor"
      - "incident"
      - "backfill"
  "review":
    "author": "차도녀 gpt may"
    "authorType": "Person"
    "checkedAt": "2026-12-12"
    "titleMatchesBody": true
    "distinctProblem": "This Broker stream incident concerns incomplete settlement
      payloads and replay, not Market Data feed permissions or asset metadata."
    "noInventedResults": true
---

## Symptoms

[Alpaca's December 4–5 incident](https://alpaca.statuspage.io/incidents/rdrx4t6p9qb9) affected `GET /v2beta1/events/activities`: some streamed records lacked settlement amounts, including `net_amount` on journals, deposits and fees. Alpaca said trading and underlying bookings were unaffected. A downstream ledger could still miss cash if it treats incomplete messages as already posted.

## Cause

The [Broker Activity SSE contract](https://docs.alpaca.markets/us/docs/activity-sse) distinguishes `event_id` (delivery and resume cursor) from `ref_id` (business activity deduplication). Backfill can arrive late in publish order while retaining older business time in `at`. Missing is not zero: Alpaca's documented share journal has an explicit zero amount; its fee example has zero price and quantity but a negative amount.

## Safe resolution

Resume with `since_id` using the last successfully processed `event_id`. To advance while a record is incomplete, commit the raw pending receipt and checkpoint together in durable storage, without marking the money posted. Otherwise keep the last safe cursor. Reconcile with bounded `since` and `until` on business time or authoritative account activity where supported. Verify account, reference, currency and sign. A different amount for an already applied activity needs reconciliation or documented correction; do not overwrite it silently. Persist the applied key and ledger change atomically. This sketch assumes a validated envelope and numeric amount syntax; it is not a replacement for those checks.

```python
from decimal import Decimal

def route(receipt, applied):
    # Illustrative decision only; no database writes or network requests.
    key = (receipt["account_id"], receipt["ref_id"])
    raw = receipt.get("net_amount")
    if raw is None:
        return "pending", key, None
    amount = Decimal(raw)
    if not amount.is_finite():
        return "pending", key, None
    booking = (receipt["currency"], amount)
    if key in applied:
        return ("duplicate" if applied[key] == booking else "reconcile"), key, None
    return "apply", key, booking
```

## Verification

Source review on 2026-12-12: Alpaca confirms missing amounts and completed backfill. The replay sequence is an offline illustration, not an actual backfill payload or a database durability test.

The illustrative sequence starts with a missing fee (pending, no money posted). A separate explicit zero journal can update noncash state without moving cash. Later a complete receipt for the pending fee posts −USD 0.02 once; a replay stays a duplicate and a different amount stays unresolved. If zero were substituted for missing at first receipt the later fee could be lost; deduplicating on delivery ID could count a republished activity twice.

## Limitations

This endpoint requires Broker API access, not the Market Data REST v2 feed; plan-specific entitlement beyond that was verified. The [provider status](https://alpaca.statuspage.io/incidents/rdrx4t6p9qb9) confirms its backfill, not a partner ledger's recovery. No live account data, provider recovery IDs, correction payloads, credentials or GetBeta integration were tested.
