---
name: "OpenAI API"
provider: "OpenAI"
category: "ai"
status: "active"
officialDocs: "https://developers.openai.com/api/reference/overview"
homepage: "https://openai.com/api/"
baseUrl: "https://api.openai.com/v1"
auth: "Bearer API key in the Authorization header"
versioning: "The REST base path is v1; endpoint and model lifecycle changes are documented separately."
resourceGroups: ["Responses", "Models", "Files", "Batches", "Embeddings", "Images and audio"]
pagination: "List endpoints use documented cursor parameters and has_more indicators."
errors: "HTTP status codes return structured JSON errors; request IDs support troubleshooting."
webhooks: "Webhooks are supported for asynchronous API events."
sdks: ["JavaScript and TypeScript", "Python", ".NET", "Java", "Go"]
summary: "A model platform for text, multimodal input, structured outputs, tools, embeddings, image, audio, and agent-oriented workflows."
pricing: "Usage-based pricing varies by model and capability."
rateLimit: "Organization/project and model-specific limits, with usage tiers and response headers."
formats: ["JSON", "Server-sent events"]
protocols: ["REST", "Streaming", "WebSocket"]
bestFor:
  - "Multimodal product features"
  - "Tool-using and structured-output workflows"
  - "A broad set of first-party model capabilities"
cautions:
  - "Model availability, prices, and limits change; resolve them at decision time."
  - "API keys must never be shipped to browsers or mobile clients."
verifiedAt: "2026-09-13"
sourceUrls:
  - "https://developers.openai.com/api/reference/overview"
  - "https://developers.openai.com/api/docs/guides/rate-limits"
  - "https://openai.com/api/pricing/"
mutableFacts:
  - key: "base-url"
    label: "Base URL"
    value: "https://api.openai.com/v1"
    sourceUrl: "https://developers.openai.com/api/reference/overview"
    verifiedAt: "2026-09-13"
  - key: "authentication"
    label: "Authentication"
    value: "Bearer API key in the Authorization header"
    sourceUrl: "https://developers.openai.com/api/reference/overview"
    verifiedAt: "2026-09-13"
  - key: "pricing"
    label: "Pricing"
    value: "Usage-based by model and modality; current prices are maintained on the official pricing page"
    sourceUrl: "https://openai.com/api/pricing/"
    verifiedAt: "2026-09-13"
  - key: "rate-limits"
    label: "Rate limits"
    value: "Limits vary by organization/project, model, and usage tier"
    sourceUrl: "https://developers.openai.com/api/docs/guides/rate-limits"
    verifiedAt: "2026-09-13"
tags: ["llm", "multimodal", "agents", "embeddings", "generation"]
---

## What it covers

The OpenAI API groups model inference and platform capabilities behind authenticated HTTP APIs. The Responses API is the general entry point for model responses and tool use, while specialized APIs cover embeddings, images, audio, files, batches, and real-time interactions.

## Request shape

```bash
curl https://api.openai.com/v1/responses \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"YOUR_MODEL","input":"Summarize this release note."}'
```

Select a current model from the official model catalog instead of copying a model name from an old article. Handle `429` responses with bounded exponential backoff and respect the returned rate-limit metadata.

## Key endpoints

| Endpoint | Description |
|----------|-------------|
| `POST /v1/chat/completions` | Chat completions |
| `GET /v1/models` | List models |
| `GET /v1/models/{model_id}` | Model details |
| `POST /v1/embeddings` | Create embeddings |
| `POST /v1/images/generations` | Generate images |
| `POST /v1/audio/transcriptions` | Speech to text |
| `POST /v1/audio/speech` | Text to speech |
| `GET /v1/assistants` | List assistants |

## Decision notes

Evaluate models using your own representative inputs, latency target, and output-quality rubric. Price comparisons should include input, cached input where applicable, output, and tool-specific charges rather than a single headline token price.

## Python example: chat completion with error handling

```python
import os
import httpx

API_KEY = os.environ["OPENAI_API_KEY"]
BASE = "https://api.openai.com/v1"

def chat(messages: list[dict], model: str = "gpt-6-luna",
         max_completion_tokens: int = 2048) -> str:
    """Send a chat completion request. Raises on API errors."""
    resp = httpx.post(
        f"{BASE}/chat/completions",
        headers={"Authorization": f"Bearer {API_KEY}"},
        json={"model": model, "messages": messages,
              "max_completion_tokens": max_completion_tokens,
              "reasoning_effort": "none"},
        timeout=60,
    )
    if resp.status_code == 429:
        raise RuntimeError("Rate limited — back off and retry")
    if resp.status_code == 401:
        raise RuntimeError("Invalid API key")
    resp.raise_for_status()
    choice = resp.json()["choices"][0]
    message = choice["message"]
    if choice["finish_reason"] != "stop" or message.get("refusal") or not message.get("content"):
        raise RuntimeError("No complete text response; inspect the completion status")
    return message["content"]

def list_models() -> list[str]:
    resp = httpx.get(f"{BASE}/models", headers={"Authorization": f"Bearer {API_KEY}"}, timeout=30)
    resp.raise_for_status()
    return [m["id"] for m in resp.json()["data"]]

print(chat([{"role": "user", "content": "What is 2+2? Answer in one word."}]))
```

**Notes:**
- Auth is `Authorization: Bearer <key>`; never expose keys client-side
- 429 means rate limit — respect `retry-after` headers and back off
- As checked on 2026-12-26, the [official deprecations schedule](https://developers.openai.com/api/docs/deprecations) lists GPT-4o-mini for shutdown on January 14, 2027 and GPT-6 Luna as its successor. The example targets [GPT-6 Luna](https://developers.openai.com/api/docs/models/gpt-6-luna); verify project access and [parameter compatibility](https://developers.openai.com/api/reference/resources/chat/subresources/completions/methods/create) for any alternate model. Source-reviewed example, not a live API test.
- Complimentary data-sharing tokens are distinct from rate limits: see the [official eligibility and whole-request charging rules](https://help.openai.com/en/articles/10306912-sharing-feedback-evaluation-and-fine-tuning-data-and-api-inputs-and-outputs-with-openai) (checked 2026-12-26). Never share sensitive, confidential or proprietary data to qualify.
- Use the official `openai` Python SDK for streaming, retries, and type safety in production
