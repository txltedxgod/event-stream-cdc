# event-stream-cdc

[English](README.md) · [Українська](README.uk.md)

In-memory transactional outbox and progressive retry / Dead-Letter Queue (DLQ) event router (`cdc/engine.py`, `cdc/dlq_router.py`) exposed via **FastAPI**.

---

## Endpoints & Scope

- `POST /api/v1/capture` — Capture an event into the outbox
- `GET /api/v1/stream` — Inspect captured and routed events

> **Note**: Events and retry queues are stored in memory (`CDCEngine`, `DLQRouter`) without external PostgreSQL WAL, Kafka, or Redis dependencies.

## Quick Start

```bash
pip install -r requirements.txt
uvicorn cdc.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Testing & Linting

```bash
pip install -r requirements.txt pytest ruff httpx
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
