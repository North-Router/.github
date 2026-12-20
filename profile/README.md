# North Router

Accessible Canadian AI.

North Router is a wholly-Canadian API that routes your inference requests to providers meeting Canadian data-residency and sovereignty requirements. Keep your existing OpenAI or Anthropic SDK, change one base URL, and your inference runs inside Canada.

**Website:** [northrouter.ca](https://northrouter.ca) · **Docs:** [northrouter.ca/docs](https://northrouter.ca/docs) · **App:** [app.northrouter.ca](https://app.northrouter.ca) · **API:** `https://api.northrouter.ca/api/v1`

## How it works

1. **Sign up and point your client at us.** Create an account, grab an API key, and change one base URL. No rewrite, no new client library.
2. **We route to a compliant provider.** Each request is matched to a provider that satisfies your chosen bar: global, Canadian tenancy, or full sovereignty.
3. **Inference runs in Canada.** Prompts and completions are processed within Canadian jurisdiction and returned to you.

## Residency policies

Sovereignty and tenancy are not the same thing. North Router forwards requests only to providers that meet your data residency requirements.

| Policy | What it means |
| --- | --- |
| *(none)* | Global models. Models from trusted providers around the world, including the United States. Requests may be processed outside Canada. Provider and region shown for every model. |
| `residency = "domestic"` | Canadian tenancy. Providers hosted in Canada that meet data-residency requirements. Prompts and completions are stored and processed within Canadian borders. |
| `residency = "sovereign"` | Canadian sovereignty. Wholly Canadian-owned and operated providers, independent of foreign ownership, control, or jurisdiction such as the U.S. CLOUD Act. |

## The API

Drop-in and wire-compatible with both the OpenAI API (chat completions and the Responses API) and the Anthropic Messages API. Streaming and tool calling work as-is. Chat, completions, and embeddings, with a per-request residency policy (`domestic`, `sovereign`, `sovereign_model`).

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.northrouter.ca/api/v1",
    api_key="tk-...",
)

resp = client.chat.completions.create(
    model="alibaba/qwen4-35b-a3b",
    messages=[{"role": "user", "content": "Bonjour!"}],
    extra_body={"residency": "sovereign"},  # or "domestic"
)
```

## This organization

Repos here cover the North Router platform and the tooling around it. Open an issue in the relevant repo for bugs or feature requests, or [contact us](https://northrouter.ca/contact) for anything else.

Canadian AI, accessible to everyone.
