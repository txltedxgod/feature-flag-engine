# feature-flag-engine

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/feature-flag-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/feature-flag-engine/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

In-memory потокобезпечний рушій feature-прапорців на **FastAPI** (`flags/api.py`) із детермінованим відсотковим розгортанням через SHA-256 (`enabled` та `rollout_pct`).

## Ключові особливості

- **Чітка структура на Python** — основні компоненти зосереджені в `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.
- **HTTP API** — надає `4` маршрутів, зокрема `GET /health`.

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
docker-compose.yml
flags/ (__init__.py, api.py, engine.py)
pyproject.toml
requirements.txt
tests/ (test_flags.py)
```

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn flags.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Ендпоїнти API

- `GET /health`
- `GET /api/v1/flags`
- `PUT /api/v1/flags/{flag_key}`
- `POST /api/v1/evaluate`

## Тестування

```bash
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
