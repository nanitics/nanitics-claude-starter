---
name: <feature-or-app-name>
status: planned
design: <relative-path-to-design.md, or "none — small feature">
---

<!--
Implementation plan template. Authored by the `/plan` skill from a `design.md` (or directly
when the feature is small enough to skip the design doc).

Path: `implementation-plan.md` at the repo root for a single feature, or
`temp/plans/<feature>-implementation-plan.md` when multiple plans coexist.
-->

# <Title>

## Goal

<!-- One sentence. What does "done" look like in operational terms? -->

## Context

<!-- Why this exists. Reference the design doc if one exists. Keep short — the design carries the reasoning. -->

## Nanitics surface touched

<!--
Which Nanitics primitives this plan exercises. Cite specific guide and example files
from .claude/references/nanitics-doc-map.md (raw URL form).
-->
- <feature> — guide: `<url>`, example: `<url>`

## Deliverables

<!-- Concrete artifacts this plan produces. -->
- <deliverable>

## Dependencies

<!-- What must exist before this can start. Explicit "None." where applicable. -->
<dependencies or "None.">

## Steps

<!--
Numbered steps. Each step has:
- `### Step <N> — <title>`
- Short description of the action.
- Acceptance criteria as a checklist.
- Validation timing: when do we run `just check` / `pytest` / manual verify?

Each step should be:
- Small enough to implement in one focused session (≤2 files of meaningful code, or one wiring change).
- Independently verifiable — acceptance criteria a future reader could check without running the full system.
-->

### Step 1 — <title>

<one-sentence description>

**Acceptance:**
- [ ] <criterion>
- [ ] <criterion>

**Validation:** <run `pytest tests/test_<feature>.py` | `just check` | `python -m <module>` to smoke-run>

### Step 2 — <title>

<one-sentence description>

**Acceptance:**
- [ ] <criterion>

**Validation:** <command>

## Deviations

<!--
Starts empty. If implementation reveals the plan assumed something untrue, append a dated
deviation block here rather than silently changing course.
-->

*None recorded yet.*

## Done when

<!-- The final check before declaring the plan complete. -->

- All steps' acceptance criteria green.
- `just check` (or equivalent: format + lint + typecheck + tests) passes.
- README updated where user-visible behaviour changed.
- The behaviour described in "Goal" works end-to-end.
