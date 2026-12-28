<div align="center">
  <h1>EasyRoute</h1>
  <p><strong>EasyRoute — AI models at better prices</strong><br>One key — 50 models. API for developers, products and automation.</p>
  <p><a href="https://easyroute.space/go/github"><strong>Get access →</strong></a> · <a href="https://easyroute.space/en/docs">Docs</a> · <a href="https://easyroute.space/en/models">Models</a> · <a href="README.ru.md">Русский</a></p>
</div>

EasyRoute connects AI models from multiple providers through one endpoint and one balance. Keep your existing OpenAI-compatible or Anthropic-compatible client, configure the gateway URL and choose a model.

**Standard pay-as-you-go pricing example (28 December 2026 UTC):** DeepSeek V4.1 Flash, $0.158349 per million input tokens and $0.633398 per million output tokens. No plan, no subscription included; [check current rates](https://easyroute.space/en/pricing) before making requests.

## Quickstart

**Python** — using the official OpenAI SDK (`pip install openai`):

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://api.easyroute.space/v1",
    api_key=os.environ["EASYROUTE_API_KEY"],
)

response = client.chat.completions.create(
    model="deepseek-v4.1-flash",
    messages=[{"role": "user", "content": "Explain HTTP 429 in one sentence."}],
    max_completion_tokens=128,
)
print(response.choices[0].message.content)
```

<details>
<summary><strong>cURL example</strong></summary>

```bash
curl https://api.easyroute.space/v1/chat/completions \
  -H "Authorization: Bearer $EASYROUTE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-v4.1-flash",
    "messages": [{"role":"user","content":"Explain HTTP 429."}],
    "max_completion_tokens": 128
  }'
```

</details>

Use your own restricted API key. Inference is metered; check the [current API rates](https://easyroute.space/en/pricing). Never commit a real key.

## Build with EasyRoute

| Use case | What to integrate |
| --- | --- |
| AI products and SaaS | Chat, generation, customer-facing assistants |
| Business automation | Classify messages, extract structured data, route requests |
| Developer tooling | Existing SDKs, coding clients, multi-model workflows |

The gateway supports streaming, tool calling and structured output where the selected model permits. Browse [model capabilities](https://easyroute.space/en/models). For strict routing, read [model selection and fallback rules](https://easyroute.space/en/docs/models).

<a href="https://easyroute.space/en"><img src="assets/home.jpg" alt="EasyRoute public interface"></a>

## Ecosystem

| Project | Status |
| --- | --- |
| [Models.dev](https://github.com/anomalyco/models.dev/pull/18239) | Provider contribution open for review, not merged |
| [Python & TypeScript examples](https://github.com/easyroute-ai/easyroute-examples) | Local SDK mock tests, MIT |
| [Continue & Cline](https://github.com/easyroute-ai/easyroute-examples/blob/main/IDE.md) | SDK and local mocks; IDE not run |
| [n8n workflow](https://github.com/easyroute-ai/easyroute-examples/blob/main/N8N.md) | CLI import/export and mock runs; human review |
| [Flowise example](https://github.com/easyroute-ai/easyroute-examples/tree/main/examples/flowise) | Static checks only; [upstream wind-down](https://github.com/FlowiseAI/Flowise/discussions/6727) |
| [LangChain / LangGraph](https://github.com/easyroute-ai/easyroute-examples/tree/main/examples/langchain) | 10 local SDK/graph tests passed; no live inference |
| [LlamaIndex](https://github.com/easyroute-ai/easyroute-examples/tree/main/examples/llamaindex) | Local embedding and RAG mock tests passed; no live retrieval quality claim |
| [Vercel AI SDK](https://github.com/easyroute-ai/easyroute-examples/tree/main/examples/vercel-ai-sdk) | 8 local SDK tests passed, including SSE; no live inference |
| [OpenAI Agents SDK](https://github.com/easyroute-ai/easyroute-examples/tree/main/examples/openai-agents) | 6 local real-SDK mock tests passed; no live inference |
| [PydanticAI](https://github.com/easyroute-ai/easyroute-examples/tree/main/examples/pydanticai) | 8 local SDK tests; typed product extraction, no live inference |
| [Haystack](https://github.com/easyroute-ai/easyroute-examples/tree/main/examples/haystack) | 8 local SDK tests; release-note digest, no live inference |
| [Dify provider plugin](https://github.com/easyroute-ai/easyroute-dify) | Public source; local tests passed; Marketplace not submitted |
| [Botpress integration](https://github.com/easyroute-ai/easyroute-botpress) | Public source preview; build/SDK/mock tests; not deployed or listed on Hub |
| [Make integration](https://github.com/easyroute-ai/easyroute-make) | Public source preview; 10 local tests; no Marketplace acceptance claimed |
| [n8n community node](https://github.com/easyroute-ai/n8n-nodes-easyroute) | Public source; lint/build and 4 runtime mocks; not published to npm |

## Resources

[Documentation](https://easyroute.space/en/docs) · [Model catalog](https://easyroute.space/en/models) · [Pricing](https://easyroute.space/en/pricing) · [Telegram app](https://t.me/easyroute24Bot?start=a_github)

<a href="https://easyroute.space/en/docs"><img src="assets/quickstart.jpg" alt="EasyRoute API documentation"></a>

**Support:** support@easyroute.space · [Rules and data](https://easyroute.space/en/docs/rules)

EasyRoute is an independent gateway, not an official partner of the original model providers.
