# Tech Stack

Rule: a tool is added only when a concrete need appears, with the reason written here.

## Environment (verified 2026-12-14)

| Tool | Version | Notes |
|---|---|---|
| OS | Windows 11 | |
| Python | 3.12.7 | Use a per-project `.venv` |
| Git | 2.55 | |
| Ollama | 0.40.22 | Model: `llama3.2:3b` |

## Adopted

| Tool | Why | Introduced |
|---|---|---|
| Python + venv | Core language; isolated dependencies per project | Week 1 |
| NumPy | Implement attention / next-token prediction from scratch | Week 1 |
| Ollama (`llama3.2:3b`) | Free, local, no API key; enough for P1 M1–M4 | Week 1 |
| pytest | Testing from the first milestone | Week 1 |

## Planned (not yet introduced)

| Tool | When | Reason | Alternatives to compare |
|---|---|---|---|
| `httpx` | P1 M1 | Talk to Ollama's HTTP API directly so you see the raw protocol | `requests`, `ollama` SDK |
| Pydantic | P1 M3 | Validate structured LLM outputs | dataclasses + manual checks |
| FastAPI | P1 M5 | Async, typed, auto docs | Flask, Django |
| SQLite → PostgreSQL | P1 M6 | Start simple, migrate when concurrency/features needed | — |
| ChromaDB → pgvector | P2 | Easy start; pgvector when you already run Postgres | Qdrant, Weaviate |
| PyTorch | Phase 3 | Deep learning | JAX |
| Scikit-learn, Pandas | Phase 2 / P4 | Classic ML | — |
| LangGraph | P3 | Stateful agent workflows — only after building a raw agent loop | Hand-written loop |
| Docker, GitHub Actions | Phase 7 | Reproducible deploys, CI | — |

Frameworks (LangChain, LangGraph) come **after** you have built the same thing by hand once.
