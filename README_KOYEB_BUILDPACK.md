# Koyeb Buildpack — FIXED (Procfile in repo root)

This assumes your app lives at `qenani_client_db_app/app.py` and exposes `app = FastAPI(...)`.
Place **both** files in your GitHub repo **root** (same level as the folder `qenani_client_db_app/`).

## Steps (Buildpack, no Docker)
1) Copy `Procfile` and `requirements.txt` to the **repo root**.
2) Commit & push to GitHub.
3) In Koyeb:
   - Source: From Git
   - Build Mode: Buildpack (Python)
   - Root directory: **leave empty** (repo root)
   - Start command: **leave empty** (Procfile is used)
   - Health check path: **/**
   - (Optional env) CLIENTS_DB_PATH=/tmp/clients.db, UVICORN_WORKERS=2
4) Deploy. The service should start without 'Could not import module "app"' now.

If your file is different, adapt the Procfile:
- If it's `backend/app.py` → `web: uvicorn backend.app:app --host 0.0.0.0 --port $PORT`
- If it's `main.py` in root → `web: uvicorn main:app --host 0.0.0.0 --port $PORT`
