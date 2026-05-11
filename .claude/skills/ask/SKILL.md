---
name: ask
agent: researcher
description: Quick Q&A over the Nanitics docs and examples
argument-hint: "<your question about Nanitics>"
disable-model-invocation: true
---

Answer a focused question about the Nanitics SDK by reading the canonical guides, examples, and source docstrings.

## Input

A question. Examples:

- "When should I use ReWOO instead of ReAct?"
- "How does episodic memory differ from long-term memory?"
- "What's the recommended way to stream events to a frontend?"
- "Can I run an agent against Ollama?"

If the question is genuinely ambiguous (multiple non-overlapping interpretations), ask one clarifying question first.

## Method

1. Identify the topic(s) from the question. Map to one or more entries in `.claude/references/nanitics-doc-map.md`.
2. WebFetch the minimum set of guides and examples that cover the question — usually one guide and one example.
3. Read the fetched material end-to-end.
4. If the question concerns behaviour at a specific Nanitics version pinned in the project, also read the source under `.venv/lib/python*/site-packages/nanitics/`.

## Output

- **Answer** — direct, with inline citations (`(see [agent-types.md](url), section "ReWOO vs ReAct")`).
- **Relevant example** — when a runnable example demonstrates the pattern, link it.
- **Caveats** — version-dependent behaviour, common pitfalls.
- **Next step** — only when the answer implies one (`/design`, `/implement`, `/diagnose`). Otherwise omit.

## Rules

- Cite, do not invent. Every claim ties to a fetched source.
- Answer the question asked. Do not give a tour of the documentation.
- When the user's question hides a wrong assumption (e.g., "should I use long-term memory for chat history?"), name the assumption and correct it before answering literally.
- If the docs and a real example disagree, name the disagreement.
- Keep the answer proportional to the question.
