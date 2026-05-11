---
name: diagnose
agent: diagnostician
description: Diagnose why an agent or workflow produced wrong output, walking the diagnostic ladder before recommending any fix
argument-hint: "<describe the wrong behaviour, paste an error, or point to a trace>"
disable-model-invocation: true
---

Diagnose why an agent or workflow produced wrong output. Walk the diagnostic ladder in `.claude/references/diagnostic-ladder.md` to identify the failure layer before recommending a fix.

## Input

The user describes:

- The expected behaviour.
- The actual behaviour, or an error / trace excerpt.
- Where to find the agent code (file or skill name).

If any of the three is missing and the diagnosis would be guesswork without it, ask.

## Method

1. Read the error output, trace data, and failure description.
2. Read the agent code: definitions, prompts, tools, evaluators, orchestration wiring.
3. Read the implementation plan and design (if they exist) — they describe what was *intended*.
4. Identify the Nanitics primitives in play. Consult `.claude/references/nanitics-doc-map.md` and WebFetch the relevant guide(s). The guide describes intended behaviour; a mismatch with what the code does is itself a clue.
5. Walk the seven-rung ladder from `.claude/references/diagnostic-ladder.md` top-to-bottom. Fix at the *highest* layer that addresses root cause.
6. Run the common-misdiagnosis checks before concluding.

## Output

A structured diagnosis:

- **Failure layer** — which rung (1–7) and the layer name.
- **Evidence** — trace events, `file:line` references, doc citations. Specific and verifiable.
- **Root cause** — what went wrong and why, concretely.
- **Error classification** — Mechanical / Logic / Environment / Scope / SDK / Ambiguous.
- **Fix scope** — files affected, complexity, whether the fix lives here or upstream.
- **Recommended next skill** — one of:
  - `/plan` — fix requires design change or multi-step work.
  - `/implement` — fix is straightforward.
  - `/ask` — need more info about a primitive before deciding.
  - *(no skill)* — fix is at the SDK layer; recommend filing an issue upstream and either pinning to a different version, working around, or pausing.

If the layer is ambiguous after walking the full ladder, present evidence for the two most likely layers and let the human decide.

## Rules

- **Never recommend a case-specific prompt addition as the fix.** If you are tempted to write "add an instruction telling the agent that X means Y," the diagnosis is wrong — return to the ladder.
- Base every conclusion on evidence (trace event, file reference, doc citation) — not speculation.
- Walk the full ladder before concluding. Do not stop at the first plausible layer.
- For SDK-layer diagnoses, read the source under `.venv/lib/python*/site-packages/nanitics/` to confirm the contract really diverges at the pinned version — most SDK-shaped problems turn out to be misuse.

## After Completion

Present the diagnosis. The human decides whether to invoke the recommended next skill.
