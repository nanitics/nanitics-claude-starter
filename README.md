# Nanitics Claude Starter

A drop-in `CLAUDE.md` + `.claude/` overlay for building applications on the [Nanitics SDK](https://github.com/nanitics/nanitics) with Claude Code.

This starter assumes nothing about your project — it does not generate code, scaffold a `pyproject.toml`, or impose a framework. Drop these two artifacts into the root of your Python project, and Claude Code will gain a small set of skills tailored to designing, building, and debugging Nanitics-based applications.

## What you get

- **Skill-driven workflow.** Seven slash commands that take you from "is Nanitics the right tool?" to a shipped feature, one decision at a time.
- **Live docs, not snapshots.** Skills fetch the canonical Nanitics guides and examples from GitHub and `docs.nanitics.dev` at runtime. Nothing in this overlay restates SDK behaviour — stale docs are worse than no docs.
- **A diagnostic domain map for misbehaving agents.** When an agent produces wrong output, the default reflex is to add a case-specific prompt patch. That is almost always the wrong fix. The `/diagnose` skill walks a domain map of eight failure domains plus a last-resort SDK check, with a symptom-to-domain routing table for triage.
- **No prescribed stack.** FastAPI, Flask, Django, a CLI, a Lambda, a notebook — Nanitics is a pure library, and this overlay stays out of the way of your runtime choice.

## Installation

From your Python project root:

```bash
git clone https://github.com/<you>/nanitics-claude-starter .nanitics-starter
cp .nanitics-starter/CLAUDE.md ./
cp -r .nanitics-starter/.claude ./
rm -rf .nanitics-starter
```

Or copy the two artifacts manually. There is nothing else to install — the skills run inside Claude Code, which fetches the Nanitics docs over the network as it works.

You still need Nanitics itself in your project:

```bash
pip install nanitics
```

## The skills

| Skill | When to invoke |
|---|---|
| `/nanitics-fit <description>` | Before you commit to Nanitics. Describes what you want to build; the skill tells you whether Nanitics is the right tool, with reasons. |
| `/ask <question>` | Short questions about the SDK ("when should I use ReWOO vs ReAct?", "how does episodic memory work?"). Reads the canonical guides live. |
| `/design` | Walks the architecture decisions in order — agent type, tools, memory, orchestration, multi-agent, HITL, evaluation, observability — and writes a `design.md`. |
| `/plan` | Refines a `design.md` into a step-by-step implementation plan with per-step acceptance criteria. |
| `/implement` | Executes the next batch of steps from the implementation plan. |
| `/diagnose` | Diagnoses why an agent or workflow is misbehaving. Walks the diagnostic domain map before recommending any fix. |
| `/review` | Working-tree review against the coding standards before commit. |

Start with `/nanitics-fit` if you are evaluating, `/design` if you have already decided to build.

## Common flows

**Greenfield agent build:**

```
/nanitics-fit "<what I want to build>"
/design
/plan
/implement
/review
```

**Adding a feature to an existing Nanitics app:**

```
/design          # or /ask if the choice is small enough to skip the design doc
/plan
/implement
/review
```

**Agent producing wrong output:**

```
/diagnose
[follow its routing recommendation: usually /plan or /implement]
```

## Repository layout

```
CLAUDE.md                         # principles + pointers, ~6KB
.claude/
  README.md                       # skill inventory + workflows
  agents/                         # 5 specialist agents the skills fork
  skills/                         # 7 slash commands
  references/
    coding-standards.md
    diagnostic-ladder.md
    nanitics-doc-map.md           # which guide/example covers which topic
  templates/
    design.md
    implementation-plan.md
```

Nothing in `.claude/` is required reading for humans — these files are the prompts Claude Code consumes. Read `CLAUDE.md` for the human-facing principles.

## Versioning

This overlay tracks the public surface of Nanitics. If a guide URL changes or a new agent type ships, `nanitics-doc-map.md` is the single file that needs updating — everything else fetches live.

## License

Apache 2.0, matching Nanitics itself.
