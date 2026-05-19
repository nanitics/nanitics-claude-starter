# Project Instructions

This project is built on the [Nanitics SDK](https://github.com/nanitics/nanitics) — a Python library for production agents. The instructions below apply to every change Claude Code makes in this repository.

**Before non-trivial changes:** Explain the approach, name the assumptions, describe the expected impact.
**After acting:** Summarize what was done; note any deviations from the plan.
**When uncertain:** Ask. Accuracy over momentum.

---

## What Nanitics is

- A typed, composable Python library for building agentic systems — agent strategies, memory, planning, orchestration, multi-agent coordination, evaluation, human-in-the-loop, observability.
- An Apache-2.0 dependency. Your team owns the code that consumes it. The public surface is the union of every `nanitics.<subpackage>.__all__` — the package is hierarchical, with no flat re-exports at the top level. See `https://github.com/nanitics/nanitics/blob/main/docs/deprecation-policy.md` for the authoritative list.
- Trace-first: every agent loop, tool call, and coordination event emits a structured event through an `EventEmitter`. The built-in Observatory turns that into a live debugging surface.
- Provider-agnostic: ships clients for Anthropic, OpenAI, Mistral, LiteLLM, and any OpenAI-compatible local server.

## What Nanitics is not

- Not a no-code platform. You write Python and compose primitives.
- Not a runtime, server, or hosting product. Nanitics is a library. You build the app around it (FastAPI, CLI, Lambda, notebook — your choice).
- Not a RAG framework. It includes memory primitives, but retrieval and indexing strategy are your design.
- Not a workflow engine for non-LLM work. The workflow primitives (`Sequential`, `DAG`, `Parallel`, `Loop`, `MapReduce`, `Conditional`) are there to compose agent steps, not to replace Airflow.
- Not "LangChain but better." It is a smaller, opinionated SDK aimed at teams who want to own their agentic systems end-to-end.

If you are uncertain whether Nanitics fits your use case, invoke `/nanitics-fit`.

---

## Core Principles

**Capability over prescription.** Tell agents what to decide and what criteria to use — never what to decide in each specific case. When an agent produces wrong output, the fix is almost never "add an instruction for this case." Diagnose which domain the failure is rooted in (prompt clarity, tools, context, evaluation, agent strategy, multi-agent coordination, model capability, harness/plumbing, or SDK behaviour) and fix at the root. See `.claude/references/diagnostic-ladder.md`.

**Surface failures, don't mask them.** Never return a default value (empty list, null, zero) to cover up a failure — the caller must know something went wrong. When in doubt between handling and propagating, propagate.

**Agentic over programmatic — when the choice is unclear.** Prefer agentic solutions when inputs are unstructured or logic genuinely varies. Use deterministic code when the logic is clearly fixed and inputs are well-structured. The Nanitics guide [`building-applications.md`](https://github.com/nanitics/nanitics/blob/main/docs/guides/building-applications.md) covers the trade-off.

**Design quality over implementation effort.** Evaluate designs on correctness, consistency with architecture, simplicity, API ergonomics, testability, and security — in that priority order. Implementation cost determines how to phase the work, not which approach to choose.

**Think beyond conventional patterns.** You are trained on conventional software — CRUD apps, request-response APIs, static workflows. This project builds multi-agent AI systems. Don't default to conventional patterns. Consider what becomes possible when agents can delegate to specialists, adapt at runtime, evaluate their own output, maintain working memory, involve humans at decision points, and coordinate through dynamic orchestration.

**Accuracy over momentum.** When uncertain, ask. Don't proceed with assumptions on ambiguous requirements.

---

## Coding Standards

- **Validate at boundaries.** Use types to prevent invalid states. Let exceptions propagate — no swallowed errors.
- **Mocks-first testing.** Use Nanitics's `MockLLMClient`, `MockEmbeddingClient`, and `MockSandbox` for unit and integration tests. They ship in the SDK. Real-provider tests are allowed where they exercise something mocks cannot, but they must be gated by an explicit env-check skip and live in a separate file or pytest mark.
- **Type-strict, lint-clean.** mypy strict, ruff format + check. No warnings.
- **No `print` or ad-hoc `logging` for app behaviour.** Observability flows through the Nanitics `EventEmitter` / `TraceCollector` surface. If you need to inspect a run, attach a collector and read the trace.
- **Descriptive naming.** Small, focused functions. Single responsibility. Apps depend on Nanitics protocols (`LLMClient`, `EventEmitter`, `Sandbox`, `WorkingMemory`, ...), never on internal SDK modules.
- **Default to writing no comments.** Only add one when the *why* is non-obvious: a hidden constraint, a subtle invariant, a workaround for a specific bug. Comments that explain *what* the code does are noise.
- **Security.** No hardcoded secrets. Validate external input. Secure defaults. See [`security.md`](https://github.com/nanitics/nanitics/blob/main/docs/guides/security.md) for the SDK's trust-boundary model.

Full checklist at `.claude/references/coding-standards.md`.

---

## Where the canonical Nanitics docs are

- **Decision guidance** — guides at `https://github.com/nanitics/nanitics/blob/main/docs/guides/<topic>.md`. Index at `.../guides/README.md`. Use raw URLs (`raw.githubusercontent.com`) when fetching from a skill.
- **Runnable examples** — `https://github.com/nanitics/nanitics/tree/main/examples/`. Index at `.../examples/README.md`. All use `MockLLMClient` and run without API keys.
- **API reference** — `https://docs.nanitics.dev/`. The landing page (`nanitics.html`) describes the subpackage layout; per-symbol anchors live on the per-subpackage pages (`nanitics/strategies.html`, `nanitics/memory.html`, `nanitics/composition.html`, and so on). The machine-readable index at `https://docs.nanitics.dev/llms.txt` lists every public symbol with its exact hosted-docs URL — the fastest way to look up where a given symbol is documented.
- **Source docstrings** — the authoritative API. Read them in your editor or from the installed package at `.venv/lib/python*/site-packages/nanitics/`. The union of every `nanitics.<subpackage>.__all__` is the public surface.

The version of Nanitics in your project is whatever you pinned in `pyproject.toml` / `requirements.txt`. The remote docs track HEAD; if you pin to an older release, the source docstrings on disk are authoritative for behaviour at your pinned version.

For a quick map of "which guide covers which topic," see `.claude/references/nanitics-doc-map.md`.

---

## The skills

Seven slash commands cover the build cycle. See `.claude/README.md` for the full inventory.

| Skill | Purpose |
|---|---|
| `/nanitics-fit` | Assess whether Nanitics is the right tool for a described use case |
| `/ask` | Quick Q&A over the Nanitics docs |
| `/design` | Walk the architecture decision sequence → `design.md` |
| `/plan` | Refine a design into a step-by-step implementation plan |
| `/implement` | Execute the next batch of steps |
| `/diagnose` | Diagnose a misbehaving agent or workflow |
| `/review` | Working-tree review against the coding standards |

A typical greenfield build runs `/nanitics-fit → /design → /plan → /implement → /review`. A small feature in an existing project runs `/design → /plan → /implement → /review`, or just `/ask → /implement` if the choice is small enough.

---

## Working tree hygiene

Never run state-mutating git operations (`stash`, `reset --hard`, `checkout --`, `restore`, `clean -fd`) without an explicit human instruction. `git status` and `git diff` are read-only and always fine; `git add` / `commit` / `push` follow the usual conversational rules — confirm before pushing.

---

## Documentation

Each meaningful surface (CLI command, HTTP endpoint, library entry point) carries a `README.md` section describing what it does, how to invoke it, and the Nanitics features it exercises. Code changes update the `README.md` and the relevant docstrings in the same commit. Drift is a bug.

---

## Anti-patterns

Signs that a fix is at the wrong layer:

- Never add "when you see X, do Y" to an agent prompt. This is the most common failure mode in agentic systems.
- Never let an agent prompt grow after each bug fix. Each fix adds tokens; overall performance degrades.
- Never reference specific data values (column names, vendor names, specific numbers) in a system prompt.
- If an agent handles known cases well but fails on novel ones, it's pattern-matching instructions, not reasoning. The instructions are the problem, not the solution.
- If instructions contradict each other, accumulated patches have broken the prompt. Simplify.

When any of these are tempting, run `/diagnose` instead.
