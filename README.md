AgentWatch

Open-source observability and debugging platform for AI agents.

Monitor, trace, debug and optimize your AI agents. Understand every LLM call, tool execution, token consumption, error and execution cost — all in one dashboard.

<p align="center">Open Source · Self-Hosted · Developer First

</p><p align="center">"Documentation" (docs/) · "Installation" (#-installation) · "Quick Start" (#-quick-start) · "Roadmap" (#-roadmap) · "Contributing" (CONTRIBUTING.md)

</p>---

What is AgentWatch?

AgentWatch is an open-source AI agent monitoring and observability platform designed to help developers understand what happens inside their AI applications.

As AI agents become more complex, debugging them becomes increasingly difficult.

A single agent execution might involve:

- Multiple LLM requests.
- External API calls.
- Tool executions.
- Database queries.
- Retrieval operations.
- Multiple agent interactions.
- Hundreds or thousands of tokens.

Without proper observability, developers struggle to understand execution failures, performance bottlenecks and unexpected AI costs.

AgentWatch solves this problem by providing a unified monitoring and debugging experience for AI agents.

Product Preview

«Dashboard screenshots and live product previews will be added as the interface is implemented.»

<!-- Add actual screenshots when available.
<p align="center">
  <img src="docs/assets/dashboard.png" width="90%" alt="AgentWatch dashboard"/>
</p>
-->Features

AgentWatch is being developed around the following capabilities.

Feature| Description| Status
Trace monitoring| Monitor complete AI agent executions| Planned
Span visualization| Inspect nested agent operations| Planned
LLM monitoring| Track model requests and responses| Planned
Token analytics| Monitor input and output tokens| Planned
Cost analytics| Estimate model execution costs| Planned
Error monitoring| Inspect failed executions| Planned
Execution timeline| Visualize execution duration| Planned
Trace comparison| Compare two agent executions| Planned
Execution replay| Inspect historical execution steps| Planned
Python SDK| Instrument Python AI applications| Planned
TypeScript SDK| Instrument TypeScript applications| Planned
Self-hosting| Deploy using Docker Compose| Planned
Alert management| Configure monitoring notifications| Planned

Features will be marked as implemented only after their functionality and tests are verified.

---

Why AgentWatch?

Traditional application monitoring tools are not always sufficient for understanding AI agent behavior.

AgentWatch focuses on the execution structure of AI applications.

Problem| AgentWatch solution
Unknown agent execution behavior| Distributed tracing
Difficult debugging| Span-level inspection
Unexpected AI costs| Token and cost analytics
Slow agent executions| Latency monitoring
Failed tool operations| Error monitoring
Complex agent workflows| Nested execution visualization
Difficult historical debugging| Trace inspection and comparison

Architecture

AgentWatch uses an API-first, modular architecture.

       AI Applications
              |
       Python SDK
      TypeScript SDK
              |
       OpenTelemetry
              |
         OTLP Export
              |
              v
       FastAPI Backend
              |
    Authentication & Validation
              |
         Redis Queue
              |
              v
       Background Worker
              |
              v
         PostgreSQL
              |
         Analytics API
              |
              v
       Next.js Dashboard

Technology Stack

Layer| Technology
Frontend| Next.js, React, TypeScript
Styling| Tailwind CSS, shadcn/ui
Backend| Python, FastAPI
Database| PostgreSQL
Queue| Redis
Background jobs| Celery or equivalent
Instrumentation| OpenTelemetry
AI conventions| OpenInference
Charts| Recharts
Deployment| Docker, Docker Compose
Testing| pytest, Playwright

---

Installation

Prerequisites

Install the following tools:

- Git
- Docker
- Docker Compose
- Python 3.12+
- Node.js 20+
- npm
- PostgreSQL (optional for local development outside Docker)
- Redis (optional for local development outside Docker)

1. Clone the repository

git clone https://github.com/YOUR_USERNAME/agentwatch.git

cd agentwatch

Replace "YOUR_USERNAME" with the actual GitHub organization or account after publishing the repository.

2. Configure environment variables

cp .env.example .env

Configure the environment variables.

APP_ENV=development
APP_SECRET_KEY=replace-with-a-secure-random-secret

DATABASE_URL=postgresql+asyncpg://agentwatch:agentwatch@postgres:5432/agentwatch

REDIS_URL=redis://redis:6379/0

API_BASE_URL=http://localhost:8000
DASHBOARD_URL=http://localhost:3000

CORS_ORIGINS=http://localhost:3000

TELEMETRY_RETENTION_DAYS=30

ENABLE_INPUT_CAPTURE=true
ENABLE_OUTPUT_CAPTURE=true

LOG_LEVEL=INFO

Use generated credentials and secure secrets for any shared or production deployment. The values above are development examples only.

3. Start AgentWatch

docker compose up -d --build

4. Access the application

Service| URL
Dashboard| http://localhost:3000
Backend API| http://localhost:8000
API documentation| http://localhost:8000/docs
Health check| http://localhost:8000/health

The URLs become available once the corresponding application services have been implemented and started successfully.

---

Quick Start

The following example demonstrates the intended developer experience for AgentWatch.

Python SDK

Install the SDK:

pip install agentwatch

Initialize AgentWatch:

from agentwatch import AgentWatch

watch = AgentWatch(
    api_key="YOUR_PROJECT_API_KEY",
    endpoint="http://localhost:8000"
)

Instrument an AI agent:

@watch.trace(name="research-agent")
def research_agent(query):

    with watch.span("web-search", type="tool"):
        results = search_web(query)

    with watch.span("analysis", type="llm"):
        answer = analyze(results)

    return answer

Run the application:

python main.py

Once the SDK and backend are implemented and configured, the execution should appear in the AgentWatch dashboard.

TypeScript SDK

Install:

npm install @agentwatch/sdk

Initialize:

import { AgentWatch } from "@agentwatch/sdk";

const watch = new AgentWatch({
  apiKey: process.env.AGENTWATCH_API_KEY!,
  endpoint: "http://localhost:8000"
});

Instrument an agent:

const result = await watch.trace(
  "research-agent",
  async (span) => {

    const results = await searchWeb();

    span.setAttribute(
      "agent.search.results",
      results.length
    );

    return analyze(results);
  }
);

These examples define the intended SDK interface. They should be considered implementation targets until the corresponding packages are released.

---

Dashboard Modules

1. Overview

The main dashboard will provide:

- Total executions.
- Successful executions.
- Failed executions.
- Success rate.
- Average latency.
- P95 latency.
- Total token consumption.
- Estimated AI cost.
- Execution volume charts.
- Recent executions.

2. Trace Explorer

Inspect individual AI agent executions.

Each trace provides:

- Trace ID.
- Agent name.
- Execution status.
- Start and end time.
- Total duration.
- Token consumption.
- Estimated cost.
- Nested spans.

3. Span Visualization

Inspect the internal operations of an AI agent.

Supported span categories:

- Agent.
- LLM.
- Tool.
- Retrieval.
- Embedding.
- Chain.
- Task.
- Custom operations.

4. Cost Analytics

Understand AI spending through:

- Model-specific costs.
- Input token costs.
- Output token costs.
- Cached token costs where available.
- Cost trends.
- Project-level spending.

Cost estimates will use versioned model pricing and will identify unknown or estimated values explicitly.

5. Error Monitoring

Identify and investigate:

- Failed model requests.
- Tool execution errors.
- Agent exceptions.
- Timeouts.
- Repeated failures.

6. Execution Comparison

Compare different agent executions to understand:

- Performance differences.
- Token usage differences.
- Model behavior.
- Execution paths.
- Errors.
- Cost differences.

7. Execution Replay

Inspect historical agent executions step by step.

The initial implementation will be read-only. Re-execution capabilities, if introduced later, must require explicit user action and safeguards against repeating external side effects.

---

API

The backend will expose versioned REST endpoints.

Base URL:

http://localhost:8000/api/v1

Authentication

POST /auth/register
POST /auth/login
POST /auth/refresh
POST /auth/logout
GET  /auth/me

Projects

GET    /projects
POST   /projects
GET    /projects/{project_id}
PATCH  /projects/{project_id}
DELETE /projects/{project_id}

Traces

GET /projects/{project_id}/traces

GET /projects/{project_id}/traces/{trace_id}

GET /projects/{project_id}/traces/{trace_id}/spans

Analytics

GET /projects/{project_id}/analytics/overview

GET /projects/{project_id}/analytics/executions

GET /projects/{project_id}/analytics/tokens

GET /projects/{project_id}/analytics/cost

GET /projects/{project_id}/analytics/latency

GET /projects/{project_id}/analytics/errors

Telemetry ingestion

POST /v1/traces

POST /v1/logs

POST /v1/metrics

The telemetry ingestion layer will support OpenTelemetry Protocol (OTLP).

See the API documentation for request formats, authentication and response schemas as they are implemented.

---

Project Structure

agentwatch/
│
├── AGENTS.md
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── SECURITY.md
├── docker-compose.yml
├── .env.example
│
├── apps/
│   ├── dashboard/
│   │   ├── app/
│   │   ├── components/
│   │   ├── features/
│   │   ├── hooks/
│   │   ├── lib/
│   │   └── tests/
│   │
│   └── api/
│       ├── app/
│       │   ├── api/
│       │   ├── core/
│       │   ├── models/
│       │   ├── schemas/
│       │   ├── repositories/
│       │   ├── services/
│       │   ├── workers/
│       │   └── telemetry/
│       ├── migrations/
│       └── tests/
│
├── packages/
│   ├── python-sdk/
│   └── typescript-sdk/
│
├── database/
├── examples/
├── docs/
├── infrastructure/
└── .github/

---

Development

Backend setup

cd apps/api

python -m venv venv

Activate the virtual environment.

Windows:

venv\Scripts\activate

Linux/macOS:

source venv/bin/activate

Install the backend dependencies using the repository's Python package configuration.

For example:

pip install -e ".[dev]"

Run the API:

uvicorn app.main:app --reload

Frontend setup

cd apps/dashboard

npm install

npm run dev

Database migrations

From the backend directory:

alembic upgrade head

Create a migration:

alembic revision --autogenerate -m "describe_change"

Review generated migrations before applying them.

Running tests

Backend:

cd apps/api
pytest

Frontend:

cd apps/dashboard
npm run lint
npm run typecheck
npm run test

SDK tests:

cd packages/python-sdk
pytest

Run the TypeScript SDK's configured test and build scripts from its package directory.

---

Configuration

Variable| Description
APP_ENV| Application environment
APP_SECRET_KEY| Application secret
DATABASE_URL| PostgreSQL connection
REDIS_URL| Redis connection
API_BASE_URL| Backend URL
DASHBOARD_URL| Frontend URL
CORS_ORIGINS| Allowed origins
TELEMETRY_RETENTION_DAYS| Telemetry retention period
ENABLE_INPUT_CAPTURE| Enable input capture
ENABLE_OUTPUT_CAPTURE| Enable output capture
MAX_INGESTION_PAYLOAD_BYTES| Maximum ingestion payload
LOG_LEVEL| Logging level

See ".env.example" and the deployment documentation for the complete configuration.

---

Security and Privacy

AI telemetry can contain sensitive information.

AgentWatch is designed with privacy and security as core requirements.

Security priorities:

- Secure authentication.
- Project-level authorization.
- Hashed API key storage.
- Configurable input/output capture.
- Sensitive data redaction.
- Configurable retention.
- Request size limits.
- Rate limiting.
- Tenant isolation.
- Secure secret management.

Never commit API keys, passwords or production credentials.

For security issues, follow the instructions in "SECURITY.md" (SECURITY.md).

---

Roadmap

Phase 1 — Foundation

- [ ] Monorepo setup.
- [ ] FastAPI backend.
- [ ] PostgreSQL integration.
- [ ] Redis integration.
- [ ] Docker Compose.
- [ ] Authentication.
- [ ] Project management.
- [ ] API key management.

Phase 2 — Telemetry

- [ ] OTLP ingestion.
- [ ] Trace persistence.
- [ ] Span hierarchy.
- [ ] Background workers.
- [ ] Python SDK.
- [ ] Basic tracing.

Phase 3 — Dashboard

- [ ] Dashboard overview.
- [ ] Trace explorer.
- [ ] Trace details.
- [ ] Span timeline.
- [ ] Error monitoring.
- [ ] Token analytics.
- [ ] Cost analytics.

Phase 4 — SDK and integrations

- [ ] TypeScript SDK.
- [ ] OpenAI integration.
- [ ] LangChain integration.
- [ ] LlamaIndex integration.
- [ ] Custom instrumentation examples.

Phase 5 — Advanced debugging

- [ ] Trace comparison.
- [ ] Execution replay.
- [ ] Model evaluation.
- [ ] Advanced error analysis.
- [ ] Alert management.

Phase 6 — Production readiness

- [ ] Security audit.
- [ ] Performance testing.
- [ ] Retention policies.
- [ ] Production Docker configuration.
- [ ] CI/CD.
- [ ] Documentation.
- [ ] First public release.

Roadmap items represent development goals, not guaranteed release dates.

---

Contributing

Contributions are welcome!

AgentWatch aims to build an open-source community around AI observability.

You can contribute through:

- Bug reports.
- Feature requests.
- Documentation.
- SDK integrations.
- Performance improvements.
- Security improvements.
- UI enhancements.
- Testing.

Contribution workflow

1. Fork the repository.
2. Create a feature branch.
3. Implement your changes.
4. Add relevant tests.
5. Run linting and tests.
6. Submit a pull request.

Example:

git checkout -b feature/my-feature

git add .

git commit -m "feat: add my feature"

git push origin feature/my-feature

Please read "CONTRIBUTING.md" (CONTRIBUTING.md) before submitting a pull request.

---

License

AgentWatch is intended to be released under the Apache License 2.0.

See "LICENSE" (LICENSE) for details.

---

Acknowledgments

AgentWatch builds on the broader open-source observability ecosystem.

Projects and standards worth acknowledging:

- "OpenTelemetry" (https://opentelemetry.io/)
- "OpenInference" (https://github.com/Arize-ai/openinference)
- "FastAPI" (https://fastapi.tiangolo.com/)
- "Next.js" (https://nextjs.org/)
- "PostgreSQL" (https://www.postgresql.org/)
- "Redis" (https://redis.io/)

---

Vision

AI agents are becoming increasingly powerful, but understanding their behavior should not be difficult.

Developers deserve visibility into every execution, every tool call, every model request and every failure.

AgentWatch aims to make AI agent observability accessible, transparent and open source.

Build better agents. Debug faster. Understand everything.

---

<p align="center">AgentWatch — Observability for the AI Agent Era.

</p>
