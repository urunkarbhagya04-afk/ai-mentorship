# Project Roadmap

Projects are built progressively and reuse components. Only one project is active at a time.

| # | Project | Status | Primary roles |
|---|---|---|---|
| 1 | Personal AI Assistant | NOT_STARTED (next) | AI Eng |
| 2 | Enterprise RAG Knowledge Assistant | NOT_STARTED | AI Eng, FDE |
| 3 | Agentic AI Workflow Platform | NOT_STARTED | AI Eng, Architect |
| 4 | Machine Learning Application | NOT_STARTED | MLE |
| 5 | End-to-End Enterprise AI Solution | NOT_STARTED | All four |

## Integrated timeline (draft — revised after diagnostic)

| Weeks | Learning focus | Project work |
|---|---|---|
| 1–3 | Finish LLM foundations; NumPy + linear algebra | P1 M1–M2 |
| 4–7 | FastAPI, Pydantic, structured outputs, tool calling, testing | P1 M3–M6 |
| 8–12 | Embeddings, chunking, ChromaDB, retrieval eval; FDE discovery | P2 |
| Ongoing (~15%) | NumPy → Pandas → Scikit-learn | Feeds P4 |
| Later | LangGraph, MCP; Docker, CI/CD, cloud | P3, P4, P5 |

## Project 1 – Personal AI Assistant: milestones

Each milestone ends with: working code, tests where relevant, a short write-up, and a code review.

| M | Milestone | Key concepts | Status |
|---|---|---|---|
| M1 | CLI chat with local LLM (Ollama HTTP API, no framework) | HTTP, JSON, streaming, error handling | NOT_STARTED |
| M2 | Conversation history + context-window management | Message roles, token budgeting, truncation/summarisation | NOT_STARTED |
| M3 | Structured outputs with validation | Pydantic, JSON schema, retries | NOT_STARTED |
| M4 | Tool / function calling (2–3 real tools) | Tool schemas, dispatch loop, safety | NOT_STARTED |
| M5 | FastAPI backend + tests | REST design, async, pytest | NOT_STARTED |
| M6 | Persistent memory (SQLite → PostgreSQL) | DB schema, retrieval of past context | NOT_STARTED |
| M7 | Logging, config, secrets handling | Structured logging, env vars | NOT_STARTED |
| M8 | MCP integration | MCP client/server | NOT_STARTED |
| M9 | Simple frontend + auth | — | NOT_STARTED |
| M10 | Voice input (optional) | Speech-to-text | NOT_STARTED |
