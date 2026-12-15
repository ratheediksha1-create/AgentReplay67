# AgentReplay Web Dashboard

The AgentReplay web dashboard is a Next.js application that connects to the AgentReplay ingest API.

For local development, run the ingest API and web dashboard together in two separate terminals.

## Prerequisites

- Node.js 22+
- npm
- Python 3.11+
- PostgreSQL
- Redis

## 1. Set up the ingest API

From the repository root:

```bash
python3.11 -m venv .venv-ingest
source .venv-ingest/bin/activate
pip install -e "./ingest[dev]"
```

Create the ingest environment file:

```bash
cp ingest/.env.example ingest/.env
```

Make sure PostgreSQL and Redis are running locally.

The default database configuration expects:

- PostgreSQL at `localhost:5432`
- Database: `agentreplay`
- Username: `agentreplay`
- Password: `agentreplay`
- Redis at `localhost:6379`

Create the database with matching credentials if it does not already exist.

In `ingest/.env`, set:

```env
AGENTREPLAY_INGEST_ENVIRONMENT=development
AGENTREPLAY_INGEST_CORS_ORIGINS=http://localhost:3000
AGENTREPLAY_INGEST_VIEWER_SERVICE_TOKEN=your-local-token
```

Use a local development token of your choice. Do not commit real credentials.

Start the ingest API:

```bash
cd ingest
uvicorn app.main:app --reload --port 8000
```

The API will be available at:

http://localhost:8000

Check that it is running:

http://localhost:8000/healthz

## 2. Set up the web dashboard

Open a second terminal at the repository root.

Install frontend dependencies:

```bash
cd web
npm ci
```

Create the frontend environment file:

```bash
cp .env.example .env.local
```

In `web/.env.local`, configure:

```env
INGEST_API_URL=http://localhost:8000
INGEST_SERVICE_TOKEN=your-local-token
```

**Important:** `INGEST_SERVICE_TOKEN` must have exactly the same value as `AGENTREPLAY_INGEST_VIEWER_SERVICE_TOKEN` in `ingest/.env`.

For local sign-in, configure the development login variables from `.env.example` if needed.

Start the dashboard:

```bash
npm run dev
```

The dashboard will be available at:

http://localhost:3000

## 3. Run both services

Keep both terminals running:

| Service | URL |
|---|---|
| Web dashboard | http://localhost:3000 |
| Ingest API | http://localhost:8000 |
| API health check | http://localhost:8000/healthz |

The web dashboard communicates with the ingest API using the server-side `INGEST_API_URL` and `INGEST_SERVICE_TOKEN` environment variables.

## Troubleshooting

- **API connection errors:** Make sure the ingest API is running on port 8000.
- **Authentication errors:** Check that both service-token values match.
- **CORS errors:** Confirm that `http://localhost:3000` is included in `AGENTREPLAY_INGEST_CORS_ORIGINS`.
- **Database errors:** Check that PostgreSQL is running and the database credentials match `ingest/.env`.
- **Redis errors:** Check that Redis is running at the configured URL.

## Additional resources

- [AgentReplay repository](https://github.com/ritankarsaha/AgentReplay)
- [Next.js documentation](https://nextjs.org/docs)
