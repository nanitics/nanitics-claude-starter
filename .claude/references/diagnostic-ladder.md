---
name: diagnostic-ladder
description: Domain map and diagnostic process for misbehaving agents and workflows
type: reference
---

# Diagnostic Domain Map

When an agent produces wrong output, the question is not "what instruction would fix this output?" but "where is the failure rooted?" Adding a case-specific instruction ("when you see X, do Y") is the agent equivalent of patching bugs with special-case `if` statements — it works once, then compounds into prompt bloat, brittleness, and degraded performance on the cases the patch didn't anticipate.

Most agent failures are not model failures. They are context, tool, harness, or coordination failures. The model is usually the last thing to blame.

The `/diagnose` skill uses this reference. Use it directly when investigating an issue without a full skill invocation.

The full canonical version of this material lives in the SDK guide at [`docs/guides/diagnosing-agent-issues.md`](https://github.com/nanitics/nanitics/blob/main/docs/guides/diagnosing-agent-issues.md). This file is the operational reference for the starter's skills.

---

## Diagnostic process

1. **Read the trace first.** Follow `error.retry`, `error.correction`, `evaluation.result`, `context.truncation` events. In multi-agent runs, follow `parent_span_id` to find which sub-agent or step first produced wrong output. The visible bad output is often downstream of the actual failure.
2. **Classify the symptom.** What shape does the failure take? See the symptom-to-domain table below.
3. **Route to one or more domains.** Most failures live in one or two.
4. **Fix at the root, not the symptom.** Surface patches fail on the next input class.

## Cross-cutting: error propagation

Failures cascade. The early step that emits wrong output poisons every subsequent step that depends on it.

- **Always trace backwards from the visible bad output to the first wrong step.** That first wrong step is where the cause lives.
- **The agent that produced the final bad output is often not the agent that failed.** Follow span causality through `parent_span_id` before assigning blame.

Not a separate domain — a property of how every failure looks from the outside.

---

## The eight domains (plus one)

### Group I: within-agent failures

#### 1. Prompt clarity

**Symptom:** Agent misunderstands what to do, applies wrong criteria, or makes inconsistent judgments across similar inputs.

**Fix:** Improve *general* guidance — clarify definitions, sharpen criteria, add decision frameworks. The change must help with a *class* of inputs, not one specific case.

**Anti-pattern:** "When you see X, do Y." Never write case-specific patches.

**Verify first:** Did the agent actually have the information it needed? If not, the cause is in Domain 2 or 3.

#### 2. Tools

**Symptom:** Agent reasons correctly but cannot act — missing data, wrong data, insufficient search results. Or: agent picks the wrong tool.

**Fix:** Two distinct shapes.
- **Tool design.** One tool, one action. Descriptive names. Useful errors. Bounded output.
- **Tool selection.** Better descriptions so the agent picks the right tool. Reduce tool surface where possible.

See [`tools.md`](https://github.com/nanitics/nanitics/blob/main/docs/guides/tools.md).

#### 3. Context / information

**Symptom:** Agent lacks domain knowledge or system context. Reasoning correctly with the wrong facts, or not enough facts. Long-running agents may exhibit goal drift as context truncation drops earlier state.

**Fix:** Provide facts as reference material:
- `SystemPromptContributor` for static reference material.
- `WorkingMemoryProvider` for per-run state.
- `SemanticMemoryProvider` for retrieval-augmented context.
- `EpisodicMemoryStore` for memory of past similar runs.

Context engineering — what enters the window, in what order, with what compression — is its own discipline.

See [`memory.md`](https://github.com/nanitics/nanitics/blob/main/docs/guides/memory.md) and [`context-management.md`](https://github.com/nanitics/nanitics/blob/main/docs/guides/context-management.md).

#### 4. Evaluation / verification

**Symptom:** Output quality varies run to run. No automated check catches the bad runs. Or worse — output *looks* correct but isn't (silent failure).

**Fix:** Add or improve an evaluator.
- `ProgrammaticEvaluator` for deterministic checks.
- `LLMEvaluator` for judgment-based checks.
- `CompositeEvaluator` to combine.

Wire into a `ReflexionAgent` (revise-on-fail) or a `RevisionGate` (human approves the verdict).

See [`evaluation.md`](https://github.com/nanitics/nanitics/blob/main/docs/guides/evaluation.md).

### Group II: architectural failures

#### 5. Agent strategy

**Symptom:** The agent's reasoning *pattern* doesn't match the problem shape. Agent loops, backtracks unnecessarily, can't recover from failed steps.

**Fix:** Change the agent type. Common mismatches:
- ReAct for problems needing upfront planning → switch to ReWOO.
- ReAct for problems needing revise-on-fail → switch to `ReflexionAgent`.
- ReAct for problems where code is the natural expression → switch to `CodeActAgent`.
- Tree-of-Thought / LATS for problems without real benefit from exploration → simplify.

See [`agent-types.md`](https://github.com/nanitics/nanitics/blob/main/docs/guides/agent-types.md).

#### 6. Multi-agent coordination

**Symptom:** Multiple agents are in play. Information lost between them. Orchestrator routes badly. Handoffs lose context. The bad output traces back to a coordination point, not a single agent.

Distinct from agent strategy. A correctly-strategized agent can still fail because the *coordination* is wrong.

**Fix:** Restructure coordination, not the individual agents.
- Change orchestration topology (handoff / supervisor / blackboard / message bus / peer network).
- Improve handoff payloads.
- Split a failing single-agent task into specialists with explicit handoffs.
- Merge multi-agent overhead causing information loss into a single agent.

See [`multi-agent-foundations.md`](https://github.com/nanitics/nanitics/blob/main/docs/guides/multi-agent-foundations.md), [`multi-agent-coordination.md`](https://github.com/nanitics/nanitics/blob/main/docs/guides/multi-agent-coordination.md).

#### 7. Model capability — last resort

**Symptom:** Architecture, context, tools, evaluator all clean, agent still fails on reasoning depth, multi-step inference, or structured-output reliability.

**Fix:** Try a more capable model for this specific agent or step. Use `RoutingLLMClient` to upgrade selectively.

**Verify all other domains first.** Model upgrades hide architectural problems; the same problem returns at scale.

### Group III: system-level failures

#### 8. Harness and deterministic plumbing

**Symptom:** Agent's output looks wrong, but tracing backwards shows the agent did its job correctly. Bug lives in the code BEFORE, AFTER, or AROUND the agent.

Two sub-shapes:
- **Buggy plumbing.** Pre-processing that mis-shapes input. Post-processing that drops, alters, or silently defaults output. Orchestration logic that routes wrong. The pipeline calling the agent is buggy; the agent is innocent.
- **Wrong layer of decision-making.** Decision is rule-based with no genuine ambiguity. An `if` statement would do the job 100% of the time. Move the decision out of the agent into code.

**Fix:**
- For buggy plumbing: fix the plumbing.
- For mis-placed decisions: lookup table, conditional, or pre/post-processing around the agent.

### 9. SDK behaviour (last-resort check)

**Symptom:** The Nanitics primitive itself doesn't behave as documented at the version you pinned.

**Verify** by reading the source on disk (`.venv/lib/python*/site-packages/nanitics/`) and the relevant guide. Most "looks like an SDK bug" reports are misuse.

**Fix:**
- If genuinely an SDK bug: report on the Nanitics GitHub repo. Pin to a different version, work around locally, or pause the affected work.
- If a missing feature: same — file an issue or Discussion, work around or pause.

---

## Symptom → domain routing

The front door for triage. Pick the row that matches what you're seeing.

| Symptom | First check | Second check |
|---|---|---|
| Wrong output on novel inputs | Domain 3 (context) | Domain 5 (strategy) |
| Inconsistent output across similar inputs | Domain 1 (prompt) | Domain 4 (evaluation) |
| Output looks right but is wrong (silent failure) | Domain 4 (evaluation) | Domain 8 (plumbing) |
| Agent loops or doesn't terminate | Domain 5 (strategy) | Domain 2 (tools) |
| Cascading errors through a pipeline | Domain 6 (coordination) | Domain 8 (plumbing) |
| Tool keeps failing | Domain 2 (tool design) | Domain 7 (model) |
| Goal drift over long runs | Domain 3 (context) | Domain 5 (strategy) |
| "It used to work" | Regression: SDK pin, plumbing, or prompt | Trace before/after |

Most failures resolve in the first column.

## Common Misdiagnosis Checks

Before concluding, verify against these mistakes:

| You're tempted to say… | Check first… |
|---|---|
| "Agent keeps getting it wrong" | Did it have the information? Domain 2 or 3 before Domain 1. |
| "Output is inconsistent" | Does the agent type match the problem? Domain 5 before Domain 4. |
| "Tool keeps failing" | Is the error RETRYABLE / CORRECTABLE / FATAL? Different fixes. |
| "Deterministic code gave wrong output" | Domain 8 — silent default substitution? |
| "Agent lost track" | Context truncated? Wrong agent type for the task length? |
| "Model isn't smart enough" | Verify Domains 1–6 before Domain 7. |
| "Looks like an SDK bug" | Read the guide and example. Most SDK-shaped problems are misuse. |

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

- **Failure domain(s)** — one or more domains (1–9) with the domain name. Most diagnoses cite one or two.
- **First wrong step** — where the trace shows the cause, not just where the symptom appeared.
- **Evidence** — trace events, file:line references, error output, doc citations.
- **Root cause** — what went wrong and why, concretely.
- **Error classification** — Mechanical / Logic / Environment / Scope / SDK / Ambiguous.
- **Fix scope** — files affected, complexity, whether the fix lives in this codebase or routes upstream.
- **Recommended next step** — usually `/plan` (design change), `/implement` (small fix), or `/ask` (need more info).

If after walking the candidate domains the cause is still ambiguous, present evidence for the two most likely domains and let the human decide. **Never** recommend a case-specific prompt addition.
