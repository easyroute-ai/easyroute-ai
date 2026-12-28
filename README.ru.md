<div align="center">
  <h1>EasyRoute</h1>
  <p><strong>EasyRoute — сервис выгодных ИИ-моделей</strong><br>Один ключ — 50 моделей. API для разработчиков, продуктов и автоматизации.</p>
  <p><a href="https://easyroute.space/go/github"><strong>Начать работу →</strong></a> · <a href="https://easyroute.space/en/docs">Документация</a> · <a href="https://easyroute.space/en/models">Модели</a> · <a href="README.md">English</a></p>
</div>

EasyRoute объединяет модели разных поставщиков в одном API с единым балансом. Используйте привычный OpenAI- или Anthropic-совместимый клиент: настройте адрес шлюза и выберите модель.

**Пример стандартной оплаты по потреблению (28 декабря 2026, UTC):** DeepSeek V4.1 Flash — $0,158349 за миллион входных и $0,633398 за миллион выходных токенов. Тариф «Без плана», без учёта подписки; [проверьте текущие цены](https://easyroute.space/en/pricing) перед запросами.

## Быстрый старт

**Python** — официальный SDK OpenAI (`pip install openai`):

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://api.easyroute.space/v1",
    api_key=os.environ["EASYROUTE_API_KEY"],
)

response = client.chat.completions.create(
    model="deepseek-v4.1-flash",
    messages=[{"role": "user", "content": "Объясни HTTP 429 одним предложением."}],
    max_completion_tokens=128,
)
print(response.choices[0].message.content)
```

<details>
<summary><strong>Пример cURL</strong></summary>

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

Используйте собственный ограниченный API-ключ. Генерация тарифицируется, см. [актуальные цены API](https://easyroute.space/en/pricing). Не сохраняйте настоящий ключ в репозитории.

## Что можно создавать

| Сценарий | Применение |
| --- | --- |
| AI-продукты и SaaS | Чаты, генерация, клиентские ассистенты |
| Автоматизация бизнеса | Классификация обращений, извлечение данных, маршрутизация запросов |
| Инструменты разработчика | SDK, coding-клиенты, сценарии с несколькими моделями |

Потоковые ответы, инструменты и структурированный вывод доступны для поддерживающих их моделей. Подробности в [каталоге](https://easyroute.space/en/models). Для строгой маршрутизации см. [выбор модели и правила резервных маршрутов](https://easyroute.space/en/docs/models).

<a href="https://easyroute.space/en"><img src="assets/home.jpg" alt="Публичный интерфейс EasyRoute"></a>

## Экосистема

| Проект | Статус |
| --- | --- |
| [Models.dev](https://github.com/anomalyco/models.dev/pull/18239) | Изменение отправлено на проверку, пока не принято |
| [Примеры Python и TypeScript](https://github.com/easyroute-ai/easyroute-examples) | Локальные mock-тесты SDK, MIT |
| [Continue и Cline](https://github.com/easyroute-ai/easyroute-examples/blob/main/IDE.ru.md) | Проверки SDK и локального mock, без запуска IDE |
| [Сценарий n8n](https://github.com/easyroute-ai/easyroute-examples/blob/main/N8N.md) | CLI импорт/экспорт и mock-запуски; ручная проверка |
| [Пример Flowise](https://github.com/easyroute-ai/easyroute-examples/tree/main/examples/flowise) | Только статические проверки; [прекращение активной поддержки](https://github.com/FlowiseAI/Flowise/discussions/6727) |
| [LangChain / LangGraph](https://github.com/easyroute-ai/easyroute-examples/tree/main/examples/langchain) | 10 локальных тестов SDK и графа; без реальных запросов |
| [LlamaIndex](https://github.com/easyroute-ai/easyroute-examples/tree/main/examples/llamaindex) | Локальные mock-тесты эмбеддингов и RAG; без оценки реального качества поиска |
| [Vercel AI SDK](https://github.com/easyroute-ai/easyroute-examples/tree/main/examples/vercel-ai-sdk) | 8 локальных тестов SDK, включая SSE; без реальных запросов |
| [OpenAI Agents SDK](https://github.com/easyroute-ai/easyroute-examples/tree/main/examples/openai-agents) | 6 локальных mock-тестов реального SDK; без генерации на API |
| [PydanticAI](https://github.com/easyroute-ai/easyroute-examples/tree/main/examples/pydanticai) | 8 локальных тестов SDK; структурированное извлечение, без реальных запросов |
| [Haystack](https://github.com/easyroute-ai/easyroute-examples/tree/main/examples/haystack) | 8 локальных тестов SDK; сводка изменений, без реальных запросов |
| [Плагин Dify](https://github.com/easyroute-ai/easyroute-dify) | Исходники открыты; локальные тесты прошли; заявка в Marketplace не отправлена |
| [Интеграция Botpress](https://github.com/easyroute-ai/easyroute-botpress) | Открытые исходники preview, сборка и SDK/mock-тесты; нет развёртывания или публикации в Hub |
| [Интеграция Make](https://github.com/easyroute-ai/easyroute-make) | Открытые исходники preview, 10 локальных тестов; без заявления о публикации в Marketplace |
| [Community node n8n](https://github.com/easyroute-ai/n8n-nodes-easyroute) | Открытые исходники; lint/build и 4 runtime mock-теста; в npm не опубликован |

## Ресурсы

[Документация](https://easyroute.space/en/docs) · [Каталог моделей](https://easyroute.space/en/models) · [Цены](https://easyroute.space/en/pricing) · [Приложение Telegram](https://t.me/easyroute24Bot?start=a_github)

<a href="https://easyroute.space/en/docs"><img src="assets/quickstart.jpg" alt="Документация API EasyRoute"></a>

**Поддержка:** support@easyroute.space · [Правила и обработка данных](https://easyroute.space/en/docs/rules)

EasyRoute — независимый шлюз, не официальный партнёр разработчиков исходных моделей.
