# event-stream-cdc

[English](README.md) · [Українська](README.uk.md)

In-memory транзакційний outbox та маршрутизатор повторних спроб і черги DLQ (`cdc/engine.py`, `cdc/dlq_router.py`) на **FastAPI**.

---

## Ендпоїнти та межі реалізації

- `POST /api/v1/capture` — Зафіксувати подію в outbox
- `GET /api/v1/stream` — Переглянути зафіксовані й маршрутизовані події

> **Примітка**: Події та черги зберігаються в пам’яті (`CDCEngine`, `DLQRouter`) без зовнішніх залежностей PostgreSQL WAL, Kafka або Redis.

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn cdc.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Тестування та лінтинг

```bash
pip install -r requirements.txt pytest ruff httpx
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
