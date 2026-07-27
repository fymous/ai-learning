# Progress Tracker

Check items off as you complete them. See [`course.md`](./course.md) for full details on each phase.

## Phase 0 — Environment & Mental Model
- [ ] API keys set up (OpenAI, Anthropic, Groq/Ollama)
- [ ] Raw HTTP chat completion call (no SDK)
- [ ] Streaming response working
- [ ] Token counting with tiktoken
- [ ] Repo skeleton (env manager, pytest, ruff, pre-commit)

## Phase 1 — Prompting & Structured Output
- [ ] CLI: unstructured text → validated JSON (Pydantic)
- [ ] Manual function/tool-calling round trip implemented
- [ ] 10 golden test cases running via pytest
- [ ] Prompts externalized to version-controlled files

## Phase 2 — RAG, Properly
- [ ] Dataset chosen
- [ ] Ingestion pipeline (parse → chunk → embed → store), idempotent
- [ ] Vector DB chosen and running (pgvector/Qdrant)
- [ ] Hybrid search (BM25 + vector) implemented
- [ ] Reranking added
- [ ] Citations returned with every answer
- [ ] Eval set (20-30 Q&A pairs) built
- [ ] RAGAS or custom faithfulness scoring running
- [ ] Latency (p50/p95) and cost per query tracked

## Phase 3 — Agentic AI Foundations
- [ ] ReAct agent built from scratch (no framework)
- [ ] Same agent rebuilt in LangGraph
- [ ] Conditional routing / checkpointing understood
- [ ] Max iteration & timeout guardrails added
- [ ] Tool call logging in place

## Phase 4 — Model Context Protocol (MCP)
- [ ] Minimal MCP server built
- [ ] Connected to Claude Desktop / Cursor and used live
- [ ] Auth + input validation on exposed tools

## Phase 5 — Multi-Agent Systems
- [ ] Supervisor + 2 specialist sub-agents built
- [ ] Persistence/checkpointing added
- [ ] Human-in-the-loop pause/resume working

## Phase 6 — Evaluation & Observability
- [ ] LangSmith or Langfuse tracing added to all projects
- [ ] Automated eval suite with dashboard/score over time
- [ ] Cost/latency/eval-regression alerting set up

## Phase 7 — Production Hardening
- [ ] Model routing (cheap vs expensive) implemented
- [ ] Prompt-injection test cases + defenses added
- [ ] Service containerized and deployed
- [ ] Rate limiting + per-user cost caps
- [ ] Rollback plan documented

## Phase 8 — Capstone
- [ ] Ingestion + hybrid RAG over real dataset
- [ ] LangGraph agent with tool + human handoff
- [ ] Exposed as both MCP server and REST API
- [ ] Full tracing + eval dashboard
- [ ] Deployed with guardrails (cost/rate/rollback)

---

**Notes / learnings log** (add dated entries as you go):

- 
