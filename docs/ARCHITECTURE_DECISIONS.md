# Architecture Decision Records

Format for each decision: Context → Options considered → Decision → Consequences. You will write these yourself from P1 M5 onwards; I'll review them like an architect would.

---

## ADR-001: Learning repo outside OneDrive

- **Date:** 2026-12-14
- **Context:** Repo needs `.git` and `.venv` folders with thousands of small files.
- **Options:** (a) OneDrive desktop folder; (b) `C:\dev`.
- **Decision:** `C:\dev\ai-mentorship`.
- **Consequences:** No sync conflicts or file locks. Backups come from pushing to GitHub instead of OneDrive.

## ADR-002: Start with a local LLM via raw HTTP

- **Date:** 2026-12-14
- **Context:** Project 1 needs an LLM; the goal is understanding, not speed of delivery.
- **Options:** (a) Hosted API (Anthropic/OpenAI) via SDK; (b) Ollama via SDK; (c) Ollama via raw HTTP.
- **Decision:** (c) for M1–M2, then revisit.
- **Consequences:** Free and offline; you see request/response structure directly. `llama3.2:3b` is weak at tool calling and reasoning, so we may add a hosted model at M4 — that will be its own ADR.
