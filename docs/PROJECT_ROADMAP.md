# Project Roadmap

## Decision (2026-12-14): Option B

- **Main project:** Agent Cost Intelligence (ACI) at `C:\dev\agent-cost-intelligence`. Its product docs live in that repo; personal learning progress stays here (private).
- **This repo:** smaller, alongside ACI — transformer exercises from scratch and the ML track that ACI doesn't need.
- The earlier five-project plan (Personal Assistant, RAG Assistant, Agentic Platform, ML App, Enterprise Solution) is **superseded**. Parts may come back later only if they serve ACI or a clear career gap.

## Time split (~2 h/day)

| Track | Share | Where |
|---|---|---|
| ACI milestones (theory + build) | ~5 days/week | `agent-cost-intelligence` |
| LLM internals, NumPy → Pandas → Scikit-learn | ~1 day/week | `ai-mentorship/exercises` |

## ACI milestones

| M | Milestone | Learning focus | Status |
|---|---|---|---|
| M1 | Cost calculation core | Tokenization, pricing models, Decimal, Pydantic, pytest | NOT_STARTED (next) |
| M2 | Provider usage extraction | API response formats, streaming usage, adapter pattern | NOT_STARTED |
| M3 | Python SDK | Client wrapping, fail-safe design, packaging, async, logging | NOT_STARTED |
| M4 | Ingest backend | FastAPI, PostgreSQL, Alembic, auth, multi-tenancy, idempotency | NOT_STARTED |
| M5 | Attribution & analytics API | Aggregations, indexing, time-series | NOT_STARTED |
| M6 | Dashboard — **MVP complete** | Next.js, TypeScript, data viz | NOT_STARTED |
| M7 | Traces & spans | OpenTelemetry, agent loops | NOT_STARTED |
| M8 | Budgets, alerts, anomalies | Statistics, forecasting | NOT_STARTED |
| M9 | Optimisation recommendations | Cost vs quality, evaluation | NOT_STARTED |
| M10 | OpenAI-compatible gateway | Proxies, streaming, rate limiting | NOT_STARTED |
| M11 | Docker, CI/CD, deployment | Containers, GitHub Actions, cloud | NOT_STARTED |

## Side track (this repo)

| Exercise | Status |
|---|---|
| Next-token prediction | PRACTICE_PENDING |
| Scaled dot-product attention | PRACTICE_PENDING |
| NumPy / linear algebra foundations | NOT_STARTED |
| Pandas, Scikit-learn | NOT_STARTED |
