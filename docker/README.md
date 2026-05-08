# Docker Configuration

Task 1.2 adds infrastructure only:

- PostgreSQL for persistent data
- Redis for pub/sub and cache
- Nginx as the future reverse proxy

Backend, frontend, and AI containers are added in later tasks.

## Run Infrastructure

```bash
docker compose up -d
```

Check services:

```bash
docker compose ps
curl http://localhost:8080/health
```

Stop services:

```bash
docker compose down
```

Delete database volume when you need a clean database:

```bash
docker compose down -v
```

## Current Nginx Behavior

- `/health` returns `nginx ok`
- `/storage/*` serves files from `storage/`
- `/api/*` returns `503` until the FastAPI backend is added in task 1.3
- `/ws/*` returns `503` until the WebSocket backend is added in a later task
