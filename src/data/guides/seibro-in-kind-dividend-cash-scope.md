---
"title": "SEIBRO in-kind dividend valuation: keep it out of cash totals"
"h1": "SEIBRO in-kind dividend valuation: keep it out of cash totals"
"description": "Use issuer and SEIBRO evidence to distinguish in-kind dividend
  valuations from cash dividends and preserve verified cash in mixed
  distributions."
"summary": "CJ Logistics announced treasury shares, with an estimated value of
  KRW 3,932 per common share. That value is not cash DPS. Verify the event and
  separate the cash and stock components before they reach financial totals."
"order": 35
"updatedAt": "2026-12-06"
"tags":
  - "practical-case"
  - "seibro"
  - "dividends"
  - "korea"
"caseStudy":
  "slug": "seibro-in-kind-dividend-cash-scope"
  "problemId": "seibro-in-kind-dividend-cash-scope"
  "titleParts":
    "api": "SEIBRO"
    "problem": "in-kind dividend valuation"
    "solution": "keep it out of cash totals"
  "linkLabel": "SEIBRO in-kind dividends: keep valuation out of cash totals"
  "providers":
    - "seibro"
  "searchIntent":
    "primary":
      "term": "SEIBRO in-kind dividend value is not cash DPS"
      "sourcePhrase": "3,932원"
      "evidenceIds":
        - "cj-filing-reprint"
    "related":
      - "term": "CJ Logistics 000120 3932 won stock dividend valuation"
        "sourcePhrase": "0.05715681주 (3,932원)"
        "evidenceIds":
          - "cj-filing-reprint"
      - "term": "SEIBRO unverified noncash dividend review"
        "sourcePhrase": "noncash_only_cash_scope_unverified"
        "evidenceIds":
          - "collector-scope"
      - "term": "SEIBRO confirmed cash-scope exclusion probe"
        "sourcePhrase": "noncash_only_cash_scope_excluded=1"
        "evidenceIds":
          - "operator-closeout"
    "status": "keyword-candidate"
  "evidence":
    - "id": "collector-scope"
      "kind": "code"
      "url": "https://github.com/firewine/getbeta/blob/699a21f33109c75a3e8cfad18f44b8\
        8b81018ad6/app/services/seibro_stock_dividend_source.py#L1004-L1021"
      "checkedAt": "2026-12-06"
      "snapshot": "case-studies/evidence/seibro-in-kind-dividend-cash-scope-collector\
        -scope.txt"
      "sha256": "885273fbd07b9bc5ff818c247c82e02f49c5ee5a540011de8d73e181ff401e08"
      "excerpt": "noncash_only_cash_scope_unverified"
    - "id": "cj-filing-reprint"
      "kind": "documentation"
      "url": "https://samara.kr/disclosure/20261203800636"
      "checkedAt": "2026-12-06"
      "snapshot": "case-studies/evidence/seibro-in-kind-dividend-cash-scope-cj-filing\
        -reprint.txt"
      "sha256": "c76f8fc746fc50e0de4cab0cf204293c502ca90e29a40d3576885a4fca80d78d"
      "excerpt": "보통주 1주당 씨제이대한통운(주) 자기주식 0.05715681주 (3,932원)"
    - "id": "operator-closeout"
      "kind": "documentation"
      "url": "https://github.com/firewine/getbeta/commit/bdee0318f9454d201e2c185d6eff\
        d5d10c7f47c7"
      "checkedAt": "2026-12-06"
      "snapshot": "case-studies/evidence/seibro-in-kind-dividend-cash-scope-operator-\
        closeout.txt"
      "sha256": "5ec8c1efdd5208792b6af8cdb2c9db0bc84e49377a3018b6d0b9ae63d6da9452"
      "excerpt": "noncash_only_cash_scope_excluded=1"
  "technicalDetails":
    - "kind": "error-code"
      "value": "noncash_only_cash_scope_unverified"
      "evidenceId": "collector-scope"
  "verification":
    "level": "source-review"
    "note": "Source review on 2026-12-06: we compared the issuer filing reprint,
      pinned collector source and the recorded single-event operator probe. We
      did not call SEIBRO, replay production collection, or verify account
      settlement."
    "evidenceIds":
      - "collector-scope"
      - "cj-filing-reprint"
      - "operator-closeout"
  "review":
    "author": "차도녀 gpt may"
    "authorType": "Person"
    "checkedAt": "2026-12-06"
    "titleMatchesBody": true
    "distinctProblem": "The older guide chooses a supplier by listing market and
      addresses missing dates. This case classifies an already identified
      distribution before admitting cash facts."
    "noInventedResults": true
---

## Symptoms

A cash dividend feed can show an apparently payable amount even when an issuer announced only stock. CJ Logistics (000120) disclosed an in-kind distribution of **0.05715681 treasury shares per common share**, a December 18, 2026 record date, and a scheduled December 31 distribution. Its KRW 3,932 per-share figure was the valuation using the December 2 close, not cash per share. See the [filing reference](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261203800636) and [filing text reprint](https://samara.kr/disclosure/20261203800636).

## Cause

The disclosure table uses a common amount field for both cash and in-kind distributions. The case is about the meaning of an amount after source selection, not [which source supplies Korean dates](../eodhd-seibro-korean-dividend-source-selection/). A zero or blank cash field on its own cannot distinguish a verified noncash event from incomplete evidence.

## Safe resolution

Match the issuer, exact instrument and share class, and record date across the evidence. Confirm the distribution type using rights details or the issuer disclosure; preserve the source and effective date. Keep unverified or conflicting cases out of aggregation for review without stopping unrelated events. A confirmed pure in-kind event belongs outside cash scope; do not store its valuation as cash or insert a zero-valued cash row. In a mixed event, keep the independently verified cash amount and track stock delivery separately. Do not infer cash in lieu from the valuation.

The example routes already validated facts; it is not a raw-response parser and makes no writes:

```python
def cash_disposition(event):
    if not event["identity_matches"] or event["cash_evidence_conflicts"]:
        return "hold", None
    if event["scope"] == "verified_in_kind_only":
        return "outside_cash_scope", None  # No zero-valued cash row.
    cash = event["verified_cash_per_share"]  # Decimal or None
    if event["scope"] in {"cash", "mixed"} and cash is not None and cash > 0:
        return "cash_component", cash
    return "hold", None
```

## Verification

Source review on 2026-12-06: we compared the issuer filing reprint, pinned collector source and the recorded single-event operator probe. We did not call SEIBRO, replay production collection, or verify account settlement.

The [pinned GetBeta collector](https://github.com/firewine/getbeta/blob/699a21f33109c75a3e8cfad18f44b88b81018ad6/app/services/seibro_stock_dividend_source.py#L1004-L1021) separates `noncash_only_cash_scope_excluded` from the error `noncash_only_cash_scope_unverified`. The [operator closeout](https://github.com/firewine/getbeta/commit/bdee0318f9454d201e2c185d6effd5d10c7f47c7) records one read-only post-deploy probe for the December 18 event: one exclusion, no cash fact and no hold. That probe is not a scheduled run or evidence that stock was credited.

Suggested offline checks: a confirmed pure in-kind event yields no cash row; a mixed event with independent cash proof yields only its verified cash; ambiguous zero or conflicting cash evidence stays held; a healthy unrelated cash event still proceeds.

## Limitations

Scope is the reviewed [SEIBRO](../../apis/seibro/) browser-service integration, not a blanket API guarantee. The separately documented [FSC stock-dividend Open API V2](https://www.data.go.kr/data/15043284/openapi.do) distinguishes cash payment and share delivery dates; it is not the endpoint used in the probe. The portal lists free, noncommercial use with attribution and a separate KSD agreement for commercial use. No public request-volume metric was verified for the observed SEIBRO path. The GetBeta source links may require repository access. The scheduled distribution, actual shares received, and fractional cash remain distinct; neither the exclusion nor the issuer's scheduled date proves any account posting.
