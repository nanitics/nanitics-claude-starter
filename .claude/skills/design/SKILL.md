---
name: design
agent: architect
description: Walk the architecture decisions for a Nanitics-based feature and produce a design.md
argument-hint: "<one-sentence description of what you want to design — optional if you'll specify in the conversation>"
disable-model-invocation: true
---

Walk the architecture decision sequence in the Nanitics [`architecture-guide.md`](https://github.com/nanitics/nanitics/blob/main/docs/guides/architecture-guide.md) and produce a `design.md` from `.claude/templates/design.md`.

## Input

The user provides a description of what they want to build. If a `design.md` already exists, ask whether this invocation is updating the existing design or producing a new one.

## Method

WebFetch [`architecture-guide.md`](https://raw.githubusercontent.com/nanitics/nanitics/main/docs/guides/architecture-guide.md) first — it is the spine of this skill.

Walk the decisions in this order. Before each, WebFetch the relevant guide from `.claude/references/nanitics-doc-map.md`. After each, summarise the choice and the reason; ask the user to confirm before moving to the next.

1. **Requirements** — answer the 9 architecture-guide.md questions. Where the user doesn't know, mark the answer as an open question rather than guessing.
2. **Agent type** — fetch `agent-types.md`. Default to `ReActAgent` and explain when a specialised type beats it.
3. **Tools** — fetch `tools.md` and `built-in-tools.md`. List each tool, its purpose, and its kind (function / conditional / MCP / built-in).
4. **Memory** — fetch `memory.md`. For each memory type, state yes/no with a one-line reason. Most agents need *no* persistent memory at first; resist over-adding.
5. **Orchestration** — fetch `orchestration.md` if multi-step. Otherwise mark as "single agent — not applicable."
6. **Multi-agent** — fetch `multi-agent-foundations.md` and `multi-agent-coordination.md` *only* if multi-agent is warranted. Default is single-agent. Multi-agent is justified when domains are fundamentally different.
7. **HITL** — fetch `human-in-the-loop.md` if humans approve or review.
8. **Evaluation** — fetch `evaluation.md` if output quality must be gated.
9. **Observability** — fetch `observability.md`. Choose emitter + trace store.
10. **Safety** — fetch `safety.md`. Set iteration limit, cancellation, sandbox.

## Output

A `design.md` matching `.claude/templates/design.md`, saved at:

- `design.md` at the repo root, if this is the project's overall design.
- `temp/design-<feature>.md` or `docs/design/<feature>.md`, for a per-feature design within a larger app.

Ask the user where to save before writing.

## Rules

- Walk decisions **one at a time**. Do not batch the entire design into a single output. The point is to let the human disagree at each step.
- Always recommend a default and explain when to depart from it. "Use ReActAgent" beats "you could use any of these seven agent types."
- Record the *reason* for each choice in the design. Past-you's reasoning answers future-you's questions.
- When the user picks a non-default option, accept it and record the reason verbatim. Don't argue back unless the choice is clearly wrong; if it is, name the risk concretely.
- If a decision genuinely doesn't apply, write "Not applicable — <reason>" rather than omitting the section.
- Never invent Nanitics behaviour. Every claim about a primitive must trace to a fetched guide or example.

## After Completion

Save the file. Name the path. Recommend `/plan` as the next step. Do not run `/plan` yourself.
