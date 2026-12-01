# Своя локальная AI-лаборатория: от RAG до генерации видео

Материалы к докладу Руслана Гайнанова (`@gainanovrus`) в рамках бигтех-пар **Т1 ЛАМПА Джуниор** в УрФУ (Екатеринбург, ноябрь 2026).

## Материалы онлайн

- Главная страница: <https://urfu-junior.gainanov.pro/>
- Презентация (`slides.pdf`): <https://urfu-junior.gainanov.pro/slides>
- Справочник софта и стека (`index.html`): <https://urfu-junior.gainanov.pro/soft>
- Демо AI в браузере (WASM, CPU без GPU): <https://browser-ai-demo.t1gpu.eu.cc/#chat>

## Содержание доклада

- **Зачем запускать LLM локально:** ограничения и лимиты облачных подписок, приватность и риски утечек данных, контроль над поведением моделей (включая abliterated-модели).
- **Софтовый стек:** чат-фронтенды (Open WebUI, LibreChat, AnythingLLM), кодинг-агенты (`omp.sh`, `orca ide`, `opencode`), голосовой конвейер (WhisperX, faster-whisper, NVIDIA Parakeet, Senko, pyannote), обработка документов и OCR (Docling, Stirling-PDF, OfficeCLI, PaddleOCR, RapidOCR), векторные БД (Qdrant, Postgres с `pgvector`, Meilisearch, OpenSearch).
- **Выбор моделей под задачи:** текст и агенты, embedding и rerank, речь (ASR, VAD, TTS, S2S), vision (VLM, OCR, детекция и сегментация), генерация медиа (изображения, видео, музыка) и guardrails.
- **Железо и рекомендации:** четыре ценовые категории от ультрабюджета до enterprise и ориентиры по выбору конфигурации для одного пользователя, небольшой команды и корпоративного контура.

## Структура репозитория

| Файл / каталог                 | Назначение                                                                    |
| :----------------------------- | :---------------------------------------------------------------------------- |
| `landing.html`                 | Корневая страница (`/`) с кнопками перехода к презентации, справочнику и демо |
| `index.html`                   | Интерактивный справочник инструментов и лицензий (публикуется на `/soft`)     |
| `slides.pdf`                   | Презентация доклада в формате PDF (публикуется на `/slides`)                  |
| `slides.html`                  | Страница-редирект с `/slides` на `slides.pdf`                                 |
| `.github/workflows/deploy.yml` | GitHub Actions workflow для сборки и публикации сайта в GitHub Pages          |

## Публикация

Деплой на домен `urfu-junior.gainanov.pro` выполняется автоматически через GitHub Actions (`.github/workflows/deploy.yml`) при пуше в ветку `main` или вручную через `workflow_dispatch`.
