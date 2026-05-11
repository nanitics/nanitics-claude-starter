---
name: implement
agent: coding
description: Execute the next batch of steps from an implementation-plan.md
argument-hint: "<optional: step numbers to implement, e.g. '1-3' or '4'>"
disable-model-invocation: true
---

Execute one or more steps from an `implementation-plan.md`. Report what was done, run the validation commands, and recommend the next move.

## Input

- The user may name specific step numbers (`1-3`, `4`, `next two`). Default: implement the next unchecked step.
- If no `implementation-plan.md` exists, ask whether to invoke `/plan` first. For genuinely trivial changes, it is acceptable to implement directly from the user's instruction — say so explicitly and skip the plan check.

## Method

1. Read `implementation-plan.md`. Identify which step(s) to implement and read their acceptance criteria.
2. Read the design document if one exists.
3. Read `.claude/references/coding-standards.md`. Apply every section.
4. Identify the Nanitics primitives the step touches. Consult `.claude/references/nanitics-doc-map.md` and WebFetch the closest example — it shows the idioms to match.
5. Implement the step. Match existing code style. No `print` / `logging` for app behaviour; use `EventEmitter`. Tests with `MockLLMClient` / `MockEmbeddingClient` / `MockSandbox`.
6. Run the validation command(s) named in the step.
7. Mark the step `- [x]` in the plan.
8. Repeat for additional steps in the batch.

## Output

After each batch:

- **Completed steps** — list with a one-line note each.
- **Files changed** — `file:line` references for key changes.
- **Validation** — commands run and outcomes.
- **Deviations** — anything done differently from the plan, with the reason.
- **Open questions / blockers** — anything needing a human decision before continuing.
- **Recommended next step** — usually "continue with step N" or "run `/review` before commit."

## Rules

- Don't improvise. If the plan says X but the code reveals X doesn't work, stop and report — name what the plan assumed, what the code reveals, and 2–3 alternatives with trade-offs.
- Never add case-specific instructions to an agent prompt ("when you see X, do Y"). That is the most common failure mode. If you find yourself wanting to, the fix is at a different layer — invoke `/diagnose` or escalate.
- Never mask a failure with a default value.
- Write the test alongside the code, not at the end of the batch.
- If a step's acceptance criterion is unverifiable (e.g., "looks good"), stop and ask the human to make it concrete. Vague acceptance is a planning failure, not a coding failure.

## After Completion

State which step the plan is now at. Recommend either "continue implementing" or "run `/review` before commit." Do not invoke `/review` or `/commit` yourself.
