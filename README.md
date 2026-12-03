# CodeDuel

CodeDuel is a real-time, ranked 1v1 coding-duel web application. Players are
matched by rating, solve the same programming problem under a time limit, and
watch their opponent's submission progress live.

> **Project status:** This repository contains a working academic project and
> deployment configuration. Public free-tier services may sleep, impose limits,
> or change availability; see [Deployment](#deployment).

## Features

- Account signup, login, and session-based authentication
- Elo-style player ratings, rankings, and match history
- Redis-backed rating-aware matchmaking
- Live opponent and battle updates through WebSockets (STOMP/SockJS)
- In-browser Monaco editor with Python, Java, and C++ starter code
- Judge0 sandbox execution against sample and hidden test cases
- Battle countdowns, submission deadlines, and result handling
- Optional AI code-quality feedback after Judge0 accepts a submission
- Responsive lobby, dashboard, battle, and policy pages

Judge0 is authoritative for code execution and correctness. Optional AI review
provides feedback; it does not decide whether a submission passes the tests.

## Technology

| Area | Technologies |
| --- | --- |
| Frontend | React 18, Vite, Tailwind CSS, Monaco Editor |
| Backend | Java 17, Spring Boot, Spring Data JPA, Spring WebSocket |
| Database | PostgreSQL |
| Queue and matchmaking | Redis |
| Code execution | Judge0 CE |
| Optional AI review | OpenRouter or Azure OpenAI |
| Local development | Docker Compose |
| Production options | Vercel, Render, Neon, Upstash |

## Repository layout

```text
.
├── README.md
├── LICENSE
└── codeduel/
    ├── backend/                 # Spring Boot API and WebSocket server
    ├── frontend/                # React/Vite web application
    ├── docker-compose.yml       # Local PostgreSQL, Redis, and Judge0
    ├── docker-compose.production.yml
    ├── DEPLOYMENT.md            # Managed-hosting deployment walkthrough
    └── howToStart.md            # Local development quickstart
```

## Run locally

### Prerequisites

- Git
- Docker Desktop with Docker Compose
- Java 17 or newer
- Node.js 18 or newer and npm

### 1. Get the code and start infrastructure

From the repository root:

```powershell
git clone https://github.com/Aryanplux/CodeDuel.git
cd CodeDuel
cd codeduel
docker compose up -d
docker compose ps
```

Wait for PostgreSQL, Redis, Judge0, and the Judge0 worker to start. The
development Compose file publishes:

- CodeDuel PostgreSQL on `localhost:5433`
- Redis on `localhost:6379`
- Judge0 on `localhost:2358`

The Compose file contains **development-only** database passwords. Do not reuse
them for a public deployment.

### 2. Start the backend

Open another terminal:

```powershell
cd CodeDuel\codeduel\backend
.\mvnw.cmd spring-boot:run
```

The API listens on `http://localhost:8081`. The `DataSeeder` inserts five
example problems the first time the `problems` table is empty.

Optional OpenRouter review: copy `backend/.env.example` to `backend/.env`, add
your own API key and model, and restart the backend. Keep `.env` private; never
commit API keys or place them in frontend variables. AI review is optional.

### 3. Start the frontend

Open a third terminal:

```powershell
cd CodeDuel\codeduel\frontend
npm install
npm run dev
```

Open the Vite URL shown in the terminal, usually
`http://localhost:5173`. The development server proxies `/api` and `/ws` to the
backend at port `8081`.

### Stop local services

Stop the backend and frontend with `Ctrl+C`, then:

```powershell
cd CodeDuel\codeduel
docker compose down
```

To delete the local database volumes as well, use
`docker compose down -v`. This permanently removes local database data.

For the expanded local instructions, see
[codeduel/howToStart.md](codeduel/howToStart.md).

## Environment configuration

### Frontend

The frontend reads these Vite variables at build time:

| Variable | Example | Purpose |
| --- | --- | --- |
| `VITE_API_URL` | `http://localhost:8081/api` | Backend REST API base URL |
| `VITE_WS_URL` | `http://localhost:8081/ws` | Backend SockJS/WebSocket endpoint |

For production, set these in the frontend hosting provider and rebuild. Values
with a `VITE_` prefix are included in browser code and must never contain
secrets.

### Backend

Spring configuration is in `codeduel/backend/src/main/resources`. Common
overrides include:

| Variable | Purpose |
| --- | --- |
| `SPRING_DATASOURCE_URL` | PostgreSQL JDBC URL |
| `SPRING_DATASOURCE_USERNAME` | Database user |
| `SPRING_DATASOURCE_PASSWORD` | Database password |
| `SPRING_DATA_REDIS_HOST` | Redis hostname |
| `SPRING_DATA_REDIS_PORT` | Redis port |
| `SPRING_DATA_REDIS_PASSWORD` | Redis password, if required |
| `SPRING_DATA_REDIS_SSL_ENABLED` | Enable Redis TLS where required |
| `JUDGE0_URL` | Judge0-compatible API base URL |
| `JUDGE0_API_KEY` | Optional Judge0 authentication token |
| `APP_CORS_ALLOWED_ORIGINS` | Comma-separated allowed browser origins |
| `COOKIE_SECURE` | Set secure session cookies over HTTPS |
| `COOKIE_SAME_SITE` | Session cookie SameSite policy |
| `OPENROUTER_API_KEY` | Optional AI-review key |
| `OPENROUTER_MODEL` | Optional OpenRouter model |
| `AZURE_OPENAI_ENDPOINT` | Optional Azure OpenAI endpoint |
| `AZURE_OPENAI_API_KEY` | Optional Azure OpenAI key |
| `AZURE_OPENAI_DEPLOYMENT` | Optional Azure OpenAI deployment |

Use your hosting provider's secret/environment-variable manager for production
credentials. Never commit real keys, database URLs containing passwords, or
private configuration files.

## Tests and production builds

Run backend tests from `codeduel/backend`:

```powershell
.\mvnw.cmd test
```

The Spring application-context test requires its configured PostgreSQL
database to be reachable.

Build the frontend from `codeduel/frontend`:

```powershell
npm run build
```

Run frontend tests:

```powershell
npm test
```

## API overview

The backend API is rooted at `/api`:

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/api/health` | Service health check |
| `POST` | `/api/auth/signup` | Create an account |
| `POST` | `/api/auth/login` | Sign in |
| `GET` | `/api/auth/me` | Get the current session user |
| `POST` | `/api/auth/logout` | Sign out |
| `GET` | `/api/dashboard` | Player stats and recent matches |
| `POST` | `/api/matchmaking/join` | Join the matchmaking queue |
| `POST` | `/api/matchmaking/leave` | Leave the matchmaking queue |
| `GET` | `/api/battles/{battleId}` | Get battle and problem details |
| `POST` | `/api/battles/{battleId}/leave` | Leave an active battle |
| `POST` | `/api/submissions` | Run or submit code |

Real-time updates use the SockJS endpoint `/ws` and STOMP topics for matchmaking
and battle events.

## Deployment

The repository includes configuration for two deployment approaches:

- **Vercel + Render + Neon + Upstash**: convenient managed services; see the
  detailed [deployment guide](codeduel/DEPLOYMENT.md).
- **Docker Compose + Caddy**: self-host the backend, frontend, PostgreSQL,
  Redis, and Judge0 on a server with a public IP and domain.

Free plans have limitations. Render services can sleep when idle, public
Judge0 endpoints can rate-limit requests, and managed database/Redis plans have
usage caps. Test login cookies, WebSockets, matchmaking, and submissions on the
actual deployed URLs before inviting users. For reliable code execution, use a
maintained Judge0 deployment or a provider plan with suitable limits.

## Security notes

- Passwords are stored as BCrypt hashes; the original password cannot be
  recovered from the database.
- Do not log, commit, or share passwords, session cookies, API keys, or database
  credentials.
- Use HTTPS and a restricted `APP_CORS_ALLOWED_ORIGINS` value in production.
- Do not expose PostgreSQL, Redis, or a self-hosted Judge0 service publicly
  without appropriate network and authentication controls.
- The Compose credentials are for local development only.

## License

This project is distributed under the MIT License. See [LICENSE](LICENSE).
