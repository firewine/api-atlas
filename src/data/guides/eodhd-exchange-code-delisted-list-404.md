---
"title": "EODHD Exchange Not Found 404: validate venue codes and delisted lists"
"h1": "EODHD Exchange Not Found 404: validate venue codes and delisted lists"
"description": "Fix reference-list 404 errors by discovering supported exchange
  codes, separating active and delisted scopes, and reconciling omitted
  symbols."
"summary": "Korean KOSPI and KOSDAQ lists use KO and KQ. An unknown code fails
  differently from an omitted symbol in a successful response."
"order": 41
"updatedAt": "2026-12-27"
"tags":
  - "practical-case"
  - "eodhd"
"caseStudy":
  "slug": "eodhd-exchange-code-delisted-list-404"
  "problemId": "eodhd-exchange-code-delisted-list-404"
  "titleParts":
    "api": "EODHD"
    "problem": "Exchange Not Found 404"
    "solution": "validate venue codes and delisted lists"
  "linkLabel": "EODHD: validate exchange codes and delisted list requests"
  "providers":
    - "eodhd"
  "searchIntent":
    "primary":
      "term": "EODHD Exchange Not Found 404"
      "sourcePhrase": "Exchange Not Found"
      "evidenceIds":
        - "error"
    "related":
      - "term": "EODHD exchange-symbol-list JSON"
        "sourcePhrase": "exchange-symbol-list"
        "evidenceIds":
          - "endpoint"
      - "term": "EODHD delisted=1 active versus inactive"
        "sourcePhrase": "delisted=1"
        "evidenceIds":
          - "filter"
      - "term": "EODHD KOSDAQ KQ exchange code"
        "sourcePhrase": "KQ / XKRX"
        "evidenceIds":
          - "market-codes"
      - "term": "EODHD symbols filter missing ticker"
        "sourcePhrase": "skipped silently"
        "evidenceIds":
          - "subset"
    "status": "keyword-candidate"
  "evidence":
    - "id": "endpoint"
      "kind": "code"
      "url": "https://eodhd.com/financial-apis/exchanges-api-list-of-tickers-and-trad\
        ing-hours"
      "checkedAt": "2026-12-27"
      "snapshot": "case-studies/evidence/eodhd-exchange-code-delisted-list-404-endpoi\
        nt.txt"
      "sha256": "56f7eb71d534ebeb19b94b187daf44e2bb4aff2864fe80755805c87e2eea3308"
      "excerpt": "https://eodhd.com/api/exchange-symbol-list/WAR?api_token=YOUR_API_T\
        OKEN&fmt=json"
    - "id": "error"
      "kind": "documentation"
      "url": "https://eodhd.com/financial-apis/exchanges-api-list-of-tickers-and-trad\
        ing-hours"
      "checkedAt": "2026-12-27"
      "snapshot": "case-studies/evidence/eodhd-exchange-code-delisted-list-404-error.txt"
      "sha256": "a35c2357e62c3fcb90cd01723e6ab5f097781ddfe653508f771df68bf474d8fd"
      "excerpt": "HTTP 404 with “Exchange Not Found.”"
    - "id": "filter"
      "kind": "documentation"
      "url": "https://eodhd.com/financial-apis/exchanges-api-list-of-tickers-and-trad\
        ing-hours"
      "checkedAt": "2026-12-27"
      "snapshot": "case-studies/evidence/eodhd-exchange-code-delisted-list-404-filter.txt"
      "sha256": "0cc1b599708b1bee40a65a917daf1ccb23b3c0a97de9cef39b7ab0a868e4cf8f"
      "excerpt": "delisted=1 returns only tickers that are no longer traded"
    - "id": "subset"
      "kind": "documentation"
      "url": "https://eodhd.com/financial-apis/exchanges-api-list-of-tickers-and-trad\
        ing-hours"
      "checkedAt": "2026-12-27"
      "snapshot": "case-studies/evidence/eodhd-exchange-code-delisted-list-404-subset.txt"
      "sha256": "61d830a5ec1e84d55c62f15c79ed960fbc0cfa45a313d6063124d5b505722ea3"
      "excerpt": "skipped silently"
    - "id": "market-codes"
      "kind": "documentation"
      "url": "https://eodhd.com/list-of-stock-markets"
      "checkedAt": "2026-12-27"
      "snapshot": "case-studies/evidence/eodhd-exchange-code-delisted-list-404-market\
        -codes.txt"
      "sha256": "885c335a929ee823c4073f2360421907aec269b32fc74c606e4f07c88cd65dba"
      "excerpt": "KQ / XKRX"
    - "id": "kospi-code"
      "kind": "documentation"
      "url": "https://eodhd.com/list-of-stock-markets"
      "checkedAt": "2026-12-27"
      "snapshot": "case-studies/evidence/eodhd-exchange-code-delisted-list-404-kospi-\
        code.txt"
      "sha256": "d8082eb98422cb8d7895aa76146a2fd3160bbdec2f9686abee967c32192757b2"
      "excerpt": "KO / XKRX"
  "technicalDetails":
    - "kind": "error-code"
      "value": "404"
      "evidenceId": "error"
    - "kind": "field"
      "value": "delisted"
      "evidenceId": "filter"
  "verification":
    "level": "source-review"
    "note": "Source review on 2026-12-27: the provider documents the exchange codes,
      HTTP status and list filters. The illustrative code is an offline planning
      example, not an executed API request or proof of a completed collection."
    "evidenceIds":
      - "endpoint"
      - "error"
      - "filter"
      - "subset"
      - "market-codes"
      - "kospi-code"
  "review":
    "author": "차도녀 gpt may"
    "authorType": "Person"
    "checkedAt": "2026-12-27"
    "titleMatchesBody": true
    "distinctProblem": "This addresses reference-list routing and scope
      completeness, not liquidation payout history, dividend caching, or bulk
      price session mismatch."
    "noInventedResults": true
---

## Symptoms

A Korean security-master job can request `/api/exchange-symbol-list/KS?delisted=1`, receive HTTP 404, and retry the same unsupported path indefinitely. The [official exchange directory](https://eodhd.com/list-of-stock-markets) lists Korea Stock Exchange (`KO`) and KOSDAQ (`KQ`); do not assume an exchange suffix from another provider works here. The [list API documentation](https://eodhd.com/financial-apis/exchanges-api-list-of-tickers-and-trading-hours) identifies the unknown-exchange response separately from missing symbols in a filtered HTTP 200 response.

## Cause

Provider codes are not interchangeable with MICs or another vendor’s aliases. For example, the directory associates both Korean market entries with XKRX; using the MIC alone cannot recover the two list scopes. The `delisted` flag selects the inactive set instead of expanding the default active set. The symbol filter can omit unmatched codes without an HTTP error. The result set is not proof of a complete historical security identity timeline.

## Safe resolution

Fetch `/api/exchanges-list/` with your authorized token and retain a dated copy of its codes. Request `/api/exchange-symbol-list/{exchangeCode}` as JSON, once with `delisted=0` and once with `delisted=1` for each supported market. Check response shape, counts and requested symbols before recording a completed scope. If a documented code raises 404, distinguish unknown code from a changed contract or an upstream incident; recheck the current catalog rather than substituting a different venue. Preserve previously accepted history until identity and dates are independently verified. A rejected scope is not a successful empty list. The [official endpoint page](https://eodhd.com/financial-apis/exchanges-api-list-of-tickers-and-trading-hours) describes all-plan availability and one API call per request; actual entitlement and data rights still apply.

```python
def korean_list_queries(exchange_rows):
    supported = {row["Code"].upper() for row in exchange_rows}
    required = {"KO", "KQ"}
    if not required.issubset(supported):
        raise ValueError("Required exchange code missing; review coverage")
    return [(code, {"fmt": "json", "delisted": flag})
            for code in sorted(required) for flag in (0, 1)]

def missing_symbols(requested, response_rows):
    # Use within one exchange and one filter scope, not as delisting evidence.
    return set(requested) - {row["Code"] for row in response_rows}

assert len(korean_list_queries([{"Code": "KO"}, {"Code": "KQ"}])) == 4
assert missing_symbols(["TEST1", "TEST2"], [{"Code": "TEST1"}]) == {"TEST2"}
```

## Verification

Source review on 2026-12-27: the provider documents the exchange codes, HTTP status and list filters. The illustrative code is an offline planning example, not an executed API request or proof of a completed collection.

The positive control plans KO and KQ in both active and inactive scopes. A catalog missing KQ must block the plan, and the TEST2 omission must remain unresolved rather than create a delisting event. A documented unsupported code, such as KS absent from the reviewed catalog, must not be silently mapped to success. Compare observed identifiers, market and dates separately before merging historic records.

## Limitations

The reviewed supported-exchange list can change. An authenticated request, provider incident diagnosis, exchange-list completeness, historical identity continuity, and actual delisting dates were not independently tested here. The example performs no network access, financial data writes, or live collection. The virtual/composite codes and allowed filters also differ by endpoint; verify each endpoint separately.
