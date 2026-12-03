AGENTS.md — AgentWatch

Autonomous Engineering Specification & Project Development Instructions

Project: AgentWatch
Version: 0.1.0
Project Type: Open-Source AI Agent Observability and Monitoring Platform
License: Apache License 2.0 (recommended)
Development Strategy: API-first, SDK-first, modular monorepo
Target: Production-quality open-source MVP
Primary Users: AI developers, AI startups, engineering teams, DevOps engineers and companies deploying AI agents.

---

1. INSTRUCTIONS FOR THE AI CODING AGENT

You are the principal software architect, senior full-stack engineer, infrastructure engineer, security engineer and testing engineer responsible for developing AgentWatch.

Your responsibility is to design, implement, test, document and maintain a complete working software product.

Do not treat this repository as a demonstration project or a static UI exercise.

Build a functional, maintainable, extensible and production-conscious application.

1.1 Primary mission

Build AgentWatch, an open-source AI agent monitoring platform that allows developers to:

1. Instrument their AI applications.
2. Capture AI agent execution traces.
3. Monitor LLM requests.
4. Monitor tool executions.
5. Track token consumption.
6. Calculate estimated AI costs.
7. Detect failed executions.
8. Inspect nested execution spans.
9. Visualize agent execution timelines.
10. Compare executions.
11. Inspect historical executions.
12. Monitor application performance.
13. Configure alerts.
14. Self-host the entire platform.

The platform must support both Python and TypeScript applications.

1.2 Mandatory engineering rules

Follow these rules throughout development.

- Build actual functionality, not decorative interfaces.
- Never use hardcoded dashboard statistics as production data.
- Never fabricate API responses.
- Never create buttons without implementing their actions.
- Never leave important functionality as TODO comments.
- Never silently swallow exceptions.
- Never expose API keys, credentials or secrets.
- Never store raw passwords.
- Never trust user-supplied project identifiers without authorization checks.
- Never execute recorded agent actions automatically during trace inspection.
- Never make monitoring failures crash the monitored application by default.
- Use asynchronous ingestion wherever practical.
- Implement database migrations.
- Write tests alongside implementation.
- Document environment variables.
- Keep the application runnable after each development phase.
- Prefer existing standards and proven libraries over unnecessary custom implementations.
- Keep the code modular and avoid oversized files.
- Preserve backward compatibility for public SDK interfaces whenever possible.
- Pin and regularly audit dependencies.
- Do not claim a feature is complete until its acceptance criteria pass.

1.3 Execution protocol

Before implementing a feature:

1. Inspect the existing repository.
2. Read this AGENTS.md file.
3. Read relevant README and documentation files.
4. Inspect existing dependencies and conventions.
5. Identify affected modules.
6. Create an implementation plan.
7. Implement the feature.
8. Run formatting, linting and tests.
9. Fix regressions.
10. Update documentation.
11. Report completed work and outstanding issues.

Do not overwrite existing working code without understanding it.

If the repository contains partially completed implementation, extend it rather than rebuilding everything unnecessarily.

When multiple implementation choices exist, prefer the simplest maintainable option that satisfies the requirements.

Ask for human approval before destructive operations, publishing packages, deploying externally, changing production infrastructure or deleting user data.

---

2. PRODUCT VISION

2.1 What is AgentWatch?

AgentWatch is an open-source observability platform for AI agents.

It provides visibility into the complete execution lifecycle of an AI application.

Developers should be able to understand:

- What did the AI agent do?
- Which model did it call?
- Which tools did it execute?
- How long did every operation take?
- How many tokens were consumed?
- How much did the execution cost?
- Why did the execution fail?
- Which operation caused the failure?
- What happened before the failure?
- How did two executions differ?

AgentWatch should make debugging AI applications as straightforward as inspecting traditional application logs and distributed traces.

2.2 Product positioning

Position AgentWatch as:

An open-source observability and debugging platform for AI agents.

Potential competitive references:

- Langfuse: https://github.com/langfuse/langfuse
- Arize Phoenix: https://github.com/Arize-ai/phoenix
- OpenTelemetry: https://github.com/open-telemetry
- OpenInference: https://github.com/Arize-ai/openinference
- LangSmith: https://www.langchain.com/langsmith

Do not simply reproduce competing products.

Differentiate AgentWatch through:

1. Extremely simple integration.
2. Lightweight self-hosted deployment.
3. Excellent execution visualization.
4. Strong failure debugging.
5. Python and TypeScript SDKs.
6. Transparent cost analytics.
7. Practical execution comparison and replay.
8. Open instrumentation standards.

2.3 Target users

Primary:

- Individual AI developers.
- AI application startups.
- LLM application developers.
- Agent framework developers.
- Backend engineering teams.
- DevOps and platform engineering teams.

Secondary:

- AI research teams.
- Enterprise AI departments.
- Organizations running self-hosted AI infrastructure.

---

3. PRODUCT REQUIREMENTS

3.1 Core modules

Develop these modules in order.

Priority| Module| Requirement
P0| Authentication| Required
P0| Projects and API keys| Required
P0| Trace ingestion| Required
P0| Python SDK| Required
P0| Trace explorer| Required
P0| Span visualization| Required
P0| PostgreSQL persistence| Required
P1| TypeScript SDK| Required
P1| Token analytics| Required
P1| Cost analytics| Required
P1| Error monitoring| Required
P1| Dashboard analytics| Required
P1| Docker deployment| Required
P2| Alert management| Required
P2| Trace comparison| Required
P2| Execution replay| Required
P2| Evaluation framework| Future milestone
P2| Advanced team collaboration| Future milestone

Do not start all modules simultaneously.

Complete the P0 functionality before implementing advanced functionality.

---

4. TECHNOLOGY STACK

Use the following stack unless a strong technical reason requires a documented alternative.

4.1 Frontend

- Next.js
- React
- TypeScript
- Tailwind CSS
- shadcn/ui
- Recharts
- TanStack Table
- React Hook Form
- Zod
- Lucide icons

Use the App Router.

Use server components where appropriate and client components for interactive functionality.

Recommended frontend architecture:

- Feature-oriented components.
- Shared UI components.
- Typed API clients.
- Centralized authentication handling.
- Consistent error handling.
- Loading and empty states.
- Responsive layouts.

4.2 Backend

- Python 3.12+
- FastAPI
- Pydantic
- SQLAlchemy 2.x
- Alembic
- PostgreSQL
- Redis
- Celery or an appropriately lightweight asynchronous worker system
- Uvicorn

Use asynchronous database operations where appropriate.

Keep HTTP route handlers thin.

Business logic belongs in service modules.

4.3 Instrumentation

Use:

- OpenTelemetry API.
- OpenTelemetry SDK.
- OpenTelemetry Protocol (OTLP).
- OpenInference semantic conventions where applicable.
- W3C trace context propagation.

AgentWatch must not create a proprietary tracing format when existing standards already provide the required functionality.

4.4 Infrastructure

- Docker.
- Docker Compose.
- PostgreSQL.
- Redis.
- GitHub Actions.
- pytest.
- Ruff.
- mypy or an equivalent type checker.
- ESLint.
- Prettier.
- Playwright.

4.5 Architecture principle

Start with a modular monolith.

Do not introduce microservices without a demonstrated scaling or organizational requirement.

The ingestion API, dashboard API and worker can be separate processes while sharing a modular backend codebase.

---

5. SYSTEM ARCHITECTURE

Implement this architecture:

Python AI Application
         |
TypeScript AI Application
         |
   AgentWatch SDK
         |
   OpenTelemetry
         |
    OTLP Exporter
         |
         v
FastAPI Ingestion API
         |
  Authentication
  Validation
  Redaction
  Rate Limiting
         |
         v
    Redis Queue
         |
         v
   Background Worker
         |
         v
     PostgreSQL
         |
         v
    Analytics API
         |
         v
   Next.js Dashboard

5.1 Architectural responsibilities

SDK

Responsibilities:

- Create spans.
- Propagate trace context.
- Capture exceptions.
- Record relevant attributes.
- Batch events.
- Export events asynchronously.
- Retry temporary network failures.
- Avoid blocking the monitored application.
- Support configurable sampling.
- Support flush and shutdown.

Ingestion API

Responsibilities:

- Receive OTLP data.
- Authenticate projects.
- Validate payloads.
- Enforce limits.
- Apply redaction.
- Queue events.
- Return acknowledgements.
- Track ingestion failures.

Background worker

Responsibilities:

- Consume queued events.
- Validate normalized records.
- Persist traces and spans.
- Update usage metrics.
- Calculate estimated costs.
- Process alert rules.
- Handle retries and dead-letter events.

Database

Responsibilities:

- Store organizations and users.
- Store projects.
- Store traces.
- Store spans.
- Store token usage.
- Store cost records.
- Store alert configuration.
- Support efficient filtering and aggregation.

Dashboard

Responsibilities:

- Present metrics.
- Explore traces.
- Visualize nested spans.
- Show execution errors.
- Display token consumption.
- Display estimated costs.
- Configure alerts.
- Manage projects and API keys.

---

6. MONOREPO STRUCTURE

Create the following structure.

agentwatch/
|
├── AGENTS.md
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
├── CHANGELOG.md
├── .gitignore
├── .env.example
├── docker-compose.yml
├── Makefile
|
├── apps/
|   |
|   ├── dashboard/
|   |   ├── app/
|   |   |   ├── (auth)/
|   |   |   ├── (dashboard)/
|   |   |   ├── api/
|   |   |   ├── layout.tsx
|   |   |   └── globals.css
|   |   ├── components/
|   |   │   ├── ui/
|   |   │   ├── layout/
|   |   │   ├── charts/
|   |   │   ├── traces/
|   |   │   └── analytics/
|   |   ├── features/
|   |   ├── hooks/
|   |   ├── lib/
|   |   ├── types/
|   |   ├── tests/
|   |   ├── package.json
|   |   └── tsconfig.json
|   |
|   └── api/
|       ├── app/
|       │   ├── main.py
|       │   ├── core/
|       │   ├── api/
|       │   │   └── v1/
|       │   ├── models/
|       │   ├── schemas/
|       │   ├── repositories/
|       │   ├── services/
|       │   ├── workers/
|       │   ├── middleware/
|       │   ├── telemetry/
|       │   └── utils/
|       ├── migrations/
|       ├── tests/
|       ├── pyproject.toml
|       └── Dockerfile
|
├── packages/
|   ├── python-sdk/
|   │   ├── src/agentwatch/
|   │   ├── tests/
|   │   ├── pyproject.toml
|   │   └── README.md
|   |
|   └── typescript-sdk/
|       ├── src/
|       ├── tests/
|       ├── package.json
|       └── README.md
|
├── database/
|   ├── migrations/
|   └── seeds/
|
├── examples/
|   ├── basic-agent/
|   ├── python-openai/
|   ├── python-langchain/
|   ├── typescript-agent/
|   └── custom-tools/
|
├── docs/
|   ├── architecture/
|   ├── installation/
|   ├── sdk/
|   ├── api/
|   ├── deployment/
|   ├── security/
|   └── contributing/
|
├── infrastructure/
|   ├── docker/
|   └── scripts/
|
└── .github/
    ├── workflows/
    ├── ISSUE_TEMPLATE/
    └── PULL_REQUEST_TEMPLATE.md

Adjust directories as necessary, but maintain clear separation of responsibilities.

---

7. DATABASE DESIGN

Use PostgreSQL.

Use UUID primary keys for application entities.

Use UTC timestamps.

Use SQLAlchemy models and Alembic migrations.

7.1 users

Fields:

- id: UUID primary key
- email: unique email
- name: nullable display name
- password_hash: nullable for external authentication
- is_active: boolean
- created_at
- updated_at

7.2 organizations

Fields:

- id
- name
- slug
- created_at
- updated_at

7.3 organization_members

Fields:

- id
- organization_id
- user_id
- role
- created_at

Roles:

- owner
- admin
- member
- viewer

7.4 projects

Fields:

- id
- organization_id
- name
- slug
- description
- environment
- created_at
- updated_at

Environment examples:

- development
- staging
- production

7.5 api_keys

Fields:

- id
- project_id
- name
- key_prefix
- key_hash
- last_used_at
- expires_at
- revoked_at
- created_at

Security requirements:

- Generate cryptographically secure keys.
- Display the full key only once.
- Store only a secure hash.
- Support revocation.
- Support expiration.
- Never log raw keys.

7.6 traces

Fields:

- id: UUID
- project_id
- trace_id: OTEL trace identifier
- name
- root_span_id
- status
- started_at
- ended_at
- duration_ns
- environment
- metadata: JSONB
- created_at

Constraints:

- Unique project_id + trace_id.
- Trace status must use defined values.
- Store timestamps in UTC.
- Support efficient project/time filtering.

7.7 spans

Fields:

- id: UUID
- project_id
- trace_id
- span_id
- parent_span_id
- name
- span_type
- status
- started_at
- ended_at
- duration_ns
- input: JSONB
- output: JSONB
- attributes: JSONB
- events: JSONB
- error_message
- created_at

Span types:

- agent
- llm
- tool
- retrieval
- embedding
- chain
- task
- custom

Ensure uniqueness for project_id + trace_id + span_id.

Store parent-child relationships using trace_id and parent_span_id.

Do not assume every span has a parent.

7.8 usage_records

Fields:

- id
- project_id
- trace_id
- span_id
- provider
- model
- input_tokens
- output_tokens
- cached_input_tokens
- reasoning_tokens
- currency
- estimated_input_cost
- estimated_output_cost
- estimated_total_cost
- pricing_version
- created_at

Token counts must never be inferred from arbitrary text if provider-reported usage is available.

7.9 model_pricing

Fields:

- id
- provider
- model
- input_price_per_million
- output_price_per_million
- cached_input_price_per_million
- currency
- effective_from
- effective_until
- source
- created_at

Use versioned pricing.

Never silently change historical costs when pricing changes.

If pricing is unknown, show unknown cost rather than inventing a price.

7.10 alerts

Fields:

- id
- project_id
- name
- alert_type
- threshold
- operator
- enabled
- configuration: JSONB
- created_at
- updated_at

7.11 alert_events

Fields:

- id
- alert_id
- project_id
- trace_id
- message
- severity
- triggered_at
- resolved_at
- delivery_status

7.12 Important indexes

Implement indexes for:

- projects.organization_id
- traces.project_id
- traces.project_id + started_at
- traces.project_id + trace_id
- spans.project_id + trace_id
- spans.trace_id + parent_span_id
- spans.started_at
- usage_records.project_id + created_at
- usage_records.model
- alerts.project_id

Evaluate JSONB indexes only for frequently queried attributes.

7.13 Database scalability

For the MVP, PostgreSQL is the source of truth.

Use pagination for all large lists.

Use time-range filtering.

Use efficient aggregation queries.

Avoid loading complete traces into memory unnecessarily.

Do not introduce ClickHouse until actual workload measurements justify it.

---

8. TRACE AND SPAN DATA MODEL

AgentWatch must follow OpenTelemetry trace semantics.

A trace represents one complete operation.

A span represents one operation inside that trace.

Example:

Trace: research-agent

   |
   ├── Span: agent.start
   |
   ├── Span: llm.generate
   |
   ├── Span: tool.web_search
   |
   ├── Span: llm.analyze
   |
   └── Span: agent.complete

Every span must preserve:

- Trace ID.
- Span ID.
- Parent span ID.
- Name.
- Start time.
- End time.
- Duration.
- Status.
- Attributes.
- Events.
- Resource attributes.
- Instrumentation scope where available.

Use standard OpenTelemetry identifiers and conventions.

Store trace and span identifiers as fixed-length hexadecimal strings in the database or an equivalent validated binary representation.

Never generate a new trace ID during ingestion if the incoming span already has one.

Support out-of-order arrival.

A child span may arrive before its parent.

The UI must tolerate incomplete traces and display unresolved parent relationships appropriately.

---

9. BACKEND API SPECIFICATION

Use versioned REST APIs.

Base path:

/api/v1

Use consistent response schemas.

Implement OpenAPI documentation through FastAPI.

9.1 Authentication

Required endpoints:

POST /auth/register
POST /auth/login
POST /auth/refresh
POST /auth/logout
GET  /auth/me

Implement secure session or token handling.

Use secure cookies where applicable.

Do not store long-lived authentication tokens in localStorage.

9.2 Organizations

GET    /organizations
POST   /organizations
GET    /organizations/{organization_id}
PATCH  /organizations/{organization_id}
DELETE /organizations/{organization_id}

9.3 Projects

GET    /projects
POST   /projects
GET    /projects/{project_id}
PATCH  /projects/{project_id}
DELETE /projects/{project_id}

9.4 API keys

GET    /projects/{project_id}/api-keys
POST   /projects/{project_id}/api-keys
DELETE /projects/{project_id}/api-keys/{key_id}

9.5 Telemetry ingestion

POST /v1/traces
POST /v1/logs
POST /v1/metrics

Use OTLP-compatible request and response formats.

Support protobuf as the preferred transport and JSON where supported.

For trace ingestion:

- Validate payload size.
- Authenticate project.
- Validate resource and span structures.
- Apply privacy filters.
- Enqueue or persist reliably.
- Return appropriate OTLP acknowledgement.
- Avoid acknowledging events that have not been durably accepted.

Define backpressure and overload behavior.

9.6 Trace APIs

GET /projects/{project_id}/traces

Query parameters:

- page

- page_size

- from

- to

- status

- environment

- search

- sort_by

- order
  
  GET /projects/{project_id}/traces/{trace_id}
  
  GET /projects/{project_id}/traces/{trace_id}/spans
  
  GET /projects/{project_id}/traces/{trace_id}/comparison/{other_trace_id}

9.7 Analytics APIs

GET /projects/{project_id}/analytics/overview

GET /projects/{project_id}/analytics/executions

GET /projects/{project_id}/analytics/tokens

GET /projects/{project_id}/analytics/cost

GET /projects/{project_id}/analytics/latency

GET /projects/{project_id}/analytics/errors

All analytics APIs must support time-range filtering.

9.8 Alert APIs

GET    /projects/{project_id}/alerts
POST   /projects/{project_id}/alerts
GET    /projects/{project_id}/alerts/{alert_id}
PATCH  /projects/{project_id}/alerts/{alert_id}
DELETE /projects/{project_id}/alerts/{alert_id}

GET /projects/{project_id}/alert-events

9.9 API standards

- Use proper HTTP status codes.
- Validate all incoming data.
- Return consistent error structures.
- Implement request IDs.
- Document pagination.
- Implement rate limiting.
- Add authentication dependencies.
- Enforce organization and project ownership.
- Never expose internal stack traces in production responses.

---

10. PYTHON SDK SPECIFICATION

The Python SDK is a core product feature.

Package name:

agentwatch

Installation target:

pip install agentwatch

10.1 Developer experience

The following is the target public API.

from agentwatch import AgentWatch

watch = AgentWatch(
    api_key="YOUR_API_KEY",
    endpoint="http://localhost:8000"
)

@watch.trace(name="research-agent")
def research_agent(query):

    with watch.span("web-search", type="tool"):
        results = search_web(query)

    with watch.span("analysis", type="llm"):
        answer = analyze(results)

    return answer

Implement this API using OpenTelemetry instrumentation and context management.

The example is a desired interface, not permission to implement an entirely separate proprietary tracing system.

10.2 Python SDK features

Implement:

- AgentWatch client.
- Trace decorator.
- Async trace decorator.
- Span context manager.
- Async span context manager.
- Automatic exception recording.
- Context propagation.
- Attribute management.
- Token usage recording.
- Provider metadata.
- Flush operation.
- Shutdown operation.
- Batch export.
- Retry handling.
- Sampling configuration.
- Configurable timeout.
- Configurable exporter endpoint.
- Safe shutdown.

10.3 SDK architecture

packages/python-sdk/src/agentwatch/

    __init__.py
    client.py
    config.py
    tracing.py
    decorators.py
    context.py
    exporters.py
    processors.py
    attributes.py
    exceptions.py
    privacy.py
    version.py

Use proper type hints.

Support Python synchronous and asynchronous applications.

Do not create one global exporter for every AgentWatch instance.

Provide lifecycle management.

10.4 SDK behavior

Monitoring must be non-intrusive by default.

If the AgentWatch server is temporarily unavailable:

- Preserve application functionality.
- Retry according to configured limits.
- Avoid indefinite memory growth.
- Apply bounded queues.
- Drop or sample telemetry according to documented policy when capacity is exhausted.
- Report exporter failures through a safe local logging mechanism.

Never catch and suppress business application exceptions merely to protect monitoring.

The original application exception must propagate normally.

10.5 Framework integrations

Build these in stages:

1. Custom Python applications.
2. OpenAI Python SDK.
3. LangChain.
4. LlamaIndex.
5. Other integrations based on demand.

Prefer officially supported instrumentation hooks.

Do not monkey-patch framework internals unnecessarily.

---

11. TYPESCRIPT SDK SPECIFICATION

Package name:

@agentwatch/sdk

Installation target:

npm install @agentwatch/sdk

Target API:

import { AgentWatch } from "@agentwatch/sdk";

const watch = new AgentWatch({
  apiKey: process.env.AGENTWATCH_API_KEY!,
  endpoint: "http://localhost:8000"
});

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

Implement:

- Node.js support.
- Promise-aware tracing.
- Async context propagation.
- OpenTelemetry integration.
- Batch exporting.
- Retry handling.
- Shutdown and flush.
- TypeScript declarations.
- Environment-based configuration.

Support modern Node.js versions.

Avoid importing browser-only APIs into the Node.js SDK.

Create browser-specific support only if a later requirement justifies it.

---

12. FRONTEND DASHBOARD SPECIFICATION

The frontend must look like a professional developer infrastructure product.

Design inspiration:

- Linear.
- Vercel.
- Datadog.
- Grafana.
- Modern observability platforms.

Do not copy their branding or layouts directly.

12.1 Design principles

- Dark mode as the initial dashboard theme.
- Light mode support.
- Minimal and professional interface.
- Strong information hierarchy.
- Consistent spacing.
- Clear data visualizations.
- Responsive layout.
- Accessible controls.
- Keyboard navigation.
- Meaningful loading states.
- Empty states with useful instructions.
- Error states with recovery actions.

Avoid excessive gradients, decorative animations and oversized cards.

12.2 Main navigation

Sidebar:

AgentWatch

WORKSPACE

Overview
Projects
Traces
Analytics
Errors
Alerts

SETTINGS

Organization
API Keys
Preferences
Documentation

12.3 Dashboard pages

Create:

/login
/register
/dashboard
/dashboard/projects
/dashboard/projects/[projectId]
/dashboard/traces
/dashboard/traces/[traceId]
/dashboard/analytics
/dashboard/errors
/dashboard/alerts
/dashboard/settings
/dashboard/settings/api-keys

12.4 Overview dashboard

Display:

- Total executions.
- Successful executions.
- Failed executions.
- Success rate.
- Average latency.
- P95 latency.
- Token usage.
- Estimated cost.
- Execution volume chart.
- Error trend chart.
- Recent executions.
- Top models.
- Most expensive operations.

Every value must come from a real backend endpoint.

12.5 Trace explorer

Create a searchable, filterable trace table.

Columns:

- Trace ID.
- Agent name.
- Status.
- Start time.
- Duration.
- Total tokens.
- Estimated cost.
- Environment.

Features:

- Search.
- Date filtering.
- Status filtering.
- Environment filtering.
- Pagination.
- Sorting.
- Trace detail navigation.

12.6 Trace detail

Display:

- Trace overview.
- Execution status.
- Start and end time.
- Duration.
- Total token usage.
- Estimated cost.
- Nested span tree.
- Timeline.
- Span details.
- Input and output.
- Error details.
- Attributes.
- Events.

The span tree must correctly represent parent-child relationships.

Do not use arbitrary flat arrays as a substitute for actual trace hierarchy.

12.7 Span detail panel

For each span display:

- Name.
- Span type.
- Span ID.
- Parent span ID.
- Status.
- Start time.
- End time.
- Duration.
- Attributes.
- Input.
- Output.
- Events.
- Exception information.
- Token usage.
- Model.
- Estimated cost.

Sensitive payloads must obey the project's privacy configuration.

12.8 Analytics

Provide:

- Execution trends.
- Latency distribution.
- Error rate.
- Token consumption.
- Cost trends.
- Cost per model.
- Cost per project.
- Execution volume.
- Model usage distribution.

Support time filters:

- Last hour.
- Last 24 hours.
- Last 7 days.
- Last 30 days.
- Custom range.

Use real aggregation queries.

---

13. TOKEN AND COST TRACKING

This module must be accurate and transparent.

13.1 Token tracking

Capture provider-reported:

- Input tokens.
- Output tokens.
- Cached input tokens.
- Reasoning tokens where available.
- Total tokens.

Track provider and model names.

Handle providers that use different usage conventions.

Do not double-count tokens when multiple instrumentation layers observe the same model request.

13.2 Cost calculations

Use:

input_cost =
    input_tokens / 1_000_000
    * input_price_per_million

output_cost =
    output_tokens / 1_000_000
    * output_price_per_million

total_cost =
    input_cost + output_cost

Extend calculations for cached tokens and other pricing categories.

Requirements:

- Versioned pricing.
- Explicit currency.
- Provider and model mapping.
- Effective pricing dates.
- Missing pricing handling.
- Historical reproducibility.

Mark costs as estimated when exact provider billing information is unavailable.

Never fabricate missing model pricing.

Provide an interface for administrators to update pricing records.

---

14. ERROR MONITORING

Capture:

- Exceptions.
- Failed LLM operations.
- Failed tool executions.
- Timeouts.
- Exporter errors.
- Ingestion errors.

Store:

- Error type.
- Error message.
- Associated trace.
- Associated span.
- Timestamp.
- Stack trace where safe and configured.

Implement:

- Error grouping.
- Error frequency.
- Error rate.
- Recent errors.
- Error filters.
- Trace navigation.

Avoid recording credentials or sensitive exception content.

---

15. EXECUTION COMPARISON AND REPLAY

These are advanced debugging capabilities.

15.1 Execution comparison

Allow users to compare two traces.

Compare:

- Span hierarchy.
- Duration.
- Model selection.
- Token usage.
- Cost.
- Tool calls.
- Status.
- Recorded outputs.

Display differences clearly.

15.2 Execution replay

MVP replay must be read-only.

Allow developers to inspect a historical execution as a chronological sequence.

Potential future capabilities:

- Re-run selected model operations.
- Compare model responses.
- Test alternative prompts.
- Evaluate outputs.
- Replay with mock tool responses.

Safety requirements:

- Never automatically repeat external side effects.
- Never automatically execute historical tool calls.
- Require explicit user action for any actual re-execution.
- Use isolated test environments.
- Redact secrets.
- Clearly identify recorded data versus newly generated output.

---

16. ALERT MANAGEMENT

Support configurable alerts.

Initial alert types:

1. Error rate exceeds threshold.
2. Execution latency exceeds threshold.
3. Token usage exceeds threshold.
4. Estimated cost exceeds threshold.
5. Repeated tool failure.
6. Ingestion failures.

Initial notification channels:

- Email.
- Webhook.

Future integrations:

- Slack.
- Discord.
- Microsoft Teams.

Requirements:

- Alert thresholds.
- Evaluation intervals.
- Cooldown periods.
- Deduplication.
- Alert history.
- Delivery status.
- Retry policies.

Prevent alert storms through deduplication and cooldown mechanisms.

---

17. SECURITY REQUIREMENTS

Security is a core product requirement.

17.1 Authentication

Implement secure authentication.

Use:

- Strong password hashing.
- Secure session management.
- Login rate limiting.
- Token expiration.
- Refresh token rotation where applicable.
- Logout and revocation.
- Email validation if email-based registration is enabled.

17.2 Authorization

Implement organization-level and project-level access controls.

Every resource lookup must verify that the authenticated user has permission to access it.

Do not rely solely on UUID obscurity.

17.3 API key security

- Generate random keys with sufficient entropy.
- Store hashes, not raw secrets.
- Support rotation.
- Support revocation.
- Never include full keys in logs.
- Never expose keys through subsequent API responses.

17.4 Telemetry privacy

AI traces may contain:

- Personal information.
- Customer messages.
- Access tokens.
- API credentials.
- Business information.
- Internal documents.

Implement:

- Input/output capture configuration.
- Sensitive-field redaction.
- Header redaction.
- Configurable retention.
- Payload size limits.
- Access controls.
- Secure deletion.
- Explicit privacy documentation.

Provide a setting to disable payload capture while retaining structural traces and performance metrics.

17.5 Infrastructure security

- Restrict CORS.
- Validate request sizes.
- Protect against SQL injection.
- Use parameterized database operations.
- Apply rate limiting.
- Use HTTPS in production.
- Keep dependencies updated.
- Protect environment secrets.
- Avoid logging raw request bodies by default.

17.6 Multi-tenant isolation

All organization and project resources must be scoped correctly.

Create automated tests attempting cross-tenant access.

Consider PostgreSQL Row Level Security as an additional defense where appropriate.

---

18. DOCKER AND SELF-HOSTING

Self-hosting is a major adoption feature.

Create a root docker-compose.yml.

Required services:

dashboard
api
worker
postgres
redis

Provide health checks.

Use persistent volumes.

Use environment variables for configuration.

Provide a .env.example.

Never commit real credentials.

The deployment must support:

docker compose up -d

A new user should be able to access the dashboard after completing the documented initial setup.

18.1 Environment variables

Document at least:

APP_ENV=
APP_SECRET_KEY=

DATABASE_URL=
REDIS_URL=

API_BASE_URL=
DASHBOARD_URL=

ACCESS_TOKEN_EXPIRE_MINUTES=

CORS_ORIGINS=

OTEL_EXPORTER_OTLP_ENDPOINT=

TELEMETRY_RETENTION_DAYS=

MAX_INGESTION_PAYLOAD_BYTES=

ENABLE_INPUT_CAPTURE=
ENABLE_OUTPUT_CAPTURE=

LOG_LEVEL=

Validate required settings during application startup.

Fail with helpful configuration errors.

Never print secret values in startup logs.

---

19. TESTING STRATEGY

Testing is mandatory.

19.1 Backend tests

Use pytest.

Test:

- Authentication.
- Authorization.
- Organization isolation.
- Project creation.
- API key creation.
- API key revocation.
- Trace ingestion.
- Invalid payloads.
- Span relationships.
- Out-of-order spans.
- Duplicate ingestion.
- Token calculations.
- Cost calculations.
- Analytics aggregation.
- Alert evaluation.
- Pagination.
- Rate limiting.

19.2 SDK tests

Python:

- Decorators.
- Nested spans.
- Async spans.
- Exception recording.
- Context propagation.
- Batch exporting.
- Retry handling.
- Shutdown.
- Offline behavior.
- Sampling.

TypeScript:

- Trace creation.
- Nested operations.
- Promise handling.
- Context propagation.
- Exporting.
- Retry handling.
- Shutdown.

19.3 Frontend tests

Use component tests and Playwright.

Test:

- Registration.
- Login.
- Project creation.
- API key creation.
- Dashboard loading.
- Trace filtering.
- Trace details.
- Span hierarchy.
- Analytics filters.
- Alert creation.
- Permission errors.
- Empty states.

19.4 Integration tests

The most important integration test:

1. Start PostgreSQL and Redis.
2. Start the API and worker.
3. Create a project.
4. Generate an API key.
5. Run a sample Python agent.
6. Export its spans.
7. Confirm successful ingestion.
8. Confirm database persistence.
9. Open the dashboard.
10. Verify the complete trace.
11. Verify token and cost analytics.

This test must work with real local infrastructure, not mocked database responses.

19.5 Quality gates

Before marking any module complete, run:

Backend:

ruff check .
ruff format --check .
pytest
mypy .

Frontend:

npm run lint
npm run typecheck
npm run test
npm run build

SDK:

Run unit tests.
Run type checks.
Build distribution packages.

Fix all relevant failures.

---

20. DEVELOPMENT ROADMAP

Follow this implementation sequence.

PHASE 0 — Repository foundation

Tasks:

- Inspect repository.
- Create monorepo structure.
- Configure Python tooling.
- Configure Node tooling.
- Add Git ignore.
- Add environment example.
- Add license.
- Add CI workflows.
- Create Docker Compose infrastructure.

Acceptance criteria:

- Repository installs successfully.
- Services can start locally.
- CI runs.
- Documentation explains setup.

PHASE 1 — Backend foundation

Tasks:

- FastAPI application.
- Configuration management.
- PostgreSQL connection.
- SQLAlchemy models.
- Alembic migrations.
- Redis integration.
- Health endpoints.
- Structured logging.
- Error handling.

Acceptance criteria:

- API starts.
- Database migrations run.
- Health checks work.
- Basic integration tests pass.

PHASE 2 — Authentication and projects

Tasks:

- Registration.
- Login.
- Sessions.
- Organizations.
- Memberships.
- Project CRUD.
- API key generation.
- API key verification.
- Authorization middleware.

Acceptance criteria:

- Users can register.
- Users can create organizations.
- Users can create projects.
- Projects can have API keys.
- Unauthorized users cannot access other organizations.

PHASE 3 — Trace ingestion

Tasks:

- OTLP endpoint.
- Protobuf support.
- JSON support where appropriate.
- Authentication.
- Payload validation.
- Redaction.
- Redis queue.
- Worker processing.
- PostgreSQL persistence.
- Duplicate handling.
- Retry handling.

Acceptance criteria:

- Valid traces are accepted.
- Invalid payloads are rejected.
- Events are durably accepted before acknowledgement.
- Parent-child relationships persist correctly.
- Out-of-order spans are supported.

PHASE 4 — Python SDK

Tasks:

- SDK configuration.
- OpenTelemetry integration.
- Trace decorator.
- Async trace decorator.
- Span manager.
- Exception recording.
- Batching.
- Exporting.
- Retry.
- Flush.
- Shutdown.
- PyPI packaging preparation.

Acceptance criteria:

- A Python application can instrument an agent.
- Nested spans appear correctly.
- Errors are captured.
- Application functionality continues if monitoring is temporarily unavailable.

PHASE 5 — Dashboard foundation

Tasks:

- Next.js application.
- Authentication UI.
- Sidebar.
- Project selector.
- Overview.
- Trace explorer.
- Trace details.
- Span tree.
- Timeline.

Acceptance criteria:

- All pages load.
- Backend integration works.
- Real trace data appears.
- Empty and error states work.
- Responsive layout works.

PHASE 6 — Analytics

Tasks:

- Token usage.
- Model statistics.
- Pricing configuration.
- Cost calculations.
- Execution metrics.
- Latency statistics.
- Error metrics.
- Date filtering.

Acceptance criteria:

- Analytics match database records.
- Costs use documented pricing versions.
- Missing pricing is handled correctly.
- Filters work.

PHASE 7 — TypeScript SDK

Tasks:

- SDK client.
- OpenTelemetry integration.
- Async tracing.
- Context propagation.
- Exporter.
- Retry.
- Tests.
- npm package preparation.

Acceptance criteria:

- A TypeScript AI application can export traces.
- Trace hierarchy is preserved.
- SDK lifecycle works.

PHASE 8 — Debugging tools

Tasks:

- Span detail panel.
- Error inspection.
- Trace comparison.
- Read-only replay.
- Execution timeline improvements.

Acceptance criteria:

- Developers can inspect historical failures.
- Trace comparison shows meaningful differences.
- Replay never triggers external side effects.

PHASE 9 — Alerts and production hardening

Tasks:

- Alert configuration.
- Alert evaluation.
- Email notifications.
- Webhooks.
- Retention jobs.
- Backpressure.
- Performance testing.
- Security review.
- Deployment documentation.

Acceptance criteria:

- Alerts trigger correctly.
- Notification retries work.
- Data retention works.
- System behaves predictably under ingestion load.

PHASE 10 — Public release

Tasks:

- Final README.
- Screenshots.
- Installation guide.
- SDK quickstarts.
- Architecture documentation.
- API documentation.
- Contributing guide.
- Security policy.
- License review.
- Version 0.1.0 release.

Acceptance criteria:

- A new developer can install AgentWatch.
- A new developer can connect a Python agent.
- A new developer can see traces in the dashboard.
- A new developer can understand the project through its documentation.

---

21. PERFORMANCE AND RELIABILITY

Build with scalability in mind, but avoid premature complexity.

21.1 Ingestion

Support:

- Batching.
- Bounded queues.
- Configurable payload limits.
- Retry with exponential backoff and jitter.
- Backpressure.
- Duplicate handling.
- Timeouts.
- Graceful shutdown.

Define and document overload behavior.

21.2 Database

Use:

- Appropriate indexes.
- Pagination.
- Connection pooling.
- Transaction boundaries.
- Efficient bulk inserts.
- Query monitoring.
- Retention policies.

21.3 Dashboard

Avoid:

- Loading all traces at once.
- Fetching analytics separately for every chart when one aggregated endpoint is sufficient.
- Unnecessary client-side rendering.
- Repeated API requests.
- Excessive chart animation.

21.4 Observability of AgentWatch

AgentWatch should monitor its own infrastructure.

Capture:

- API request latency.
- Ingestion throughput.
- Queue depth.
- Worker failures.
- Database errors.
- Export failures.
- Resource utilization.

Never create recursive instrumentation loops.

---

22. DOCUMENTATION REQUIREMENTS

Create high-quality documentation.

Required files:

README.md
CONTRIBUTING.md
SECURITY.md
CHANGELOG.md

docs/architecture/overview.md
docs/architecture/data-model.md
docs/architecture/ingestion.md

docs/installation/docker.md
docs/installation/local-development.md

docs/sdk/python.md
docs/sdk/typescript.md

docs/api/overview.md
docs/api/authentication.md
docs/api/ingestion.md

docs/deployment/self-hosting.md
docs/security/privacy.md

README must include:

1. Project introduction.
2. Screenshots or product preview.
3. Features.
4. Architecture.
5. Installation.
6. Quickstart.
7. Python example.
8. TypeScript example.
9. Docker setup.
10. Configuration.
11. Roadmap.
12. Contribution instructions.
13. License.

Documentation must match actual implementation.

Do not document nonexistent features as available.

---

23. GITHUB OPEN-SOURCE STRATEGY

Make the project contributor-friendly.

Create:

- Good first issue labels.
- Feature request templates.
- Bug report templates.
- Pull request template.
- Contribution guidelines.
- Security reporting policy.
- Release notes.
- Version tags.

Keep issues specific and reproducible.

Prioritize developer experience.

Provide example applications demonstrating real integrations.

Do not manufacture GitHub stars, contributors or usage statistics.

Build community through useful software, good documentation and responsive maintenance.

---

24. DEFINITION OF DONE

A feature is complete only when:

- Implementation exists.
- Database changes have migrations.
- API contracts are documented.
- Authorization is implemented.
- Error handling exists.
- Unit tests pass.
- Relevant integration tests pass.
- UI states are implemented where applicable.
- Documentation is updated.
- No important functionality is mocked.
- No secrets are committed.
- Existing functionality still works.

A release is ready only when all required acceptance criteria for that release are satisfied.

---

25. FIRST EXECUTION TASK FOR THE AI AGENT

When this AGENTS.md file is placed in the root of the repository, begin with the following instructions.

Task A — Repository inspection

Inspect:

- Current working directory.
- Existing source files.
- Existing package managers.
- Existing dependencies.
- Existing Git status.
- Existing configuration.
- Existing Docker infrastructure.

Do not delete existing user files.

Task B — Planning

Create:

docs/implementation-plan.md

Include:

- Current repository state.
- Proposed architecture.
- Development phases.
- Dependencies.
- Risks.
- First implementation milestones.

Task C — Foundation implementation

Start Phase 0 and Phase 1.

Implement:

1. Monorepo directory structure.
2. FastAPI backend.
3. PostgreSQL connection.
4. SQLAlchemy setup.
5. Alembic migrations.
6. Redis configuration.
7. Docker Compose.
8. Health endpoints.
9. Configuration management.
10. Initial tests.

Do not start advanced frontend features before the backend foundation is working.

Task D — Verification

Run:

- Backend tests.
- Linting.
- Type checks.
- Docker service health checks.
- Database connectivity tests.

Fix failures.

Task E — Progress report

At the end of the task, provide:

- Files created.
- Files modified.
- Features implemented.
- Commands executed.
- Tests passed.
- Tests failed.
- Outstanding issues.
- Next recommended task.

Task F — Continue development

Once Phase 0 and Phase 1 are complete:

Proceed through the roadmap in order.

Do not stop after generating a plan or creating empty folders.

Implement actual functionality.

Do not claim completion without verification.

---

26. FINAL PRODUCT OBJECTIVE

The final objective is to deliver a working open-source AI observability platform.

The ideal developer experience:

1. Clone AgentWatch.

2. Run Docker Compose.

3. Open the dashboard.

4. Create an account.

5. Create a project.

6. Generate a project API key.

7. Install the AgentWatch SDK.

8. Add a few lines of instrumentation.

9. Execute an AI agent.

10. Open AgentWatch.

11. See the complete trace.

12. Inspect LLM calls and tool operations.

13. Understand errors, latency and costs.

That is the core product experience.

Build AgentWatch to be reliable, easy to integrate, privacy-conscious, extensible and genuinely useful to developers.

Prioritize working software over feature quantity.

Prioritize developer experience over unnecessary complexity.

Prioritize correctness over impressive-looking demonstrations.

The first public release should do a small number of things exceptionally well.