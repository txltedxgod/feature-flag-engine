# feature-flag-engine

[English](README.md) · [Українська](README.uk.md)

In-memory thread-safe feature flag evaluator exposed via **FastAPI** (`flags/api.py`) using deterministic SHA-256 percentage rollout bucketing (`enabled` and `rollout_pct`).

---

## Endpoints

- `GET /health` — Service health check
- `GET /api/v1/flags` — List configured feature flags
- `PUT /api/v1/flags/{flag_key}` — Create or update a feature flag
- `POST /api/v1/evaluate` — Evaluate a flag for a given entity key

## Quick Start

```bash
pip install -r requirements.txt
uvicorn flags.api:app --host 0.0.0.0 --port 8000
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
