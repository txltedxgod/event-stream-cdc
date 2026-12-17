# event-stream-cdc

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/event-stream-cdc/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/event-stream-cdc/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

In-memory транзакційний outbox та маршрутизатор повторних спроб і черги DLQ (`cdc/engine.py`, `cdc/dlq_router.py`) на **FastAPI**.

## Ключові особливості

- **Чітка структура на Python** — основні компоненти зосереджені в `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.
- **HTTP API** — надає `2` маршрутів, зокрема `POST /api/v1/capture`.

---

## Архітектура

```mermaid
flowchart LR
    CLI[Клієнт / HTTP] --> API[FastAPI / Точка входу]
    API --> SVC[Основна логіка та сховище]
```

## Структура проєкту

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
Dockerfile
assets/ (demo.gif, demo.mp4)
cdc/ (__init__.py, api.py, dlq_router.py, engine.py)
docker-compose.yml
pyproject.toml
requirements.txt
tests/ (conftest.py, test_cdc.py, test_dlq.py)
```

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn cdc.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Ендпоїнти API

- `POST /api/v1/capture`
- `GET /api/v1/stream`

## Тестування

```bash
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
