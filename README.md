# AI Research Assistant

A full-stack research assistant built with FastAPI and React. Submit a topic and watch a three-step agent pipeline (Researcher, Analyst, and Writer) run in real time over Server-Sent Events (SSE). The final report is rendered as Markdown.

The app runs in demo mode without an API key. Set an OpenRouter key to generate responses with a live model.

## Features

- Real-time agent status updates over SSE
- Markdown research report output
- Demo mode that works without external API credentials
- Optional OpenRouter integration
- Configurable backend URL and CORS origins

## Project layout

```text
backend/
  main.py              FastAPI app and agent pipeline
  requirements.txt     Python dependencies
  .env.example         Backend environment template
frontend/
  src/                 React application and components
  package.json         Frontend scripts and dependencies
  vite.config.js       Vite configuration
docker-compose.yml     Production-style local deployment
```

## Run locally

Requirements: Python 3.10+ and Node.js 20.19+ or 22.12+.

### Backend

```bash
cd backend
python -m venv .venv
# macOS/Linux:
source .venv/bin/activate
# Windows PowerShell:
# .venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Optionally copy `.env.example` to `.env` in the `backend` directory and add your OpenRouter key. Without it, the app uses demo responses.

```bash
uvicorn main:app --reload --port 8000
```

The backend health endpoint is available at `http://localhost:8000/health`.

### Frontend

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`. Vite proxies API and event-stream requests to `http://localhost:8000`. To use a different backend URL, set `VITE_API_URL` in `frontend/.env.local` (for example, `VITE_API_URL=https://your-api.example.com`).

## Environment variables

| Variable | Used by | Purpose | Default |
| --- | --- | --- | --- |
| `OPENROUTER_API_KEY` | Backend | Enables live model responses | Demo mode when unset |
| `ALLOWED_ORIGINS` | Backend | Comma-separated allowed browser origins | Local Vite origins |
| `VITE_API_URL` | Frontend | Backend base URL, without a trailing slash | `http://localhost:8000` |

Keep real credentials in local environment files or deployment settings. Do not commit them.

## Deployment with Docker Compose

Docker Compose builds the React app into an Nginx image and runs the FastAPI app as a separate service. Nginx serves the frontend and proxies API requests and SSE streams to the backend on the same origin.

```bash
cp .env.example .env
# Optional: edit .env and set OPENROUTER_API_KEY for live model responses.
docker compose up --build -d
```

Visit `http://localhost:8080`. Both services have health checks, and `/health` is also available through the frontend proxy. To use another host port, set `APP_PORT` in `.env`. Keep `.env` private; it is ignored by Git. The backend runs without a key in demo mode.

For a direct backend deployment, start one Uvicorn worker with `uvicorn main:app --host 0.0.0.0 --port ${PORT:-8000}`. Set `ALLOWED_ORIGINS` to the exact browser origin(s), and set the frontend build variable `VITE_API_URL` to the backend base URL. The backend keeps active SSE job queues in process memory, so use one backend instance and one worker unless job state is moved to shared storage.

For HTTPS on a public host, put the Compose app behind a TLS-enabled reverse proxy or load balancer. Do not expose the backend container directly to the public internet when using the bundled same-origin frontend proxy.
