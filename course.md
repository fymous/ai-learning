# AI Engineering Course — Backend Engineer → Production AI Engineer

**Who this is for:** 10 YOE backend engineer, comfortable with systems/APIs/infra, some prior RAG exposure. Zero to minimal ML background assumed.

**Philosophy:** No ML-theory rabbit holes. Every phase ends with a **working, deployed, tested artifact** — not a notebook. You already know how to engineer; we're just teaching you the new primitives (LLMs, embeddings, agents, tool-calling) and bolting them onto skills you already have (APIs, queues, observability, CI/CD).

**Format of every phase:**
- `Concepts` — the minimum theory needed, no more.
- `Hands-on` — what to actually build.
- `Prod checklist` — what separates a toy from something you'd ship at work.
- `Resources` — free/high-signal only.
- `Exit criteria` — how you know you're done and can move on.

Track your progress in [`progress-tracker.md`](./progress-tracker.md).

---

## Phase 0 — Environment & Mental Model (2–3 days)

**Concepts**
- What an LLM API call actually is: HTTP request → tokens in → tokens out. No magic.
- Tokens, context window, temperature/top_p, system vs user vs assistant roles.
- Difference between: base model, instruct/chat model, reasoning model.

**Hands-on**
1. Get API keys: OpenAI + Anthropic (and one open-weight option via [Groq](https://groq.com) or [Ollama](https://ollama.com) locally — free, fast, good for cost-conscious dev loop).
2. Write raw HTTP calls (no SDK, no framework) in Python to: send a chat completion, stream a response, count tokens with `tiktoken`.
3. Set up repo skeleton: `uv` or `poetry` for Python env, `.env` for keys, `pytest`, pre-commit, `ruff`.

**Prod checklist**
- [ ] Secrets never hardcoded — use `.env` + `python-dotenv` or your existing secrets manager.
- [ ] Every LLM call wrapped with timeout + retry (exponential backoff) — treat it like any flaky external API.

**Resources**
- OpenAI API docs (Quickstart + Chat Completions)
- Anthropic API docs (Messages API)
- [tiktoken](https://github.com/openai/tiktoken)

**Exit criteria:** You can explain to a colleague, in one sentence, what a "context window" is and why it matters for cost/latency.

---

## Phase 1 — Prompting & Structured Output (1 week)

**Concepts**
- Zero-shot / few-shot / chain-of-thought.
- Structured output: JSON mode, function calling / tool calling schemas.
- Why prompts are "code" — versioning, testing, and regressions apply here too.

**Hands-on**
1. Build a small CLI tool: takes unstructured text (e.g. a support ticket) → LLM → structured JSON (category, priority, summary) validated against a Pydantic schema.
2. Use function calling / tool calling to make the model call a fake `get_weather(city)` function and handle the round-trip yourself (no framework).
3. Write 10 test cases (golden inputs → expected structured outputs) and run them as `pytest` — this is your first "eval".

**Prod checklist**
- [ ] Schema validation on every LLM JSON output (Pydantic/Zod) — never trust raw output.
- [ ] Prompts live in version-controlled files/templates, not inline strings scattered in code.
- [ ] Fallback behavior defined for malformed output (retry with error fed back, or default).

**Resources**
- OpenAI "Structured Outputs" guide
- Anthropic "Tool use" guide
- Instructor library (for typed structured outputs) — optional but worth 1 hour

**Exit criteria:** A CLI tool with tests that reliably turns messy text into validated JSON, with a documented failure/retry strategy.

---

## Phase 2 — RAG, Properly (2–3 weeks)

You've done basic RAG. This phase makes it production-grade.

**Concepts**
- Embeddings: what they are, cosine similarity, why chunking matters.
- Chunking strategies: fixed-size, semantic, recursive, document-structure-aware.
- Vector DBs: pick **one** and go deep — recommend `pgvector` (you likely already run Postgres) or `Qdrant`.
- Hybrid search: BM25 (keyword) + vector, combined via reciprocal rank fusion.
- Re-ranking: cross-encoder or Cohere/Voyage rerank API.
- RAG failure modes: retrieval miss, context stuffing, lost-in-the-middle, hallucination despite context.

**Hands-on**
1. Pick a real messy dataset (your own DataSense docs, or a set of PDFs/Confluence exports).
2. Build ingestion pipeline: parse → chunk → embed → store, idempotent and re-runnable (this is where your data-eng instincts kick in — treat it like an ETL pipeline).
3. Add hybrid search + reranking.
4. Add citations: every answer must point back to source chunk/doc.
5. Build an eval set (20–30 Q&A pairs) and score with [RAGAS](https://github.com/explodinggears/ragas) or a custom faithfulness/groundedness check using an LLM-as-judge.

**Prod checklist**
- [ ] Ingestion is idempotent, incremental (don't re-embed unchanged docs), and observable (logs on doc counts, failures).
- [ ] Retrieval latency measured (p50/p95) separately from generation latency.
- [ ] Eval harness runs in CI whenever prompts/chunking/retrieval logic changes — treat evals as regression tests.
- [ ] Cost per query tracked (embedding cost + generation cost).

**Resources**
- Pinecone/Qdrant "RAG from scratch" tutorials
- RAGAS docs
- "Lost in the Middle" paper (just the abstract/findings, skip the math)

**Exit criteria:** A RAG service (API endpoint, not a notebook) with an automated eval score you can point to and say "84% faithfulness" and explain what would improve it.

---

## Phase 3 — Agentic AI Foundations (2 weeks)

**Concepts**
- What makes something an "agent" vs a script: the LLM decides control flow (which tool, when to stop), not you.
- ReAct pattern (reason → act → observe loop).
- Planner-executor pattern, single-agent vs multi-agent.
- When NOT to use an agent — most "agentic" problems are better solved as a fixed pipeline. Agents are for genuinely unpredictable control flow.

**Hands-on**
1. Build a ReAct-style agent **from scratch** (plain Python, a loop, and tool-calling) with 2–3 tools (web search, calculator, your RAG service from Phase 2). Do this before touching a framework — you need to see what LangGraph is abstracting.
2. Only after that: rebuild the same agent in **LangGraph**. Compare the code.
3. Learn LangGraph's core primitives: state, nodes, edges, conditional routing, checkpointing/persistence, human-in-the-loop interrupts.

**Prod checklist**
- [ ] Max iteration / max tool-call limits (agents can loop forever — always cap it).
- [ ] Every tool call logged with input/output for debuggability.
- [ ] Timeout per step and for the whole agent run.

**Resources**
- LangGraph official docs + tutorials (start with "Quickstart", then "Agentic RAG" tutorial)
- ReAct paper (just the concept, skip proofs)
- Anthropic's "Building Effective Agents" blog post — excellent, practical, framework-agnostic

**Exit criteria:** You can articulate, unprompted, why you'd choose a fixed pipeline vs a graph vs a full autonomous agent for a given problem.

---

## Phase 4 — Model Context Protocol (MCP) (3–5 days)

**Concepts**
- MCP = standardized client-server protocol for exposing tools/resources/prompts to any LLM client (Claude, Cursor, etc.) — "USB-C for AI tools."
- Architecture: MCP host (e.g. Cursor/Claude Desktop) ↔ MCP client ↔ MCP server (your code).
- Primitives: Tools (functions the model can call), Resources (data it can read), Prompts (reusable templates).

**Hands-on**
1. Build a minimal MCP server (Python SDK or TypeScript SDK) wrapping something real — e.g. a tool that queries your company's internal API or a database.
2. Connect it to Claude Desktop or Cursor and drive it from a real conversation.
3. Compare: expose the same capability as (a) a LangGraph tool directly, and (b) an MCP server. Understand when MCP's cross-client portability actually matters (multiple AI tools needing the same capability) vs when it's overkill (one-off agent-specific tool).

**Prod checklist**
- [ ] Auth on the MCP server (don't expose internal systems unauthenticated).
- [ ] Input validation on every exposed tool — the model output is untrusted input.

**Resources**
- modelcontextprotocol.io — official docs + "Build a server" quickstart
- Official MCP server examples repo (github.com/modelcontextprotocol/servers)

**Exit criteria:** A working MCP server you personally use day-to-day inside Cursor/Claude.

---

## Phase 5 — Multi-Agent Systems & Advanced Orchestration (1–2 weeks)

**Concepts**
- Multi-agent patterns: supervisor/orchestrator-worker, hierarchical teams, peer-to-peer handoff.
- Shared state vs isolated state per agent; message passing.
- Framework landscape: LangGraph (graph-native), CrewAI (role-based, simpler), OpenAI Swarm/Agents SDK (lightweight handoffs) — know the trade-offs, don't learn all of them deeply.

**Hands-on**
1. Extend your Phase 3 agent into a supervisor + 2 specialist sub-agents (e.g. a "researcher" agent using RAG + a "writer" agent) using LangGraph's multi-agent patterns.
2. Add persistence (checkpointing) so a run can pause for human approval and resume.

**Prod checklist**
- [ ] Clear ownership of state between agents — avoid silent state corruption.
- [ ] Circuit breaker: if sub-agents loop/disagree, escalate to human rather than spin forever.

**Resources**
- LangGraph "Multi-agent systems" tutorial
- LangGraph "Human-in-the-loop" guide

**Exit criteria:** A multi-agent workflow that can pause for human approval mid-run and resume from persisted state.

---

## Phase 6 — Evaluation & Observability (1 week, but ongoing forever after)

**Concepts**
- Why evals matter more than prompt cleverness — this is the actual engineering discipline of AI engineering.
- Types of evals: exact-match, LLM-as-judge, human eval, A/B in production.
- Tracing: every LLM call, tool call, and agent step should be traceable like a distributed trace.

**Hands-on**
1. Instrument every project so far with [LangSmith](https://smith.langchain.com) or [Langfuse](https://langfuse.com) (open-source, self-hostable — recommended given your infra background) tracing.
2. Build a small eval suite (dataset + scoring function) that runs automatically and produces a dashboard/score over time.
3. Set up basic alerting: cost spike, latency spike, eval score regression.

**Prod checklist**
- [ ] Every prompt change requires an eval run before merge (treat it like a CI gate).
- [ ] Cost and latency dashboards per feature/agent.
- [ ] PII/sensitive-data redaction in logs and traces.

**Resources**
- Langfuse docs (self-host quickstart)
- LangSmith docs
- "Your AI product needs evals" (Hamel Husain's blog — widely regarded as the best practical writeup)

**Exit criteria:** Every project from Phase 2 onward has tracing + an automated eval score visible in a dashboard.

---

## Phase 7 — Production Hardening (1–2 weeks)

**Concepts**
- Cost optimization: model routing (cheap model for easy tasks, expensive for hard), prompt caching, response caching.
- Latency: streaming responses, parallel tool calls, speculative/smaller-model drafting.
- Safety: prompt injection (especially dangerous for agents with tool access), output filtering, rate limiting, PII handling.
- Deployment: containerize your agent/RAG service, put behind your usual API gateway, autoscale like any other service.

**Hands-on**
1. Add model routing to one of your agents (e.g. a small model classifies intent, routes to cheap vs expensive model).
2. Add prompt-injection defenses to your MCP/tool-calling agent (e.g. sandboxing tool outputs, not letting retrieved content directly trigger tool calls without validation).
3. Containerize and deploy your RAG + agent service (Docker, your usual CI/CD, behind a load balancer) — this should feel completely familiar to you.

**Prod checklist**
- [ ] Rate limiting and per-user cost caps.
- [ ] Prompt injection test cases in your eval suite (adversarial inputs).
- [ ] Rollback plan for a bad prompt/model deploy, same as any other service deploy.

**Resources**
- OWASP "Top 10 for LLM Applications"
- Anthropic/OpenAI safety best-practices docs

**Exit criteria:** Your capstone (Phase 8) is deployed as a real service with monitoring, rate limits, and a rollback plan — indistinguishable in rigor from any other production backend service you've shipped.

---

## Phase 8 — Capstone Project (2–3 weeks)

Build one end-to-end system that touches everything above:

**"Agentic RAG assistant over a real, messy dataset"**
- Ingestion pipeline (Phase 2) over real docs (yours, or public — e.g. a large open-source project's docs).
- Hybrid search + reranking + citations.
- LangGraph agent (Phase 3/5) that can: answer via RAG, call at least one external tool/API, and hand off to a human when uncertain.
- Exposed as an MCP server (Phase 4) so it's usable from Cursor/Claude directly, **and** as a normal REST API for other services.
- Full tracing + eval dashboard (Phase 6).
- Deployed, containerized, with cost/latency/rate-limit guardrails (Phase 7).

This single project, done well, is a stronger signal than any certificate.

---

## Suggested Pace

| Weeks | Phases |
|---|---|
| 1 | Phase 0 + 1 |
| 2–4 | Phase 2 (RAG deep dive) |
| 5–6 | Phase 3 (agents) |
| 7 | Phase 4 (MCP) |
| 8–9 | Phase 5 (multi-agent) |
| 10 | Phase 6 (evals/observability — retrofit onto everything) |
| 11–12 | Phase 7 (hardening) |
| 13–15 | Phase 8 (capstone) |

~3.5 months at evenings/weekends pace. Compress if full-time.

## Ground Rules

1. **No project is "done" without tests/evals.** A prompt without a test suite is a liability, not a feature.
2. **Build before framework.** Always do the "from scratch" version first (Phase 3 rule) so frameworks are additive, not magical.
3. **Ship, don't collect notebooks.** Every phase artifact should be runnable as a service/CLI, not just a Jupyter cell.
4. **Re-use one dataset/domain across phases** where possible (e.g. your own work docs) — momentum compounds when you're not context-switching problems every phase.
