# Barber AI

Учебный чат-бот барбершопа «Бритва» на Python и Gradio. Отвечает на вопросы об услугах и ценах по данным из [knowledge.txt](05-example_bot/knowledge.txt).

## Запуск на Render

Оставьте Root Directory пустым. Используйте ветку `main`.

- Build Command — `pip install -r requirements.txt`
- Start Command — `python 05-example_bot/bot.py`
- В разделе Environment задайте `GOOGLE_API_KEY`. Храните ключ только в настройках сервиса или в локальном файле `.env`.
- По умолчанию используется `gemini-3.5-flash-lite`. Для смены модели задайте `GEMINI_MODEL`.

Для постоянного хранения заявок задайте `DATABASE_URL` для PostgreSQL. Без базы бот пишет в локальный файл, который на бесплатном Render может исчезнуть после перезапуска. Для демонстрации используйте вымышленные данные. Бот не проверяет доступность времени у мастера.

## Локальный запуск

Создайте в корне проекта файл `.env` с переменной `GOOGLE_API_KEY`, затем выполните команды.

```sh
uv venv
uv pip install -r requirements.txt
uv run 05-example_bot/bot.py
```

[Описание учебного примера](05-example_bot/README.md)
