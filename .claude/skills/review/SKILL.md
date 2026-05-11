---
name: review
agent: reviewer
description: Pre-commit review of working-tree changes against the Nanitics coding standards
argument-hint: ""
disable-model-invocation: true
---

Review the working-tree diff before commit. Output findings categorized by severity; the human decides what to act on.

## Method

1. Run `git status` and `git diff` to inspect the working-tree changes.
2. Identify which files changed and which Nanitics primitives they touch.
3. Consult `.claude/references/nanitics-doc-map.md` and WebFetch the relevant guides/examples for any non-trivial SDK usage in the diff.
4. Read `.claude/references/coding-standards.md` and walk the diff against the checklist:
   - Types and error handling — exceptions propagated, no swallowed errors, no masking defaults.
   - Tracing — emitters attached, no rogue `print` / `logging` for app behaviour, no leftover `TEMP:` logs.
   - Testing — new path covered, deterministic by default, real-provider tests gated.
   - Public API — breaking changes confined to this change, call sites updated, README aligned.
   - Security — input validated, no hardcoded secrets, code execution sandboxed.
   - Idiom alignment — protocols over concrete types, code matches the closest SDK example.
   - Documentation — docstrings, README, comments still meaningful.
   - **Capability over prescription** — no case-specific prompt instructions, no prompt creep, no specific data values baked into prompts.

## Output

A structured review:

- **Summary** — one paragraph: what this change does, what it touches, headline risk if any.
- **Findings** — grouped by severity:
  - **Blocker** — must fix before commit (swallowed exception, hardcoded secret, broken test, case-specific prompt rule, regression).
  - **Major** — should fix before commit (missing test for new path, README drift, idiom drift from the SDK example).
  - **Minor** — nice to fix (clearer name, tighter type, redundant comment).
  - **Nit** — formatting, naming preference. Only mention when relevant.
- **Recommended next step**:
  - No blockers → "ready to commit."
  - Blockers present → "fix blockers and re-run `/review`."
  - Major findings only → "commit is your call — major findings can be a follow-up if urgent."

Each finding carries `file:line`, the issue, and a concrete suggestion. If a finding requires a design change, recommend `/plan` rather than "fix here."

## Rules

- Find what matters; do not nit-pad. A review that flags whitespace and misses a swallowed exception is worse than no review.
- Read the change in context. A small diff in a critical file is high-stakes; a large diff in a self-contained module is often safer than it looks.
- Verify SDK *usage* against the relevant guide/example. Do not re-derive what the primitive does.

## After Completion

Present the review. The human decides what to act on. Do not invoke `/implement` or commit on their behalf.
