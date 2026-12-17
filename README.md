# event-stream-cdc

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/event-stream-cdc/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/event-stream-cdc/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

In-memory transactional outbox and progressive retry / Dead-Letter Queue (DLQ) event router (`cdc/engine.py`, `cdc/dlq_router.py`) exposed via **FastAPI**.

## Highlights

- **Focused Python codebase** — structured around `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Automated verification** — includes local checks and GitHub Actions CI.
- **HTTP API** — exposes `2` documented route(s) including `POST /api/v1/capture`.

---

## Architecture

```mermaid
flowchart LR
    CLI[Client / HTTP] --> API[FastAPI / App Entrypoint]
    API --> SVC[Core Logic & Storage]
```

## Project layout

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

## Quick start

```bash
pip install -r requirements.txt
uvicorn cdc.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## API endpoints

- `POST /api/v1/capture`
- `GET /api/v1/stream`

## Testing

```bash
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
