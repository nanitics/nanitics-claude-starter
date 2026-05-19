---
name: nanitics-doc-map
description: Map of which Nanitics guide and example covers which topic. Live URLs only — content is fetched at runtime.
type: reference
---

# Nanitics Doc Map

A starting-point index for skills and agents that need to consult the canonical Nanitics documentation. **This file never restates SDK behaviour.** It lists what is available and where to fetch it; the content lives at the canonical URLs.

## URL conventions

- **Guides (browse):** `https://github.com/nanitics/nanitics/blob/main/docs/guides/<topic>.md`
- **Guides (raw, for WebFetch):** `https://raw.githubusercontent.com/nanitics/nanitics/main/docs/guides/<topic>.md`
- **Examples (browse):** `https://github.com/nanitics/nanitics/tree/main/examples/<theme>/<file>.py`
- **Examples (raw):** `https://raw.githubusercontent.com/nanitics/nanitics/main/examples/<theme>/<file>.py`
- **API reference:** `https://docs.nanitics.dev/`. The landing page (`nanitics.html`) describes the subpackage layout; per-symbol anchors live on the per-subpackage pages — `nanitics/strategies.html`, `nanitics/memory.html`, `nanitics/composition.html`, `nanitics/tracing.html`, `nanitics/errors.html`, `nanitics/hitl.html`, `nanitics/evaluation.html`, `nanitics/planning.html`, `nanitics/context.html`, `nanitics/safety.html`, `nanitics/tools.html`, `nanitics/infrastructure.html`, `nanitics/patterns.html`, `nanitics/specialized.html`.
- **Machine-readable doc index:** `https://docs.nanitics.dev/llms.txt` — lists every public symbol with its exact hosted-docs URL. Fetch this first when a skill needs to look up where a symbol is documented.
- **Vision (what Nanitics is and how it evolves):** `https://raw.githubusercontent.com/nanitics/nanitics/main/docs/vision.md`

Note: the docs reflect `main`. If your project pins to an older Nanitics release, the source docstrings inside `.venv/lib/python*/site-packages/nanitics/` are authoritative for that version.

---

## Guides — by topic

| Topic | Guide | When to fetch |
|---|---|---|
| First agent walkthrough | `getting-started.md` | New project, smoke build, "what does the agent loop look like?" |
| Agent loop, messages, LLM clients | `core-concepts.md` | Foundation reading before any architecture decision |
| Which agent strategy to use | `agent-types.md` | Choosing between ReAct / Reasoning / ReWOO / CodeAct / Reflexion / LATS / TreeOfThought |
| Tool construction and composition | `tools.md` | Designing tools; deciding between function tool, conditional tool, MCP, composition |
| Reference catalog of shipped tools | `built-in-tools.md` | When picking shipped vs MCP vs custom |
| Error categories and recovery | `error-handling.md` | RETRYABLE/CORRECTABLE/FATAL classification, correction prompts |
| Truncation vs summarization | `context-management.md` | Long conversations, agents that lose track |
| Memory types and selection | `memory.md` | Working, episodic, long-term, semantic, shared, persistent (Postgres pgvector) |
| Output quality gates | `evaluation.md` | ProgrammaticEvaluator, LLMEvaluator, CompositeEvaluator, revision loops |
| Mock-based testing | `testing.md` | Test patterns for agents, tools, multi-agent systems |
| Plan/goal primitives | `planning.md` | Plan-first execution, goal tracking, plan adherence |
| Workflow primitives | `orchestration.md` | Sequential, Parallel, DAG, Loop, MapReduce, Conditional, plan_to_workflow |
| Multi-agent primitives | `multi-agent-foundations.md` | Agent-as-tool, handoff, context transfer, broadcast, message bus, peer network |
| Multi-agent coordination patterns | `multi-agent-coordination.md` | Supervisor, orchestrator, blackboard, bidding, debate, consensus, judge router |
| Human-in-the-loop | `human-in-the-loop.md` | Approval gates, revision gates, approval-wrapped tools, async HITL, durable resume |
| Safety primitives | `safety.md` | Iteration limits, cancellation, sandboxing |
| Trust boundaries, prompt injection | `security.md` | Production hardening, redaction, DockerSandbox limits, API-key handling |
| Event-based tracing | `observability.md` | EventEmitter, TraceCollector, TraceStore, Observatory |
| Mount the Observatory in your app | `observatory-integration.md` | Custom view/panel registration; for-production seams |
| Stream events as SSE | `streaming.md` | Server-Sent Events out of the process |
| Backend implementation patterns | `building-applications.md` | API server, SSE streaming, persistence, HITL endpoints |
| Pre-launch operational decisions | `production.md` | Operational decision index |
| Full-stack deployment | `deployment.md` | Compose, take-to-own-infra, resource and shutdown patterns |
| Running against a local model | `local-llms.md` | Ollama, vLLM, LM Studio via OpenAI-compatible interfaces |
| System design decision sequence | `architecture-guide.md` | Used by `/design` — the requirements→architecture walk |
| Debugging misbehaving agents | `diagnosing-agent-issues.md` | Referenced by `/diagnose` |

Index: `https://github.com/nanitics/nanitics/blob/main/docs/guides/README.md`.

---

## Examples — by theme

| Theme | Path | Covers |
|---|---|---|
| Composed showcase | `examples/homepage.py` | ReAct + Reflexion + AgentTool with self-correction |
| Agents | `examples/agents/` | react, reasoning, reflexion, rewoo, codeact, lats, tree-of-thought, multimodal |
| Tools | `examples/tools/` | tool basics, multi-tool packages, system prompt builder, event emitter, web search, conditional tools, MCP, http/file, sandbox, code execution |
| Memory | `examples/memory/` | working, episodic, long-term, semantic, shared, persistent (Postgres pgvector) |
| Context | `examples/context/` | ContextManager, TruncationPolicy, SummarizationPolicy |
| Control | `examples/control/` | Iteration limits, cancellation, error handling |
| Evaluation | `examples/evaluation/` | ProgrammaticEvaluator, LLMEvaluator, CompositeEvaluator, revision loops |
| Planning | `examples/planning/` | PlanningCapability, Goals, GoalSatisfactionEvaluator |
| Multi-agent | `examples/multi_agent/` | agent_tool, handoff, context_transfer, broadcast, message_bus, peer_network, supervisor, orchestrator, bidding, judge_router, blackboard, debate, consensus |
| Workflows | `examples/workflows/` | sequential, parallel, DAG, loop, map_reduce, conditional, plan_to_workflow |
| HITL | `examples/hitl/` | approval_gate, revision_gate, approval_wrapped_tool, hitl_tools, async_hitl |
| Providers | `examples/providers/` | llm_routing, litellm_adapter, openai_client, real_llm_quickstart |
| Durability | `examples/durability/` | checkpoint_suspension, durable_resume_service |
| Observability | `examples/observability/` | trace_collection, instrumented_client, redaction_hook |

Index: `https://github.com/nanitics/nanitics/blob/main/examples/README.md`.

---

## How skills use this map

1. **`/ask`** — match the question to a topic above, fetch the raw guide URL, answer with citations.
2. **`/design`** — walks `architecture-guide.md` as its outline, fetches per-decision guides as it goes (agent-types, tools, memory, orchestration, multi-agent-foundations, hitl, evaluation, observability).
3. **`/plan`** — fetches the guides for primitives named in `design.md`, plus relevant examples.
4. **`/implement`** — fetches the example(s) closest to the pattern being implemented before coding.
5. **`/diagnose`** — fetches the guide for the primitive in play; for SDK-layer suspicions, also reads source under `.venv/lib/python*/site-packages/nanitics/`.

When a skill cannot fetch a URL (no network, 404), it states that explicitly and asks the human for guidance instead of guessing.
