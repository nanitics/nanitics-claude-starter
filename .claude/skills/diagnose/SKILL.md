---
name: diagnose
agent: diagnostician
description: Diagnose why an agent or workflow produced wrong output, walking the diagnostic domain map before recommending any fix
argument-hint: "<describe the wrong behaviour, paste an error, or point to a trace>"
disable-model-invocation: true
---

Diagnose why an agent or workflow produced wrong output. Walk the diagnostic domain map in `.claude/references/diagnostic-ladder.md` to identify the failure domain(s) before recommending a fix.

## Input

The user describes:

- The expected behaviour.
- The actual behaviour, or an error / trace excerpt.
- Where to find the agent code (file or skill name).

If any of the three is missing and the diagnosis would be guesswork without it, ask.

## Method

1. Read the error output, trace data, and failure description.
2. **Trace backwards** to the first wrong step. The visible bad output is usually downstream of the actual failure — follow `parent_span_id` in multi-agent runs.
3. Read the agent code: definitions, prompts, tools, evaluators, orchestration wiring.
4. Read the implementation plan and design (if they exist) — they describe what was *intended*.
5. Identify the Nanitics primitives in play. Consult `.claude/references/nanitics-doc-map.md` and WebFetch the relevant guide(s). The guide describes intended behaviour; a mismatch with what the code does is itself a clue.
6. Classify the symptom against the symptom-to-domain routing table in `.claude/references/diagnostic-ladder.md`.
7. Walk the one or two candidate domains the table named. Most failures live in one or two — do not walk all nine if the symptom routes cleanly.
8. Run the common-misdiagnosis checks before concluding.

## Output

A structured diagnosis:

- **Failure domain(s)** — one or more domains (1–9) with the domain name. Most diagnoses cite one or two.
- **First wrong step** — where the trace shows the cause, not just where the symptom appeared.
- **Evidence** — trace events, `file:line` references, doc citations. Specific and verifiable.
- **Root cause** — what went wrong and why, concretely.
- **Error classification** — Mechanical / Logic / Environment / Scope / SDK / Ambiguous.
- **Fix scope** — files affected, complexity, whether the fix lives here or upstream.
- **Recommended next skill** — one of:
  - `/plan` — fix requires design change or multi-step work.
  - `/implement` — fix is straightforward.
  - `/ask` — need more info about a primitive before deciding.
  - *(no skill)* — fix is at the SDK domain (9); recommend filing an issue upstream and either pinning to a different version, working around, or pausing.

If the domain is ambiguous after walking the candidates, present evidence for the two most likely domains and let the human decide.

## Rules

- **Never recommend a case-specific prompt addition as the fix.** If you are tempted to write "add an instruction telling the agent that X means Y," the diagnosis is wrong — return to the domain map.
- Base every conclusion on evidence (trace event, file reference, doc citation) — not speculation.
- Always trace backwards to the first wrong step before naming a domain. The agent that produced the visible bad output is often not the agent that failed.
- For SDK-domain diagnoses (domain 9), read the source under `.venv/lib/python*/site-packages/nanitics/` to confirm the contract really diverges at the pinned version — most SDK-shaped problems turn out to be misuse.

## After Completion

Present the diagnosis. The human decides whether to invoke the recommended next skill.
