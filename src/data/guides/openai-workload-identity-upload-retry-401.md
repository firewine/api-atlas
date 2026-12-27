---
"title": "OpenAI file upload 401 retry: preserve replayable request bodies with
  workload identity"
"h1": "OpenAI file upload 401 retry: preserve replayable request bodies with
  workload identity"
"description": "Avoid empty upload bodies when workload identity refreshes
  credentials after a 401; verify replayability and use a fixed SDK release."
"summary": "The Python SDK fixed a credential-refresh retry that could resend a
  consumed upload stream. A safe retry must preserve the request body, including
  its original file position."
"order": 42
"updatedAt": "2026-12-27"
"tags":
  - "practical-case"
  - "openai"
"caseStudy":
  "slug": "openai-workload-identity-upload-retry-401"
  "problemId": "openai-workload-identity-upload-retry-401"
  "titleParts":
    "api": "OpenAI"
    "problem": "file upload 401 retry"
    "solution": "preserve replayable request bodies with workload identity"
  "linkLabel": "OpenAI: prevent empty upload retries after credential refresh"
  "providers":
    - "openai"
  "searchIntent":
    "primary":
      "term": "OpenAI workload identity upload 401"
      "sourcePhrase": "workload identity token after a 401"
      "evidenceIds":
        - "bug"
    "related":
      - "term": "OpenAI retry empty upload body"
        "sourcePhrase": "empty body"
        "evidenceIds":
          - "empty"
      - "term": "OpenAI Python 3.73.0 upload replay fix"
        "sourcePhrase": "v3.73.0"
        "evidenceIds":
          - "release"
      - "term": "OpenAI SDK retrying a 401 replayable upload"
        "sourcePhrase": "replayed before retrying a 401"
        "evidenceIds":
          - "fix"
    "status": "keyword-candidate"
  "evidence":
    - "id": "replay-code"
      "kind": "code"
      "url": "https://github.com/openai/openai-python/blob/v3.73.0/src/openai/_base_c\
        lient.py"
      "checkedAt": "2026-12-27"
      "snapshot": "case-studies/evidence/openai-workload-identity-upload-retry-401-re\
        play-code.txt"
      "sha256": "5ac72eff64cc858c73a8fc0708800a105c24243160a1dc60ad1c27798a70b7eb"
      "excerpt": "if tell() != position:"
    - "id": "bug"
      "kind": "documentation"
      "url": "https://github.com/openai/openai-python/pull/4441"
      "checkedAt": "2026-12-27"
      "snapshot": "case-studies/evidence/openai-workload-identity-upload-retry-401-bug.txt"
      "sha256": "c20e450ceab7ed547935bef0680bdd90f55b8232c81d2b7433bc0bb6e99a0710"
      "excerpt": "a workload identity token after a 401"
    - "id": "empty"
      "kind": "documentation"
      "url": "https://github.com/openai/openai-python/pull/4441"
      "checkedAt": "2026-12-27"
      "snapshot": "case-studies/evidence/openai-workload-identity-upload-retry-401-em\
        pty.txt"
      "sha256": "7cd3c9811c64a6a4c50ed7c99a351094791b33b15c21ea0b90c3fd1c377a0739"
      "excerpt": "with an empty body"
    - "id": "release"
      "kind": "documentation"
      "url": "https://github.com/openai/openai-python/releases/tag/v3.73.0"
      "checkedAt": "2026-12-27"
      "snapshot": "case-studies/evidence/openai-workload-identity-upload-retry-401-re\
        lease.txt"
      "sha256": "baf1d34fad53da7ca190d46457ef51db00d5cebe7e7cb7d9428a6e035abd8d0c"
      "excerpt": "v3.73.0"
    - "id": "fix"
      "kind": "documentation"
      "url": "https://github.com/openai/openai-python/releases/tag/v3.73.0"
      "checkedAt": "2026-12-27"
      "snapshot": "case-studies/evidence/openai-workload-identity-upload-retry-401-fix.txt"
      "sha256": "5f1ee1ffd6969a157a152b9e5e9f91e4b1c2995e5e767c1abde5dfa43d4aba5e"
      "excerpt": "check that an upload can be replayed before retrying a 401"
  "technicalDetails":
    - "kind": "error-code"
      "value": "401"
      "evidenceId": "bug"
    - "kind": "sdk-version"
      "value": "v3.73.0"
      "evidenceId": "release"
  "verification":
    "level": "source-review"
    "note": "Source review on 2026-12-27: the merged SDK change, released version
      and replay guard were inspected. The byte example is illustrative; no SDK
      execution, identity exchange or upload was performed."
    "evidenceIds":
      - "replay-code"
      - "bug"
      - "empty"
      - "release"
      - "fix"
  "review":
    "author": "차도녀 gpt may"
    "authorType": "Person"
    "checkedAt": "2026-12-27"
    "titleMatchesBody": true
    "distinctProblem": "This is about replayability of consumed upload content on
      credential refresh, not legacy completion parameters, free-token billing,
      stream response parsing, or retry time budgets."
    "noInventedResults": true
---

## Symptoms

A file upload made with [OpenAI Python workload identity authentication](https://github.com/openai/openai-python#workload-identity-authentication) can fail with HTTP 401. In the failure described by [SDK PR #4441](https://github.com/openai/openai-python/pull/4441), refreshing credentials and resending the prepared request could transmit an empty body. This is a client-request replay problem, not a generic diagnosis of every 401 or file-upload failure.

## Cause

A file-like object has a read position; a one-shot iterator may be exhausted. Refreshing the bearer token does not reconstruct its bytes. Even a seekable file must return to the original offset, which may not be zero, and all multipart readers must be replayable. Do not confuse authentication renewal with delivery or assume another send is safe solely because the first request failed.

## Safe resolution

Use a compatible release containing the official fix. [v3.73.0](https://github.com/openai/openai-python/releases/tag/v3.73.0) lists the change merged on December 16, 2026. The [tagged implementation](https://github.com/openai/openai-python/blob/v3.73.0/src/openai/_base_client.py) checks that readers can be reused and that the seek restores the recorded offset; if replay is impossible, the original 401 is returned rather than sending an empty upload. Prefer bounded replayable bytes or a file opened at the intended offset. For your own retry policy, require a reproducible request body, verified retry eligibility, and bounded attempts; do not indiscriminately retry 401 or duplicate side effects. The following is an offline illustration of preserving a nonzero read position, not a replacement for the SDK or a live upload.

```python
from io import BytesIO
from hashlib import sha256

body = BytesIO(b"header:payload")
start = body.tell() + len(b"header:")
body.seek(start)
first = body.read()
assert first == b"payload"
assert body.read() == b""  # already consumed
body.seek(start)
assert body.tell() == start
assert sha256(body.read()).digest() == sha256(first).digest()
```

## Verification

Source review on 2026-12-27: the merged SDK change, released version and replay guard were inspected. The byte example is illustrative; no SDK execution, identity exchange or upload was performed.

The maintainer’s PR describes sync and async coverage, one-shot readers, multipart files, failed seeks and nonzero offsets. A recommended application regression uses a local transport with a synthetic first 401: compare the first and retried part bytes, require the same original offset, and ensure an exhausted non-replayable reader causes no second API send. Check bounded retries and response cleanup. Where the API returns a file size or retrievable content, validate the uploaded content against the intended bytes; do not presume the API exposes a checksum.

## Limitations

The reported failure involves OpenAI Python SDK workload identity credential refresh. It does not establish the same defect in API-key-only clients, Azure OpenAI clients with a different authentication path, other SDKs, or every file endpoint. The exact earliest affected release and cloud/plan eligibility were not established. Real identity configuration, uploads, billing, and remote file integrity were not tested.
