<div align="center">
  <h1>EasyRoute</h1>
  <p><strong>One key — 50 models</strong><br>AI API gateway for developers, products and automation.</p>
  <p><a href="https://easyroute.space/go/github"><strong>Get access →</strong></a> · <a href="https://easyroute.space/en/docs">Docs</a> · <a href="https://easyroute.space/en/models">Models</a> · <a href="README.ru.md">Русский</a></p>
</div>

EasyRoute connects AI models from multiple providers through one endpoint and one balance. Keep your existing OpenAI-compatible or Anthropic-compatible client, configure the gateway URL and choose a model.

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
| [Python & TypeScript examples](https://github.com/easyroute-ai/easyroute-examples) | Tested starter clients, MIT |
| [Dify provider plugin](https://github.com/easyroute-ai/easyroute-dify) | Public source; local tests passed, Marketplace review not submitted |

## Resources

[Documentation](https://easyroute.space/en/docs) · [Model catalog](https://easyroute.space/en/models) · [Pricing](https://easyroute.space/en/pricing) · [Telegram app](https://t.me/easyroute24Bot?start=a_github)

<a href="https://easyroute.space/en/docs"><img src="assets/quickstart.jpg" alt="EasyRoute API documentation"></a>

**Support:** support@easyroute.space · [Rules and data](https://easyroute.space/en/docs/rules)

EasyRoute is an independent gateway, not an official partner of the original model providers.
