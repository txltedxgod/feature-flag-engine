# feature-flag-engine

[English](README.md) · [Українська](README.uk.md)

In-memory потокобезпечний рушій feature-прапорців на **FastAPI** (`flags/api.py`) із детермінованим відсотковим розгортанням через SHA-256 (`enabled` та `rollout_pct`).

---

## Ендпоїнти

- `GET /health` — Перевірка стану сервісу
- `GET /api/v1/flags` — Список налаштованих прапорців
- `PUT /api/v1/flags/{flag_key}` — Створити або оновити прапорець
- `POST /api/v1/evaluate` — Обчислити стан прапорця для ключа сутності

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn flags.api:app --host 0.0.0.0 --port 8000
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
