---
name: <feature-or-app-name>
status: draft
---

<!--
Design template. Authored by the `/design` skill.

Path:
- For a project-level architecture document: `design.md` at the repo root.
- For a per-feature design within a larger app: `temp/design-<feature>.md` or `docs/design/<feature>.md`.

The design walks the architecture decision sequence in
https://github.com/nanitics/nanitics/blob/main/docs/guides/architecture-guide.md
and records the choice plus the rationale for each layer.
-->

# <Title>

## What we are building

<!-- One paragraph. What does the user / caller see? What problem does this solve? -->

## Requirements

<!--
Answer the architecture-guide.md requirements questions. Be honest about which are
unknown — those become open questions, not assumptions.
-->

- Single action or multi-step process?
- One domain or multiple specialized domains?
- Does the agent need external actions (tools, APIs)?
- Output quality bar — accept first pass, or gate with an evaluator?
- Learn from past runs?
- Persistent state across runs?
- Code generation or execution?
- Human approval at decision points?
- Run duration / context-management implications?

## Decisions

### 1. Agent type

**Choice:** <ReActAgent | ReasoningAgent | ReWOOAgent | CodeActAgent | ReflexionAgent | TreeOfThoughtAgent | LATSAgent | multi-agent composition>

**Why:** <one paragraph; cite the criterion from architecture-guide.md that drove the choice>

**Default to verify against:** ReActAgent. If you chose something else, name what it does that ReActAgent cannot.

### 2. Tools

**Tools the agent needs:**
- `<name>` — `<one-sentence description>`. <function tool | conditional tool | MCP-backed | built-in (web_search, http, file_read, code_execution)>

**Tool boundaries:** <one paragraph on what the tools share, where state lives (ToolContext.state vs working memory vs none), and how errors are surfaced>

### 3. Memory

**Choice:**
- Working memory: <yes/no, and why>
- Episodic memory: <yes/no — repeated similar tasks?>
- Long-term memory: <yes/no — facts that persist across users/runs?>
- Semantic memory: <yes/no — retrieval-augmented context?>
- Shared memory: <yes/no — multi-agent coordination?>

### 4. Orchestration

**Choice:** <single agent | Sequential | Parallel | DAG | Loop | MapReduce | Conditional | plan_to_workflow>

**Why:** <one paragraph on the shape of the work>

### 5. Multi-agent — if applicable

**Coordination pattern:** <none | agent-as-tool | handoff | broadcast | message-bus | peer-network | supervisor | orchestrator | bidding | judge-router | blackboard | debate | consensus>

**Specialists:** <list each agent and its single responsibility>

**Context transfer between agents:** <RawOutputTransfer | TrajectoryTransfer | SummaryTransfer | CustomTransfer>

If single-agent, write "Single-agent — not applicable" and skip.

### 6. Human-in-the-loop

**Choice:**
- Approval gates: <where, on what — none if not applicable>
- Revision gates: <where, on what>
- Approval-wrapped tools: <which tools>
- Agent-initiated HITL: <none | `request_approval` | `ask_human`>
- Durable resume: <required if HITL spans process boundaries; otherwise no>

### 7. Evaluation

**Choice:** <none | ProgrammaticEvaluator | LLMEvaluator | CompositeEvaluator>

**Criteria:** <what does "correct enough" mean for this agent's output?>

**Loop:** <ReflexionAgent (revise on fail) | RevisionGate (human approves verdict) | one-shot (no loop)>

### 8. Observability

**Emitter:** <InMemoryEmitter (tests) | TraceCollector + InMemoryPersistentTraceStore | TraceCollector + PostgresTraceStore>

**Observatory:** <mounted in app | not mounted — only used at dev time>

**Custom event types:** <none | list>

### 9. Safety

**Iteration limit:** <number, with rationale>

**Cancellation:** <required where? — long-running runs, user-facing cancel button, tool-triggered cancel>

**Sandbox (if code execution involved):** <MockSandbox (tests only) | DockerSandbox | other>

## Open questions

<!-- Things that aren't decided yet, with what would need to be true to decide. -->

- <question> — <what's blocking the decision>

## Out of scope

<!-- Explicit list of things we are NOT doing in this design. -->

- <thing>

## What `/plan` should produce

A step-by-step implementation plan covering:

1. <high-level deliverable>
2. <high-level deliverable>
3. <high-level deliverable>

Each step in the plan should have acceptance criteria that prove the decision above is honoured (e.g., "Step N — wire the ReflexionAgent's evaluator; acceptance: revision triggers on failing programmatic check").
