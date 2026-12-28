<div align="center">
  <img src="assets/easyroute-avatar.png" alt="EasyRoute" width="88">
  <h1>EasyRoute</h1>
  <p><strong>Один API-ключ. Модели разных поставщиков.</strong></p>
  <p>AI API-шлюз для разработчиков, продуктовых команд и автоматизации.</p>
  <p><a href="https://easyroute.space/go/github">Начать работу</a> · <a href="https://easyroute.space/en/docs">Документация</a> · <a href="README.md">English</a></p>
</div>

EasyRoute предоставляет доступ к моделям нескольких поставщиков через единый API. Используйте привычный OpenAI- или Anthropic-совместимый клиент: укажите адрес шлюза, ключ и нужную модель. Стандартный API оплачивается по фактическому использованию из пополненного баланса.

<a href="https://easyroute.space/en"><img src="assets/home.jpg" alt="Публичная англоязычная главная страница EasyRoute"></a>

## Быстрый старт

Установите официальный SDK OpenAI:

```bash
pip install openai
```

Сохраните собственный ключ EasyRoute в переменной окружения, не в репозитории.

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://api.easyroute.space/v1",
    api_key=os.environ["EASYROUTE_API_KEY"],
)

response = client.chat.completions.create(
    model="deepseek-v4.1-flash",
    messages=[{"role": "user", "content": "Объясни код HTTP 429 одним предложением."}],
    max_completion_tokens=128,
)
print(response.choices[0].message.content)
```

Для выполнения примера нужны аккаунт и ключ. Генерация тарифицируется. Актуальные идентификаторы моделей приведены в [каталоге](https://easyroute.space/en/models).

## Возможности шлюза

- OpenAI-совместимый API чата и документированная совместимость с Anthropic SDK.
- Потоковые ответы, вызовы инструментов и структурированный вывод для моделей, поддерживающих эти возможности.
- Модели семейств Claude, GPT, Gemini, DeepSeek, Grok, GLM, Qwen и других.
- Публичные тарифы, учёт запросов и токенов, настройки маршрутизации и тайм-аутов.

Если важно, какая именно модель ответила, ознакомьтесь с [правилами маршрутизации](https://easyroute.space/en/docs/models). Без ограничений маршрута ответ может вернуть альтернативная модель; проверяйте идентификатор в ответе и журнал запросов.

## Полезные ссылки

| Ресурс | Ссылка |
| --- | --- |
| Документация API | [Быстрый старт и справочник](https://easyroute.space/en/docs) |
| Модели | [Идентификаторы и возможности](https://easyroute.space/en/models) |
| Стандартный API | [Актуальные тарифы](https://easyroute.space/en/pricing) |
| Доступ к API | [Начать работу](https://easyroute.space/go/github) |
| Приложение Telegram | [Открыть EasyRoute](https://t.me/easyroute24Bot?start=a_github) |

<a href="https://easyroute.space/en/docs"><img src="assets/quickstart.jpg" alt="Публичная страница документации EasyRoute"></a>

По вопросам интеграции: support@easyroute.space. Обработка данных и участие сторонних поставщиков описаны в [правилах сервиса](https://easyroute.space/en/docs/rules). EasyRoute — независимый шлюз, не официальный партнёр разработчиков исходных моделей.
