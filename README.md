# tempops

**Commercial Gantt workspace with dependency tracking, realtime collaboration, and deterministic schedule-risk analysis.**

tempops combines a high-density Next.js Gantt canvas with an async FastAPI backend, WebSocket room updates, automation rules, and project health diagnostics.

---

## Architecture & Capabilities

- **Gantt Canvas & Analytics (`frontend/`)**: Interactive timeline grid, dependency tracking, task side panel, reports dashboard (`Recharts`), `TanStack Query`, and `Zustand` state stores.
- **Async REST & WebSockets (`backend/app/routers/`)**:
  - Auth & RBAC (`/api/v1/auth/*`, JWT + Argon2 + optional Google OAuth)
  - Projects, Tasks, Dependencies & Gantt (`/api/v1/projects`, `/tasks`, `/dependencies`, `/gantt`)
  - Realtime collaboration rooms (`/ws/projects/{project_id}`)
  - Workflow automation, audit logs, templates & global search (`/workflow`)
  - Deterministic Schedule-Risk ML Analyzer (`/ml/projects/{project_id}/analysis`) flagging blocked dependencies, overdue milestones, and execution health (`healthy` / `watch` / `critical`)
  - Async AI job & WBS breakdown scaffolding (`/ai/jobs`, `/ai/breakdown`, `/ai/nl-to-gantt`)

---

## Tech Stack

| Layer | Stack |
| :--- | :--- |
| **Frontend** | Next.js 16, React 19, TypeScript, TanStack Query, Zustand, Recharts |
| **Backend** | FastAPI, SQLAlchemy 2 (Async), Pydantic v2, Alembic, SlowAPI, Argon2 |
| **Data & Queue** | SQLite (dev) / PostgreSQL 16 (prod), Redis 7, RabbitMQ |
| **Deployment** | Docker Compose (`tempops-db`, `tempops-redis`, `tempops-rabbitmq`, `tempops-api`, `tempops-web`) |

---

## Local Development

### Option 1: Docker Compose
```bash
docker compose up --build -d
docker compose ps
```
Frontend runs on `http://localhost:3000` and API docs on `http://localhost:8000/docs`.

### Option 2: Run Services Locally

**Backend:**
```bash
cd backend
pip install -r requirements.txt
python seed_data.py
uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

**Frontend:**
```bash
cd frontend
npm install
npm run dev
```
Open `http://localhost:3005`. Recommended `frontend/.env.local`:
```env
TEMPOPS_API_ORIGIN=http://127.0.0.1:8000
NEXT_PUBLIC_API_URL=/api/v1
NEXT_ALLOWED_DEV_ORIGINS=localhost:3005,127.0.0.1:3005
```

> Change seeded credentials (`admin` / `adminpass123`, `user` / `userpass123`) and `SECRET_KEY` before deploying beyond local development.

---

## Verification

```bash
# Backend syntax check
cd backend && python -m compileall app

# Frontend typecheck, lint & production build
cd frontend && npm run lint && npm run build
```

See also [backend/README.md](backend/README.md) and [frontend/README.md](frontend/README.md).
