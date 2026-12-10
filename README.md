# devlab

devlab is a microservices-based developer analytics and technical skill intelligence platform. It connects GitHub repositories, code-analysis results, developer profiles, skills, learning recommendations, mentorship, notifications, and role-based dashboards in one workspace.

The platform combines a Next.js web application, a NestJS API gateway, NestJS domain services, and a FastAPI/Python code-analysis service. PostgreSQL, MongoDB, Redis, and Apache Kafka provide persistence, caching, analytics storage, and asynchronous event communication.

## Key capabilities

- Developer registration, login, email verification, password recovery, JWT sessions, and Google OAuth
- Developer profiles, role management, mentor availability, avatars, and GitHub integrations
- GitHub repository discovery, synchronization, commit and pull-request analysis, and webhook processing
- Code weakness profiling and repository-level technical skill insights
- Skill catalogs and skill graph data
- LLM-assisted and RAG-based learning recommendations
- Course catalog ingestion, quizzes, mentor requests, scheduling, and session reminders
- In-app notifications, email delivery, Slack support, and Server-Sent Events
- Separate developer, tech-lead, and admin dashboards

## Architecture

```text
Browser / Next.js web client
             |
             | HTTP + SSE
             v
      NestJS API gateway
             |
      TCP and Kafka event routing
             |
  +----------+----------+----------------+
  |          |          |                |
Developer   Skill    Analysis      Recommendation
Service     Service   Service          Service
  |          |          |                |
PostgreSQL MongoDB   MongoDB         PostgreSQL
                           |
                           v
                      NLP/FastAPI
                           |
                       Kafka events

PostgreSQL, MongoDB, Redis, Kafka, Zookeeper
```

| Component | Technology | Default endpoint |
| --- | --- | --- |
| Web client | Next.js 13, React 18, TypeScript, Tailwind CSS | `http://localhost:3000` |
| API gateway | NestJS 10, Swagger, JWT, Kafka, Redis | `http://localhost:3006` |
| Developer service | NestJS, TypeORM, PostgreSQL | TCP `localhost:3001` |
| Skill service | NestJS, Mongoose, MongoDB | `http://localhost:3011` |
| Analysis service | NestJS, Mongoose, MongoDB, Octokit | `http://localhost:3003` |
| Recommendation service | NestJS, TypeORM, PostgreSQL, MongoDB | `http://localhost:3004` |
| Notification service | NestJS, TypeORM, PostgreSQL, SMTP, Slack | `http://localhost:3005` |
| NLP/code analysis | FastAPI, Python 3.11, Kafka | `http://localhost:8000` |
| Kafka UI | Kafka management UI | `http://localhost:8080` |
| Swagger documentation | OpenAPI UI served by the gateway | `http://localhost:3006/docs` |

## Repository layout

```text
devlab-project/
├── api-gateway/                 # Public HTTP API and service orchestration
├── client/web/                  # Next.js web application
├── services/
│   ├── developer-service/       # Profiles, authentication, GitHub integration
│   ├── skill-service/           # Skill records and skill graph
│   ├── analysis-service/        # GitHub/GitLab/commit analysis
│   ├── recommendation-service/  # RAG, mentoring, courses, quizzes
│   ├── notification-service/    # In-app, email, and Slack notifications
│   └── nlp-service/             # Python code weakness analysis
├── shared/
│   ├── types/                   # Shared TypeScript types
│   └── utils/                   # Shared TypeScript utilities
├── infrastructure/
│   ├── postgres/init/           # PostgreSQL initialization
│   └── mongodb/init/            # MongoDB initialization
├── docker-compose.yml           # Local infrastructure and optional SonarQube
├── docker-compose.prod.yml      # Application container topology reference
├── courses.json                 # Importable course catalog
└── sonar-project.properties     # SonarQube source and coverage configuration
```

## Prerequisites

- Node.js 18 or newer
- npm 9 or newer
- Python 3.11
- Docker Desktop or Docker Engine with Compose
- Git

## Local development

### 1. Configure the environment

Copy the sample environment file:

```bash
copy .env.example .env
```

On macOS or Linux:

```bash
cp .env.example .env
```

The application reads configuration from the repository-level `.env` file. Replace development secrets and optional API credentials before running beyond local testing.

Important variables include:

| Variable group | Purpose |
| --- | --- |
| `POSTGRES_*`, `DATABASE_URL` | PostgreSQL connection and application database |
| `MONGODB_*`, `MONGODB_URL` | MongoDB connection and analytics database |
| `REDIS_*`, `REDIS_URL` | Redis cache and session infrastructure |
| `KAFKA_BROKERS`, `KAFKA_*` | Kafka broker and consumer settings |
| `JWT_SECRET`, `JWT_REFRESH_SECRET` | Access and refresh token signing |
| `NEXT_PUBLIC_API_GATEWAY` | Browser URL of the API gateway |
| `GITHUB_*`, `GITLAB_*`, `BITBUCKET_*` | Repository provider integrations |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Google OAuth |
| `GEMINI_API_KEY`, `GROQ_API_KEY` | Recommendation and RAG providers |
| `SMTP_*`, `EMAIL_FROM` | Email delivery |
| `SLACK_*`, `MS_TEAMS_*` | Notification integrations |

`NEXT_PUBLIC_API_GATEWAY` should normally be `http://localhost:3006` in local development. A separate front-end override named `NEXT_PUBLIC_API_GATEWAY_URL` is read by the Google OAuth helper.

### 2. Install dependencies

Install all npm workspaces:

```bash
npm install
```

Create the Python environment and install NLP dependencies:

```bash
python -m venv .venv

# Windows PowerShell
.venv\Scripts\Activate.ps1

# macOS/Linux
source .venv/bin/activate

pip install -r services/nlp-service/requirements.txt
```

### 3. Start infrastructure

```bash
docker compose up -d
```

This starts PostgreSQL, MongoDB, Redis, Zookeeper, Kafka, and Kafka UI.

Check container health and logs with:

```bash
npm run docker:logs
npm run docker:postgres
npm run docker:mongodb
npm run docker:redis
npm run docker:kafka
```

Stop the local infrastructure with:

```bash
npm run docker:down
```

### 4. Start the applications

Start all Node and Python workspaces through Turbo:

```bash
npm run dev
```

Or start the components separately:

```bash
npm run dev:gateway
npm run dev:developer
npm run dev:skill
npm run dev:analysis
npm run dev:recommendation
npm run dev:notification
npm run dev:client
```

The Python NLP service can be started independently:

```bash
cd services/nlp-service
python main.py
```

Useful local URLs:

- Web app: `http://localhost:3000`
- API gateway: `http://localhost:3006`
- Swagger: `http://localhost:3006/docs`
- NLP service: `http://localhost:8000`
- NLP health endpoint: `http://localhost:8000/health`
- Kafka UI: `http://localhost:8080`

## Main API areas

The gateway exposes routes under `/api/v1`:

| Area | Examples |
| --- | --- |
| Authentication | `/api/v1/auth/register`, `/api/v1/auth/login`, `/api/v1/auth/google` |
| Developer profiles | `/api/v1/developers`, `/api/v1/auth/me/profile` |
| GitHub integration | `/api/v1/github/integration`, `/api/v1/github/repositories` |
| Skills | `/api/v1/skills`, `/api/v1/skills/developer/:developerId` |
| Analysis and webhooks | `/api/v1/analysis/commits/:developerId`, `/api/v1/analysis/webhook/github` |
| Recommendations | `/api/v1/recommendations/me`, `/api/v1/recommendations/mentors/available` |
| Notifications | `/api/v1/notifications/me`, `/api/v1/notifications/stream` |
| Administration | `/api/v1/admin/users`, `/api/v1/admin/stats` |
| Health | `/api/v1/health` |

Open Swagger at `/docs` for the complete request and response schema.

## Course catalog ingestion

Import `courses.json` into the MongoDB `course_catalog` collection:

```bash
npm run ingest:courses
```

The repository also includes a recommendation-service course ingestion command:

```bash
cd services/recommendation-service
npm run ingest:courses -- ../../courses.json
```

## Testing

Run JavaScript/TypeScript workspace tests:

```bash
npm test
```

Run coverage for JavaScript/TypeScript workspaces:

```bash
npm run test:cov
```

Run the NLP/Python test suite:

```bash
npm run test:python
```

Generate Python coverage:

```bash
npm run test:python:cov
```

Run a workspace build:

```bash
npm run build
```

Run configured linters:

```bash
npm run lint
```

## SonarQube and code quality

Start the optional SonarQube profile:

```bash
docker compose --profile sonar up -d sonarqube
```

SonarQube is available at `http://localhost:9000`. Generate coverage first, then run the scanner:

```bash
npm run test:cov
npm run test:python:cov
docker compose --profile sonar run --rm sonar-scanner
```

Set `SONAR_TOKEN` in `.env` after creating a token in SonarQube. Scanner settings are centralized in `sonar-project.properties`.

## Production deployment

`docker-compose.prod.yml` describes the production container topology, including the gateway, domain services, NLP service, web client, and infrastructure dependencies. Before deploying, ensure the environment is complete and replace every development credential.

Required production checks:

- Set strong `JWT_SECRET`, `JWT_REFRESH_SECRET`, database passwords, and encryption keys
- Restrict `CORS_ORIGIN` and public API exposure
- Configure the public API URL and OAuth callback URLs
- Configure TLS at the reverse proxy or load balancer
- Configure SMTP, Slack, Git provider webhooks, and LLM credentials
- Use persistent volumes and backups for PostgreSQL and MongoDB
- Review and complete Dockerfiles for every service referenced by the production compose file
- Use secret managers instead of committing `.env` or production credentials

## Operational notes

- Kafka broker access differs between host processes and containers: host tooling commonly uses `localhost:29092`, while containers use `kafka:9092`
- PostgreSQL and MongoDB development synchronization is enabled for services by their development `NODE_ENV`
- The API gateway uses Redis-backed caching/rate-limiting infrastructure and streams notifications through Kafka plus SSE
- Some integrations remain optional and require provider-specific credentials
- Avatar uploads are stored under `api-gateway/uploads/avatars/`
