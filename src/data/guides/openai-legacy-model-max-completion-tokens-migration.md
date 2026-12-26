---
"title": "OpenAI GPT-4o-mini migration HTTP 400 with max_tokens: use supported
  output limits"
"h1": "OpenAI GPT-4o-mini migration HTTP 400 with max_tokens: use supported
  output limits"
"description": "Resolve obsolete token-limit parameters before migrating
  GPT-4o-mini and reject incomplete structured output."
"summary": "Changing the model ID alone can leave old request fields in place.
  Select a compatible output limit and verify the complete result before
  parsing."
"order": 39
"updatedAt": "2026-12-26"
"tags":
  - "practical-case"
  - "openai"
"caseStudy":
  "slug": "openai-legacy-model-max-completion-tokens-migration"
  "problemId": "openai-legacy-model-max-completion-tokens-migration"
  "titleParts":
    "api": "OpenAI GPT-4o-mini migration HTTP 400"
    "problem": "with max_tokens"
    "solution": "use supported output limits"
  "linkLabel": "OpenAI with max_tokens: use supported output limits"
  "providers":
    - "openai"
  "searchIntent":
    "primary":
      "term": "OpenAI GPT-4o-mini shutdown migration"
      "sourcePhrase": "gpt-4o-mini"
      "evidenceIds":
        - "retirement"
    "related":
      - "term": "OpenAI max_tokens deprecated"
        "sourcePhrase": "max_tokens"
        "evidenceIds":
          - "legacy"
      - "term": "Chat Completions max_completion_tokens"
        "sourcePhrase": "max_completion_tokens"
        "evidenceIds":
          - "chat-fields"
      - "term": "Responses max_output_tokens"
        "sourcePhrase": "max_output_tokens"
        "evidenceIds":
          - "responses"
    "status": "keyword-candidate"
  "evidence":
    - "id": "retirement"
      "kind": "documentation"
      "url": "https://developers.openai.com/api/docs/deprecations"
      "checkedAt": "2026-12-26"
      "snapshot": "case-studies/evidence/openai-legacy-model-max-completion-tokens-mi\
        gration-retirement.txt"
      "sha256": "a1faccd1d2aa8124c49ca60c2c9bfadcc0fd79c7713c6c369b6318e182db9ef5"
      "excerpt": "Jan 14, 2027  | `gpt-4o-mini`, `gpt-4o-mini-2024-07-18`  |
        Deprecated  | `gpt-6-luna`"
    - "id": "chat-fields"
      "kind": "documentation"
      "url": "https://developers.openai.com/api/reference/resources/chat/subresources\
        /completions/methods/create"
      "checkedAt": "2026-12-26"
      "snapshot": "case-studies/evidence/openai-legacy-model-max-completion-tokens-mi\
        gration-chat-fields.txt"
      "sha256": "ff0bc124a9f193b7ba0ac9f053fa3b83ca2297b4dcfe8042f701834a1c87dc94"
      "excerpt": "max_completion_tokens: optional integer or null"
    - "id": "legacy"
      "kind": "documentation"
      "url": "https://developers.openai.com/api/reference/resources/chat/subresources\
        /completions/methods/create"
      "checkedAt": "2026-12-26"
      "snapshot": "case-studies/evidence/openai-legacy-model-max-completion-tokens-mi\
        gration-legacy.txt"
      "sha256": "cbedb45efba4b1461d1adcce39ad57cdc9ef60519b1b6abd779326d4684b1f1d"
      "excerpt": "`max_tokens` is deprecated."
    - "id": "issue"
      "kind": "code"
      "url": "https://github.com/open-metadata/OpenMetadata/issues/36739"
      "checkedAt": "2026-12-26"
      "snapshot": "case-studies/evidence/openai-legacy-model-max-completion-tokens-mi\
        gration-issue.txt"
      "sha256": "3bae2f8edfbade87ebcc14c6fc751b7049d0ad40f6ab0266ab7393b15e0d047e"
      "excerpt": "OpenAICompletionClient.buildRequestBody"
    - "id": "patch"
      "kind": "code"
      "url": "https://github.com/open-metadata/OpenMetadata/pull/39201"
      "checkedAt": "2026-12-26"
      "snapshot": "case-studies/evidence/openai-legacy-model-max-completion-tokens-mi\
        gration-patch.txt"
      "sha256": "c58337f1a159762dccd0289466eab0552cacd8ab4592d8a92f6ca221fd12fa42"
      "excerpt": "completeSendsMaxCompletionTokensAndOmitsTemperatureOverHttpForGpt5Mini"
    - "id": "responses"
      "kind": "documentation"
      "url": "https://developers.openai.com/api/docs/guides/reasoning"
      "checkedAt": "2026-12-26"
      "snapshot": "case-studies/evidence/openai-legacy-model-max-completion-tokens-mi\
        gration-responses.txt"
      "sha256": "5e56a60287fdf7f1e2b20135f33a4fbfb2da664852be0ce936154baf2115adc2"
      "excerpt": "`max_output_tokens`"
  "technicalDetails":
    - "kind": "field"
      "value": "max_tokens"
      "evidenceId": "legacy"
    - "kind": "field"
      "value": "max_completion_tokens"
      "evidenceId": "chat-fields"
    - "kind": "field"
      "value": "max_output_tokens"
      "evidenceId": "responses"
  "verification":
    "level": "source-review"
    "note": "Reviewed the official migration and endpoint documentation and the
      merged OpenMetadata change on 2026-12-26. The examples are illustrative;
      no OpenAI model call or application migration was executed."
    "evidenceIds":
      - "retirement"
      - "chat-fields"
      - "legacy"
      - "issue"
      - "patch"
      - "responses"
  "review":
    "author": "차도녀 gpt may"
    "authorType": "Person"
    "checkedAt": "2026-12-26"
    "titleMatchesBody": true
    "distinctProblem": "An outbound token-limit incompatibility differs from
      Responses commentary parsing, continuation instructions and missing
      structured-output schema."
    "noInventedResults": true
---

## Symptoms

The [official retirement schedule](https://developers.openai.com/api/docs/deprecations) lists the standard API shutdown of GPT-4o-mini and its July 2024 snapshot on January 14, 2027, with GPT-6 Luna as the recommended successor. A migration that changes only the model string can still return HTTP 400: [OpenMetadata issue #36739](https://github.com/open-metadata/OpenMetadata/issues/36739) reported rejection of max_tokens with certain newer models. This is not evidence that every Luna request fails.

## Cause

The [Chat Completions reference](https://developers.openai.com/api/reference/resources/chat/subresources/completions/methods/create) deprecates max_tokens and explains that certain reasoning models require max_completion_tokens instead. The latter counts reasoning as well as visible tokens. Responses uses max_output_tokens, also including reasoning. The merged [OpenMetadata PR #39201](https://github.com/open-metadata/OpenMetadata/pull/39201) selects the supported field and removes unsupported temperature settings for relevant models; older and compatible endpoints may require different settings.

## Safe resolution

Configure the request contract per provider, endpoint and model; do not send both fields or retry a permanent parameter error blindly. Separate temperature, reasoning effort, image and schema support from the output cap. This example builds only the relevant budget field, not a full client.

```python
def completion_limit(endpoint, supported_field, budget):
    if not isinstance(budget, int) or isinstance(budget, bool) or budget <= 0:
        raise ValueError("positive integer budget required")
    allowed = {
        "chat": {"max_tokens", "max_completion_tokens"},
        "responses": {"max_output_tokens"},
    }
    if supported_field not in allowed.get(endpoint, set()):
        raise ValueError("unsupported endpoint/field pairing")
    return {supported_field: budget}


chat_params = completion_limit("chat", "max_completion_tokens", 2048)
responses_params = completion_limit("responses", "max_output_tokens", 2048)
```

For Chat Completions, accept final plain text only when the choice finishes normally (finish_reason=stop), is not a refusal, and has the expected nonempty content; handle tool calls separately. Treat finish_reason=length as incomplete even if partial JSON happens to parse. For Responses, check status and incomplete_details before reading the final output; the [reasoning guide](https://developers.openai.com/api/docs/guides/reasoning) explains that a budget can run out before visible output. Validate extracted fields against the expected schema and reject partial or missing results rather than persisting them.

## Verification

Reviewed the official migration and endpoint documentation and the merged OpenMetadata change on 2026-12-26. The examples are illustrative; no OpenAI model call or application migration was executed.

The PR describes request-builder tests and a local HTTP server that rejects legacy parameters; it merged December 2, 2026. For a migration, compare a known-complete response against a deliberately truncated fixture; inspect the actual serialized request for exactly one compatible budget key, and test representative text and synthetic image/schema inputs before switching. The local server test is not a live vendor result.

## Limitations

Model and snapshot availability are project-dependent; exact GPT-6 Luna and GPT-5.6 Luna error behavior, SDK versions, Azure deployments and third-party compatible endpoints require their own checks. No production integration, API access, billing or OCR accuracy was tested. The January date applies to the standard OpenAI API, not an assumed Azure retirement.
