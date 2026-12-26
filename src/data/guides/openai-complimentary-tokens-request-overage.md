---
"title": "OpenAI API complimentary tokens billed: check whole-request overage
  and project eligibility"
"h1": "OpenAI API complimentary tokens billed: check whole-request overage and
  project eligibility"
"description": "Diagnose ordinary charges despite complimentary API token
  eligibility by checking enrollment, group quota and whole-request billing."
"summary": "A request crossing a daily complimentary-token boundary is billed in
  full, not only for the excess. Confirm the group and project before comparing
  usage with cost."
"order": 40
"updatedAt": "2026-12-26"
"tags":
  - "practical-case"
  - "openai"
"caseStudy":
  "slug": "openai-complimentary-tokens-request-overage"
  "problemId": "openai-complimentary-tokens-request-overage"
  "titleParts":
    "api": "OpenAI API"
    "problem": "complimentary tokens billed"
    "solution": "check whole-request overage and project eligibility"
  "linkLabel": "OpenAI complimentary tokens billed: check whole-request overage
    and project eligibility"
  "providers":
    - "openai"
  "searchIntent":
    "primary":
      "term": "OpenAI free tokens being charged"
      "sourcePhrase": "entire request"
      "evidenceIds":
        - "overage"
    "related":
      - "term": "OpenAI daily token quota reset UTC"
        "sourcePhrase": "00:00 UTC"
        "evidenceIds":
          - "reset"
      - "term": "OpenAI complimentary token enrollment"
        "sourcePhrase": "enrolled for complimentary daily tokens"
        "evidenceIds":
          - "enrollment"
      - "term": "OpenAI usage dashboard service tier"
        "sourcePhrase": "data sharing incentive tier"
        "evidenceIds":
          - "tier"
      - "term": "OpenAI organization usage completions"
        "sourcePhrase": "/organization/usage/completions"
        "evidenceIds":
          - "usage"
    "status": "keyword-candidate"
  "evidence":
    - "id": "overage"
      "kind": "documentation"
      "url": "https://help.openai.com/en/articles/10306912-sharing-feedback-evaluatio\
        n-and-fine-tuning-data-and-api-inputs-and-outputs-with-openai"
      "checkedAt": "2026-12-26"
      "snapshot": "case-studies/evidence/openai-complimentary-tokens-request-overage-\
        overage.txt"
      "sha256": "6f208fabfbbbb7865cb507abe072462723e2dfea61913ef5b4b264a48fb153a8"
      "excerpt": "that entire request is billed at normal rates"
    - "id": "reset"
      "kind": "documentation"
      "url": "https://help.openai.com/en/articles/10306912-sharing-feedback-evaluatio\
        n-and-fine-tuning-data-and-api-inputs-and-outputs-with-openai"
      "checkedAt": "2026-12-26"
      "snapshot": "case-studies/evidence/openai-complimentary-tokens-request-overage-\
        reset.txt"
      "sha256": "4f18c0071788941e64eb52be891ea655779bbbb3d0242d0b44fe3742e08dcf80"
      "excerpt": "00:00 UTC"
    - "id": "enrollment"
      "kind": "documentation"
      "url": "https://help.openai.com/en/articles/10306912-sharing-feedback-evaluatio\
        n-and-fine-tuning-data-and-api-inputs-and-outputs-with-openai"
      "checkedAt": "2026-12-26"
      "snapshot": "case-studies/evidence/openai-complimentary-tokens-request-overage-\
        enrollment.txt"
      "sha256": "bbfa572e51d6284751a7e364c104ebffeb421621c88f62d987754d1ed14dc352"
      "excerpt": "You’re enrolled for complimentary daily tokens"
    - "id": "tier"
      "kind": "documentation"
      "url": "https://help.openai.com/en/articles/10306912-sharing-feedback-evaluatio\
        n-and-fine-tuning-data-and-api-inputs-and-outputs-with-openai"
      "checkedAt": "2026-12-26"
      "snapshot": "case-studies/evidence/openai-complimentary-tokens-request-overage-\
        tier.txt"
      "sha256": "796df8eb3df53d0f778613d48a9e3cd891c1ff9237104021cff7fe42fffe6397"
      "excerpt": "data sharing incentive tier - input/output tokens"
    - "id": "usage"
      "kind": "code"
      "url": "https://developers.openai.com/api/reference/resources/admin/subresource\
        s/organization/subresources/usage/methods/completions"
      "checkedAt": "2026-12-26"
      "snapshot": "case-studies/evidence/openai-complimentary-tokens-request-overage-\
        usage.txt"
      "sha256": "e5f0c133cb8bd597762bb641447de916ff83e4f90697c34dbd4e24961b2007ac"
      "excerpt": "/organization/usage/completions"
    - "id": "group"
      "kind": "documentation"
      "url": "https://developers.openai.com/api/reference/resources/admin/subresource\
        s/organization/subresources/usage/methods/completions"
      "checkedAt": "2026-12-26"
      "snapshot": "case-studies/evidence/openai-complimentary-tokens-request-overage-\
        group.txt"
      "sha256": "37a4dae54e6bf22e4429c04eb47945473ee1884a6fe499880865c2356a120c36"
      "excerpt": "group_by=service_tier"
  "technicalDetails":
    - "kind": "field"
      "value": "service_tier"
      "evidenceId": "group"
  "verification":
    "level": "source-review"
    "note": "Reviewed the OpenAI complimentary-token FAQ and organization usage
      reference on 2026-12-26. The numerical boundary examples below are
      hypothetical, not observed account charges."
    "evidenceIds":
      - "overage"
      - "reset"
      - "enrollment"
      - "tier"
      - "usage"
      - "group"
  "review":
    "author": "차도녀 gpt may"
    "authorType": "Person"
    "checkedAt": "2026-12-26"
    "titleMatchesBody": true
    "distinctProblem": "Billing entitlement, daily refresh and request-boundary
      accounting are distinct from rate-limit throttling or model migration."
    "noInventedResults": true
---

## Symptoms

A model request can succeed but later show a cost even when an organization qualifies for complimentary tokens. The [official data-sharing FAQ](https://help.openai.com/en/articles/10306912-sharing-feedback-evaluation-and-fine-tuning-data-and-api-inputs-and-outputs-with-openai) explains this program; model access and HTTP 200 responses do not establish free billing.

## Cause

Eligible organizations must opt in to sharing API input/output for the project, maintain a positive balance and use qualifying model IDs. As documented on December 26, 2026, Build groups allow up to 250,000 and 2.5 million daily tokens; Launch/Grow groups allow up to 1 million and 10 million respectively. For example the first group lists gpt-6-luna, the second lists gpt-5.6-luna. Each group is shared across its listed models at the organization level, resetting at midnight UTC (09:00 KST). A request that crosses the boundary is charged in full. Fine-tuned models, training, evaluations and tool use are excluded from this offer; eligibility and enrollment are separate.

## Safe resolution

Confirm enrollment, the exact model (including its resolved version where relevant), and the project that sent the request. Compare both input and output token usage with billed Costs for the same UTC period; in the Usage Dashboard group by service tier for incentive usage. For authorized admin reporting the [organization completions usage reference](https://developers.openai.com/api/reference/resources/admin/subresources/organization/subresources/usage/methods/completions) supports grouping by project, model and service_tier; compare with [Costs](https://developers.openai.com/api/reference/resources/admin/subresources/organization/subresources/usage/methods/costs) for matching dates and project, not token counts alone. Handle pagination and restrict access to admin keys. Do not share sensitive, confidential or proprietary inputs to obtain this incentive. Use a separate non-sharing project for private workloads.

```python
def estimate_billable_tokens(used, request, cap):
    # Offline illustration: assume enrolled, eligible shared requests,
    # one group, known final token counts and no concurrent calls.
    if min(used, request, cap) < 0:
        raise ValueError("nonnegative token counts required")
    return request if used + request > cap else 0

assert estimate_billable_tokens(995_000, 5_000, 1_000_000) == 0
assert estimate_billable_tokens(995_000, 12_000, 1_000_000) == 12_000
```

This calculator illustrates one request at a time and is not a real-time admission controller or an invoice calculator. Actual final output tokens and concurrent traffic are not known beforehand.

## Verification

Reviewed the OpenAI complimentary-token FAQ and organization usage reference on 2026-12-26. The numerical boundary examples below are hypothetical, not observed account charges.

At a running total of 995,000 in a 1M group, a 5,000-token eligible request reaches the boundary and is free; a separate hypothetical 12,000-token request crosses it by 7,000 yet all 12,000 tokens are billed. Compare these alternatives from the same starting state, not as consecutive calls. If discrepancies remain, preserve request identifiers, model/group, project, UTC timestamps and sanitized usage/cost totals for support.

## Limitations

Account-specific enrollment, actual charges, discounts, prices and resolved model membership may change. No account dashboard, credentials or live requests were used. Source review does not confirm that any specific bill is wrong. Rate limits and complimentary tokens are separate concepts; retrying a request does not restore the program quota.
