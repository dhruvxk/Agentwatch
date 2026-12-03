# AgentWatch

**Open-source observability and debugging for AI agents.**

AgentWatch is being designed to help developers understand complete AI agent executions: every model call, tool use, retrieval, span, token, cost, error, and latency metric.

> [!NOTE]
> AgentWatch is in the specification and foundation stage. This repository currently contains the project specification and README. The dashboard, API, SDKs, Docker deployment, database, and workers described below are implementation targets and are not yet available unless explicitly marked otherwise.

## Why AgentWatch?

Traditional application monitoring tools often stop at HTTP requests and logs. AI agents need additional context to answer questions such as:

- Which model, prompt, tool, or retrieval step caused a failure?
- How long did each operation take?
- How many tokens were consumed, and what was the estimated cost?
- Why did two executions of the same agent behave differently?
- What happened before an error occurred?

AgentWatch aims to provide execution-level visibility through distributed traces, nested spans, usage records, analytics, and historical replay.

## Project status

| Area | Status |
| --- | --- |
| Project specification | Available in [`AGENTS.md`](AGENTS.md) |
| Repository structure | Planned |
| FastAPI backend | Not implemented |
| PostgreSQL persistence | Not implemented |
| Redis workers | Not implemented |
| Next.js dashboard | Not implemented |
| Python SDK | Not implemented |
| TypeScript SDK | Not implemented |
| Docker Compose deployment | Not implemented |
| OTLP telemetry ingestion | Not implemented |

## Intended experience

The target developer workflow is:

1. Install an AgentWatch SDK or export OpenTelemetry-compatible telemetry.
2. Generate an API key for a project.
3. Instrument an AI agent or application.
4. Send traces to the AgentWatch ingestion API.
5. Explore executions, spans, errors, tokens, and costs in the dashboard.

```text
AI application
      │
      ▼
Python or TypeScript SDK
      │
      ▼
OpenTelemetry / OTLP
      │
      ▼
FastAPI ingestion API
      │
      ▼
Redis queue + background workers
      │
      ▼
PostgreSQL
      │
      ▼
Analytics API + Next.js dashboard
```

## Planned capabilities

- Trace complete AI agent executions.
- Visualize nested agent, LLM, tool, retrieval, embedding, chain, task, and custom spans.
- Capture provider-reported token usage and execution attributes.
- Estimate model costs using versioned pricing records.
- Compare executions, latency, token usage, model choices, tool calls, errors, and cost.
- Inspect failures and repeated error patterns.
- Support trace filtering, pagination, time ranges, and efficient aggregation.
- Configure input/output capture and sensitive-field redaction.
- Apply configurable retention and ingestion limits.
- Provide project-level authorization and API key management.
- Support Docker-based self-hosting.

## Planned architecture

AgentWatch is planned as a modular monorepository rather than a collection of tightly coupled services.

| Layer | Intended technology |
| --- | --- |
| Dashboard | Next.js, React, and TypeScript |
| UI | Tailwind CSS, shadcn/ui, Recharts |
| API | Python, FastAPI, Pydantic |
| Persistence | PostgreSQL, SQLAlchemy, and Alembic |
| Queue and cache | Redis |
| Workers | Celery or a lightweight asynchronous worker system |
| Instrumentation | OpenTelemetry and OpenInference conventions |
| Python SDK | `agentwatch` on PyPI |
| TypeScript SDK | `@agentwatch/sdk` on npm |
| Deployment | Docker and Docker Compose |
| Testing | pytest, Ruff, mypy, Playwright, and Vitest or an equivalent stack |

The final choices may change while the foundation is implemented. The repository will document confirmed technologies before they are presented as supported features.

## Planned repository layout

```text
AGENTS.md                 Project instructions and implementation specification
README.md                 Project overview and documentation entry point
apps/
├── dashboard/           Next.js dashboard
└── api/                 FastAPI application and background workers
packages/
├── python-sdk/          Python instrumentation package
└── typescript-sdk/      TypeScript instrumentation package
database/               Migrations and seed data
docs/                   Architecture, API, SDK, and deployment guides
examples/               Example instrumented applications
infrastructure/         Docker and deployment resources
.github/                Issue templates and automation
```

## Getting started

There is no runnable application in the repository yet, so cloning and starting AgentWatch today will not produce a dashboard or API.

The intended implementation sequence is:

1. Create the monorepository structure and development tooling.
2. Build the FastAPI foundation, PostgreSQL models, migrations, Redis integration, and health endpoints.
3. Implement authentication, organizations, projects, API keys, and authorization.
4. Implement OTLP trace ingestion and durable worker processing.
5. Build the Python SDK and basic tracing.
6. Build the dashboard, analytics, and trace exploration workflows.
7. Build the TypeScript SDK and integrations.
8. Add advanced debugging, alerting, retention, CI/CD, and public release tooling.

See [`AGENTS.md`](AGENTS.md) for detailed architecture, database, API, security, testing, and implementation requirements.

## SDK targets

These interfaces describe the intended public API. They are targets for implementation, not promises that the packages already exist.

### Python

Target package:

```bash
pip install agentwatch
```

Target usage:

```python
from agentwatch import AgentWatch

watch = AgentWatch(
    api_key="YOUR_PROJECT_API_KEY",
    endpoint="http://localhost:8000",
)


@watch.trace(name="research-agent")
def research_agent(query: str):
    with watch.span("web-search", type="tool"):
        results = search_web(query)

    with watch.span("analysis", type="llm"):
        answer = analyze(results)

    return answer
```

### TypeScript

Target package:

```bash
npm install @agentwatch/sdk
```

Target usage:

```typescript
import { AgentWatch } from "@agentwatch/sdk";

const watch = new AgentWatch({
  apiKey: process.env.AGENTWATCH_API_KEY,
  endpoint: "http://localhost:8000",
});

const result = await watch.trace("research-agent", async (span) => {
  const results = await searchWeb();

  span.setAttribute("agent.search.results", results.length);

  return analyze(results);
});
```

## Intended API

The implementation targets a versioned REST API under `/api/v1`:

- Authentication: register, login, refresh, logout, and current-user endpoints.
- Organizations: organization and membership management.
- Projects: project CRUD operations.
- API keys: creation and revocation.
- Traces: trace listing, detail, spans, and comparison.
- Analytics: execution, token, cost, latency, and error metrics.
- Alerts: alert and alert-event management.
- Telemetry: OTLP-compatible trace, log, and metric ingestion.

API behavior and response schemas should be generated from the implemented OpenAPI specification rather than maintained independently in this README.

## Security and privacy

AgentWatch is designed around the following requirements:

- Project and organization authorization checks on every resource lookup.
- Secure API key generation and hashed API key storage.
- Configurable input and output payload capture.
- Sensitive-field and header redaction.
- Configurable telemetry retention.
- Payload size limits and rate limiting.
- Secret-safe logging and secure deployment configuration.
- Cross-project and cross-tenant isolation.
- No automatic re-execution of recorded agent actions.

AI traces may contain personal data, credentials, prompts, business information, or internal documents. Deploy only with controls appropriate to the data being captured.

Never commit real API keys, passwords, database credentials, or production secrets.

## Contributing

Contributions are welcome once the foundation is ready for implementation. Until then, useful contributions include:

- Reviewing the project specification.
- Improving architecture and API proposals.
- Opening reproducible feature and bug reports.
- Designing test strategies and acceptance criteria.
- Preparing documentation and example applications.
- Identifying security or privacy risks.

For source changes, keep the implementation aligned with [`AGENTS.md`](AGENTS.md), add relevant tests, update documentation, and avoid documenting features before their implementation and acceptance criteria are complete.

## License

No license file is currently present in this repository. The Apache License 2.0 is the intended future license, but it is not yet formally applied until a [`LICENSE`](LICENSE) file and project metadata are added.

## Project standards

- OpenTelemetry for portable trace semantics.
- OpenInference conventions where useful.
- PostgreSQL as the source of truth for the MVP.
- Redis for queues and transient coordination.
- Versioned model pricing with explicit unknown-cost handling.
- Modular implementation and feature-oriented organization.
- Tests and documentation alongside implementation.
- Developer experience over unnecessary infrastructure complexity.

## Vision

AI agents are becoming more powerful, but understanding their behavior should not require tracing the entire system by hand.

AgentWatch aims to make AI agent observability accessible, transparent, and open source:

**Build better agents. Debug faster. Understand everything.**
