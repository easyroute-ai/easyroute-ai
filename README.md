<div align="center">
  <img src="assets/easyroute-avatar.png" alt="EasyRoute" width="88">
  <h1>EasyRoute</h1>
  <p><strong>One API key. Multiple AI models.</strong></p>
  <p>AI API gateway for developers, product teams and automation engineers.</p>
  <p><a href="https://easyroute.space/go/github">Get started</a> · <a href="https://easyroute.space/en/docs">Documentation</a> · <a href="README.ru.md">Русский</a></p>
</div>

EasyRoute exposes models from multiple providers through a single gateway. Use your existing OpenAI-compatible or Anthropic-compatible client, switch the endpoint and API key, and select the model you need. Standard API usage is metered against a prepaid balance.

<a href="https://easyroute.space/en"><img src="assets/home.jpg" alt="EasyRoute public English homepage"></a>

## Quickstart

Install the official OpenAI SDK:

```bash
pip install openai
```

Set your own EasyRoute key in the environment, keeping it out of source control.

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://api.easyroute.space/v1",
    api_key=os.environ["EASYROUTE_API_KEY"],
)

response = client.chat.completions.create(
    model="deepseek-v4.1-flash",
    messages=[{"role": "user", "content": "Explain HTTP status 429 in one sentence."}],
    max_completion_tokens=128,
)
print(response.choices[0].message.content)
```

This example requires your own account and key; inference is metered. Check the current [model catalog](https://easyroute.space/en/models) before choosing an ID.

## What the gateway provides

- OpenAI-compatible chat completions and documented Anthropic-compatible access.
- Streaming, tool calling and structured output where supported by the selected model.
- A catalog spanning Claude, GPT, Gemini, DeepSeek, Grok, GLM, Qwen and other model families.
- Published model pricing, request usage, routing and timeout controls.

Check the [routing documentation](https://easyroute.space/en/docs/models) when exact model identity matters. A gateway response can come from an alternative model unless routing is constrained; inspect the returned model and request records.

## Resources

| Resource | Link |
| --- | --- |
| API documentation | [Quickstart and API reference](https://easyroute.space/en/docs) |
| Available models | [Model IDs and capabilities](https://easyroute.space/en/models) |
| Standard API costs | [Current pricing](https://easyroute.space/en/pricing) |
| API access | [Get started](https://easyroute.space/go/github) |
| Telegram app | [Open EasyRoute](https://t.me/easyroute24Bot?start=a_github) |

<a href="https://easyroute.space/en/docs"><img src="assets/quickstart.jpg" alt="EasyRoute public documentation quickstart"></a>

For integration questions, contact support@easyroute.space. For data handling and third-party providers, see [Rules and data](https://easyroute.space/en/docs/rules). EasyRoute is an independent gateway, not an official partner of the original model providers.
