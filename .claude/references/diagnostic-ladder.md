---
name: diagnostic-ladder
description: Seven-rung diagnostic ladder for misbehaving agents and workflows
type: reference
---

# Diagnostic Ladder

When an agent or workflow produces wrong output, the path of least resistance is "tweak the prompt." This is almost always the wrong layer. Walk this ladder top-to-bottom and fix at the *highest* layer that addresses root cause.

The `/diagnose` skill uses this ladder. Use it directly when investigating an issue without a full diagnostic skill invocation.

---

## The Seven Layers

### 1. Prompt Clarity

**Symptom:** Agent misunderstands what to do, or applies the wrong criteria.

**Fix:** Improve *general guidance* that helps a class of inputs, not a case-specific instruction. If you find yourself writing "when you see X, do Y", stop — you are at the wrong layer.

**Verify before fixing here:** Did the agent actually have the information it needed? If not, the failure is at layer 2 or 3, not here.

### 2. Tools

**Symptom:** Agent reasons correctly but cannot act. Missing data, wrong data, insufficient search results.

**Fix:** Improve existing tools or add missing ones. Common improvements:

- One tool, one action. `search_documents` and `update_document` are better than `manage_documents`.
- Descriptive names and descriptions — the LLM reads them to decide when to call.
- Return useful errors. `"Document not found: xyz"` beats `"Error"`.
- Limit output size. Paginate or summarize tools that return thousands of lines.

See [`tools.md`](https://github.com/nanitics/nanitics/blob/main/docs/guides/tools.md).

### 3. Context / Information

**Symptom:** Agent lacks domain knowledge or system context. It is reasoning correctly with the wrong facts.

**Fix:** Provide facts as reference material:

- `SystemPromptContributor` for static reference material that should always be visible.
- `WorkingMemoryProvider` for per-run state.
- `SemanticMemoryProvider` for retrieval-augmented context.
- `EpisodicMemoryStore` for memory of past similar runs.

See [`memory.md`](https://github.com/nanitics/nanitics/blob/main/docs/guides/memory.md) and [`context-management.md`](https://github.com/nanitics/nanitics/blob/main/docs/guides/context-management.md).

### 4. Evaluation

**Symptom:** Output quality varies run to run. Sometimes correct, sometimes not. No automated quality check catches the bad runs.

**Fix:** Add or improve an evaluator. Nanitics offers:

- `ProgrammaticEvaluator` for deterministic checks.
- `LLMEvaluator` for judgment-based checks.
- `CompositeEvaluator` to combine the two.

Wire the evaluator into a `ReflexionAgent` (revise-on-fail) or a `RevisionGate` (human approves the evaluator's verdict).

See [`evaluation.md`](https://github.com/nanitics/nanitics/blob/main/docs/guides/evaluation.md).

### 5. Agent Type / Architecture / Model

**Symptom:** The agent's reasoning *pattern* doesn't match the problem shape.

**Fixes, in order of impact:**

- **Change agent type.** ReAct → ReWOO when you want plan-first execution with parallel steps. ReasoningAgent → ReflexionAgent when you need revise-on-fail. ReActAgent → CodeActAgent when code is the natural expression.
- **Split into specialists.** One agent doing research-and-writing-and-review badly becomes three agents each doing one thing well, coordinated via orchestrator or supervisor.
- **Try a more capable model.** This is a *last* resort, not a first — model upgrades hide architectural problems instead of solving them, and the problem returns when you scale up the workload.

See [`agent-types.md`](https://github.com/nanitics/nanitics/blob/main/docs/guides/agent-types.md), [`multi-agent-foundations.md`](https://github.com/nanitics/nanitics/blob/main/docs/guides/multi-agent-foundations.md), [`multi-agent-coordination.md`](https://github.com/nanitics/nanitics/blob/main/docs/guides/multi-agent-coordination.md).

### 6. Deterministic Code

**Symptom:** The decision is rule-based with no genuine ambiguity. You are paying an LLM to do something an `if` statement would do correctly every time.

**Fix:** Move the decision into code. Lookup table, conditional, pre/post processing around the agent. An agent that asks the LLM "is this email a support ticket or a sales lead?" when a regex would suffice is wasting tokens and adding non-determinism.

### 7. SDK

**Symptom:** The Nanitics primitive itself doesn't behave as documented at the version you pinned.

**Verify** by reading the source on disk (`.venv/lib/python*/site-packages/nanitics/`) and the relevant guide. Most "looks like an SDK bug" reports are misuse.

**Fix:**

- If genuinely an SDK bug: report it on the Nanitics GitHub repo and either pin to a different version, work around it locally, or pause the affected work.
- If a missing feature: same — file an issue/discussion, work around it or pause.

---

## Common Misdiagnosis Checks

Before concluding, verify against these mistakes:

| You're tempted to say… | Check first… |
|---|---|
| "Agent keeps getting it wrong" | Did it have the information it needed? Layer 2 or 3 before layer 1. |
| "Output is inconsistent" | Does the agent type match the problem? Layer 5 before layer 4. |
| "Tool keeps failing" | Is the error RETRYABLE / CORRECTABLE / FATAL? Different fixes per category. |
| "Deterministic code gave wrong output" | Did post-agent code silently alter the agent's output? Layer 6, but inverted. |
| "Agent lost track" | Context truncated? Memory missing? Wrong agent type for the task length? |
| "Looks like an SDK bug" | Read the guide and example for the primitive in question. Most SDK-shaped problems are misuse. |

---

## Error Classification

When diagnosing within a workflow, classify the error:

| Category | Indicators |
|---|---|
| **Mechanical** | Formatting, import ordering, auto-fixable lint. Structure wrong, logic fine. |
| **Logic** | Test assertion failures, type errors. Code doesn't do what was intended. |
| **Environment** | Command not found, service unavailable, missing dependency. |
| **Scope** | Plan assumption wrong, new requirement surfaces. The problem is larger than the plan assumes. |
| **SDK** | Behaviour diverges from the SDK's documented contract at the pinned version. |
| **Ambiguous** | Doesn't clearly fit a category. Present evidence and let the human decide. |

Scope-category errors are the most important to catch — they indicate the plan itself may need to change, not just the code.

---

## Output Format

When you produce a diagnosis (manually or via `/diagnose`), include:

- **Failure layer** — which rung (1–7) with the layer name.
- **Evidence** — trace events, file:line references, error output, doc citations.
- **Root cause** — what went wrong and why, concretely.
- **Error classification** — Mechanical / Logic / Environment / Scope / SDK / Ambiguous.
- **Fix scope** — files affected, complexity, whether the fix lives in this codebase or routes upstream.
- **Recommended next step** — usually `/plan` (design change), `/implement` (small fix), or `/ask` (need more info).

If after walking the full ladder the layer is still ambiguous, present evidence for the two most likely layers and let the human decide. **Never** recommend a case-specific prompt addition.
