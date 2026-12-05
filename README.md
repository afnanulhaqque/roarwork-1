# The Roarworks

The Roarworks is a coworking and podcast-space website with a React frontend and a FastAPI backend. The backend provides authentication, bookings, workspace offerings, blog posts, team and partner content, and administration APIs.

## Requirements

- Python 3.10 or later
- Node.js and npm
- PowerShell on Windows (commands below use the repository's existing `.venv`)

## Run locally on Windows

### Backend

From the repository root, install the backend dependencies into the workspace virtual environment:

```powershell
.\.venv\Scripts\python.exe -m pip install -r backend\requirements.txt
```

Start the API from the `backend` directory. Starting there makes the default SQLite database resolve to `backend\roarworks.db`.

```powershell
Set-Location backend
..\.venv\Scripts\python.exe -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

On startup, the API creates any missing database tables and seeds initial demo data. Redis is optional for local development; when it is unavailable, the backend uses an in-memory cache and rate limiter.

Useful backend URLs:

- Health check: <http://127.0.0.1:8000/health>
- Interactive API docs: <http://127.0.0.1:8000/docs>
- OpenAPI schema: <http://127.0.0.1:8000/api/v1/openapi.json>

### Frontend

Open a second PowerShell terminal from the repository root:

```powershell
Set-Location frontend
npm install
npm run dev
```

Vite serves the frontend at <http://localhost:5173> and proxies `/api` requests to the backend at `http://localhost:8000`. To use a different API base URL, set `VITE_API_BASE_URL` in the frontend environment (the default is `/api/v1`).

## Configuration

The backend reads optional environment variables (or values in `backend\.env` when started from the backend directory):

| Variable | Default | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | `sqlite+aiosqlite:///./roarworks.db` | SQLAlchemy database connection |
| `REDIS_URL` | `redis://localhost:6379/0` | Redis cache and rate-limit storage |
| `SECRET_KEY` | Development-only key in `backend/app/core/config.py` | JWT signing key |
| `ADMIN_EMAIL` | `info@theroarworks.com` | Notification recipient |

Set a unique `SECRET_KEY` and secure credentials before deploying. The seeded account passwords can be set with environment variables; never use the local development defaults on a public server.

## Deploy a demo on an Ubuntu VPS

The Docker Compose setup runs the React site, FastAPI backend, PostgreSQL, Redis, and Caddy. Caddy provides HTTPS automatically once your domain points to the VPS. The demo content and three demo accounts are seeded on the first database startup.

### 1. Prepare the VPS and DNS

Use an Ubuntu VPS. Install Docker Engine and the Docker Compose plugin using [Docker's Ubuntu instructions](https://docs.docker.com/engine/install/ubuntu/), then confirm `sudo docker compose version` works. Create an `A` record for your domain (for example, `demo.example.com`) pointing to the VPS public IP. Allow inbound TCP ports `22`, `80`, and `443` in the VPS firewall/provider firewall.

### 2. Get the code and configure secrets

Clone this repository on the VPS, then enter its directory:

```bash
git clone YOUR_REPOSITORY_URL roarworks
cd roarworks
cp .env.example .env
openssl rand -hex 32
```

Run `openssl rand -hex 32` separately for the PostgreSQL password, JWT secret, and each demo account password. Edit `.env` with `nano .env`: set `DOMAIN` to your real domain and replace every `CHANGE_ME_...` placeholder with its own generated value. Keep `.env` private and never commit it.

### 3. Start the demo

```bash
sudo docker compose up -d --build
sudo docker compose ps
sudo docker compose logs -f backend
```

Open `https://YOUR_DOMAIN`. Caddy obtains and renews the TLS certificate automatically, provided DNS is correct and ports 80/443 are reachable. The site proxies `/api/*` to FastAPI; PostgreSQL data is kept in the `postgres_data` Docker volume.

### 4. Sign in to the demo admin

The seeded demo accounts are `admin@roarworks.com`, `manager@roarworks.com`, and `staff@roarworks.com`. Their passwords are the values you set in `.env` (`ADMIN_DEFAULT_PASSWORD`, `MANAGER_DEFAULT_PASSWORD`, and `STAFF_DEFAULT_PASSWORD`). Set these before the first start. The seed only creates these users if the admin account does not already exist, so changing the environment values later does not change existing passwords.

For logs or a restart:

```bash
sudo docker compose logs -f
sudo docker compose restart
```

For code updates, pull the new revision and rebuild:

```bash
git pull
sudo docker compose up -d --build
```

Back up the PostgreSQL volume before any destructive maintenance. `docker compose down` stops the services but preserves the database volume; do not use `docker compose down -v` unless you intend to delete the demo database.

## Tests

Run the backend tests from the repository root:

```powershell
.\.venv\Scripts\python.exe -m pytest backend\tests
```

## Project layout

```text
backend/    FastAPI application, SQLAlchemy models, seed data, and tests
frontend/   React, TypeScript, and Vite application
vercel.json Deployment routing configuration
```
