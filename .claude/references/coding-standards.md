---
name: coding-standards
description: Single-source coding-standards checklist for changes in a Nanitics-based project
type: reference
---

# Coding Standards

Single source of truth for the standards every change in this project meets. Skills and agents link here — they do not restate this content.

Evaluate every change that adds, modifies, or removes runtime behaviour against the layers below. State "No impact" explicitly where applicable — silence is not equivalent to a conscious decision.

---

## 1. Types and error handling

- mypy strict. No `Any` without a comment explaining why. No `# type: ignore` without a reason.
- Validate at boundaries (user input, external APIs). Do not validate internally — trust your own types.
- Let exceptions propagate. Never return a default value (empty list, null, zero) that hides a failure from the caller.
- When in doubt between handling and propagating an error, propagate. The caller has the context to decide.
- Use the Nanitics error taxonomy where applicable: `classify_error` distinguishes RETRYABLE / CORRECTABLE / FATAL for tool errors. See [`error-handling.md`](https://github.com/nanitics/nanitics/blob/main/docs/guides/error-handling.md).

## 2. Tracing / Observability

Apps observe their agents through the Nanitics `EventEmitter` surface — typically `InMemoryEmitter` for tests, `TraceCollector` + a `TraceStore` for runs that need to be analysed later.

- Every agent and workflow attaches an emitter. No silent runs.
- For each new runtime behaviour: is it observable through an existing event? If not, does the SDK already provide a relevant event type, or is the behaviour genuinely new?
- For runs a human or `/diagnose` will examine later, persist the trace via `TraceCollector` + `PostgresTraceStore` (or `InMemoryPersistentTraceStore` for tests).
- Never use `print` or ad-hoc `logging` for app behaviour. If you need to inspect a run, attach a collector and read the trace.
- Temporary debug logs prefixed `TEMP:` are acceptable during implementation; remove before commit.

See [`observability.md`](https://github.com/nanitics/nanitics/blob/main/docs/guides/observability.md).

## 3. Testing

- Deterministic by default. Use `MockLLMClient`, `MockEmbeddingClient`, `MockSandbox` — all shipped in the SDK and importable directly from `nanitics`.
- Test behaviour, not implementation. Assert on the agent's output and trace shape; do not assert on internal SDK call counts.
- Real-provider tests are allowed where they exercise something mocks cannot (real LLM judgment, real embedding similarity, real tool integration). Gate them with an explicit env-check skip (`pytest.mark.skipif(os.getenv("ANTHROPIC_API_KEY") is None, reason=...)`) and group them under `tests/integration/` or a named pytest mark.
- Coverage target is your call as the project owner; type-strict mypy and clean lint are non-negotiable.

See [`testing.md`](https://github.com/nanitics/nanitics/blob/main/docs/guides/testing.md).

## 4. Public API surfaces

Apps expose CLI commands, HTTP endpoints, library entry points, frontend routes. When a surface changes:

- Update the `README.md` section that documents the surface.
- Update all call sites in the same change. Within an app, breaking changes are fine — no backwards-compatibility shims.
- Apps depend on Nanitics **protocols** (`LLMClient`, `EventEmitter`, `Sandbox`, `WorkingMemory`, ...), never on internal SDK modules. This keeps you resilient to SDK refactors.

## 5. README and per-feature docs

Each meaningful feature carries:

- A `README.md` section: what it does, how to run it, the Nanitics features it exercises, known limitations.
- Docstrings on every public function, class, and module.

A code change updates at most the docstring (same file) and the `README.md` section in the same commit. Drift is a bug.

## 6. Security

- No hardcoded secrets. Use environment variables loaded from `.env` (gitignored) or a secret manager.
- Validate external input — even input from the LLM. Never `eval` LLM output. Never pass LLM output to a shell without escaping.
- Tool sandboxing: if you build a `CodeActAgent` or expose a code-execution tool, use `DockerSandbox` (or stronger). `MockSandbox` is for tests only.
- See [`security.md`](https://github.com/nanitics/nanitics/blob/main/docs/guides/security.md) for the SDK's trust-boundary model — what's trusted, what's not, and how prompt injection is handled.

## 7. Comments and naming

- Default to writing **no** comments. Identifiers should be self-explanatory.
- Only comment when the *why* is non-obvious: a hidden constraint, a subtle invariant, a workaround for a specific bug, behaviour that would surprise a reader.
- Never explain *what* the code does — well-named identifiers already do that.
- Never reference the current task, fix, or callers ("added for the X flow", "used by Y") — that belongs in commit messages and rots in the codebase.

## 8. Working-tree hygiene

- Never run state-mutating git operations (`stash`, `reset --hard`, `checkout --`, `restore`, `clean -fd`) without an explicit human instruction.
- `git status` and `git diff` are read-only and always fine.
- `git add` / `commit` are conversational; confirm before `push`.

---

## Summary Checklist

For each change, state explicitly:

- **Types and errors.** Are exceptions propagated correctly? Any new validation needed at boundaries?
- **Tracing.** What event(s) does this emit? Is the trace persisted where appropriate?
- **Testing.** What new tests cover this? Are real-provider tests gated correctly?
- **Public API.** Did any surface change? README and call sites updated?
- **README.** Updated if user-visible behaviour changed?
- **Security.** Any new input validation, sandboxing, or secret handling needed?

State "No impact" explicitly when a category does not apply — for example, a doc-only change has no Tracing impact.
