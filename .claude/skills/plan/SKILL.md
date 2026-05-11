---
name: plan
agent: architect
description: Refine a design.md into a step-by-step implementation plan with per-step acceptance criteria
argument-hint: "<optional path to design.md; defaults to ./design.md>"
disable-model-invocation: true
---

Refine a design document into a step-by-step implementation plan that `/implement` can execute.

## Input

- If a `design.md` exists at the repo root or at the path the user provides, read it. That is the source of *what* and *why*.
- If no `design.md` exists and the user is planning a small feature, ask whether to invoke `/design` first. For genuinely small features (single agent, single tool, no architecture decisions), it is fine to skip the design and plan directly — but say so explicitly.

## Method

1. Read the design. Identify the deliverables and the Nanitics primitives in play.
2. Consult `.claude/references/nanitics-doc-map.md` and WebFetch the guides and examples for each primitive named in the design — `/implement` will use these to write idiomatic SDK code.
3. Identify the natural sequence of work:
   - Foundation first (project structure, dependency, smoke run).
   - Primitives in dependency order — e.g., tools before the agent that uses them, evaluator before the Reflexion loop that uses it, memory before the agent that reads from it.
   - Wiring last — the orchestrator / supervisor / workflow that composes the parts.
   - Tests beside each step, not at the end.
4. Decompose into steps. Each step:
   - Small enough for one focused session — typically ≤2 files of meaningful code, or one wiring change.
   - Independently verifiable — a future reader can check the acceptance criteria without running the full system.
   - Has explicit validation: which `pytest` / `just check` / smoke command to run.

## Output

An `implementation-plan.md` matching `.claude/templates/implementation-plan.md`, saved at:

- `implementation-plan.md` at the repo root, for a single-feature project.
- `temp/plans/<feature>-implementation-plan.md`, when multiple plans coexist.

Ask the user where to save before writing.

## Rules

- Each step is independently shippable. Avoid "step 3 only makes sense after step 5" sequencing.
- Acceptance criteria are concrete and verifiable. "Tests pass" is not a criterion; "`pytest tests/test_agent.py::test_greet_uses_tool` passes" is.
- Cite the Nanitics guide and example URL on the "Nanitics surface touched" section so `/implement` knows where to look without re-deriving.
- A step that says "consider X" is a research task, not an implementation step. Either turn it into a concrete action or move it to "Open questions."
- Aim for 4–10 steps. Fewer than 4: the feature is too small to need a plan — implement directly. More than 10: the feature is too large for a single plan — propose splitting.

## After Completion

Save the file. Name the path. Recommend `/implement` as the next step.
