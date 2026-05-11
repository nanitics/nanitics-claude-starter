---
name: nanitics-fit
agent: architect
description: Assess whether Nanitics is the right tool for a described use case
argument-hint: "<one-paragraph description of what you want to build>"
disable-model-invocation: true
---

Assess whether Nanitics is a good fit for the described use case. Produce a verdict with reasons.

## Input

The user provides a description of what they want to build. If the description is too vague to assess (e.g., "I want to build an AI thing"), ask one clarifying question before producing the verdict.

## Method

1. WebFetch the canonical sources that define what Nanitics is for:
   - `https://raw.githubusercontent.com/nanitics/nanitics/main/docs/vision.md`
   - `https://raw.githubusercontent.com/nanitics/nanitics/main/docs/guides/architecture-guide.md` (the requirements section)
   - `https://raw.githubusercontent.com/nanitics/nanitics/main/README.md` (the "Why Nanitics" + "Features" sections)
2. Match the user's described use case against the requirements section of `architecture-guide.md`. Identify which Nanitics primitives plausibly apply.
3. Identify exclusions: things Nanitics is **not**:
   - Not a no-code platform.
   - Not a runtime, server, or hosting product (it's a library).
   - Not a RAG framework out of the box.
   - Not a workflow engine for non-LLM work.
   - Not a managed agent service.
4. Match the user's case against the exclusions. If any exclusion is load-bearing for what they want, that pushes toward "Workable fit with caveats" or "Probably the wrong tool."

## Output

A verdict in one of three categories, with reasons:

**Strong fit** — Nanitics's primitives directly match the shape of the work. Cite the primitives. Recommend `/design` as the next step.

**Workable fit with caveats** — Nanitics covers most of the work. State explicitly:
- What Nanitics gives you.
- What you will have to build yourself (storage, server, UI, domain-specific tooling, ...).
- Whether the caveats are deal-breakers or just things to plan for.
- Recommended next step: usually `/design`, with an open question about the things to build.

**Probably the wrong tool** — Name what *would* be a better fit and explain the mismatch concretely. Examples:
- Want a workflow engine for non-LLM work → Airflow / Temporal / Prefect.
- Want a no-code agent builder → Voiceflow / Botpress / Flowise.
- Want a managed agent runtime → Bedrock Agents / OpenAI Assistants / Vertex AI Agents.
- Want a hosted RAG product → LlamaIndex Cloud / Pinecone Assistant.

Do not recommend a next skill in this case — the human decides.

## Rules

- Do not soften the verdict to be polite. "Probably the wrong tool" is a useful answer; "you could probably make it work" is not.
- Cite specific Nanitics primitives by name (`ReActAgent`, `Supervisor`, `PostgresSemanticStore`, `DurableRun`, ...) when explaining fit.
- Cite specific gaps by name when explaining mismatch. "Nanitics has no built-in scheduler" beats "Nanitics doesn't support that."
- Never assume the user has read any Nanitics docs. The verdict should make sense to a developer evaluating for the first time.
