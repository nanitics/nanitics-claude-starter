# `.claude/` — Skill inventory

Tooling for building applications on the Nanitics SDK with Claude Code. This directory is consumed by Claude Code at runtime — nothing here needs to be run by a human.

For the project-wide principles and coding standards, see [../CLAUDE.md](../CLAUDE.md).

## Inventory at a glance

- **5 agents** under `agents/` — the specialists the skills fork.
- **7 skills** under `skills/` — the slash commands you invoke.
- **3 references** under `references/` — single-source documents the agents and skills link to.
- **2 templates** under `templates/` — blank forms the planning skills fill in.

---

## Skills

### Evaluating Nanitics

| Skill | Agent | What it does |
|---|---|---|
| `/nanitics-fit` | architect | Assesses whether Nanitics is the right tool for a described use case |
| `/ask` | researcher | Answers a focused question about the SDK by reading the canonical guides and examples |

### Designing and building

| Skill | Agent | What it does |
|---|---|---|
| `/design` | architect | Walks the architecture decision sequence and produces a `design.md` |
| `/plan` | architect | Refines a design into a step-by-step `implementation-plan.md` |
| `/implement` | coding | Executes the next batch of steps from the plan |
| `/review` | reviewer | Reviews the working-tree diff before commit |

### Debugging

| Skill | Agent | What it does |
|---|---|---|
| `/diagnose` | diagnostician | Walks the diagnostic domain map to identify why an agent or workflow produced wrong output |

---

## Agents

| Agent | Model | Classification | Owns |
|---|---|---|---|
| **architect** | opus | documentation-only | `/nanitics-fit`, `/design`, `/plan` |
| **coding** | opus | code-modifying | `/implement` |
| **reviewer** | opus | read-only | `/review` |
| **diagnostician** | opus | read-only | `/diagnose` |
| **researcher** | sonnet | read-only | `/ask` |

All agents fetch live documentation from `github.com/nanitics/nanitics` and `docs.nanitics.dev` via WebFetch. Nothing in this overlay restates SDK behaviour — stale documentation is the failure mode this project explicitly avoids.

---

## Common workflows

### Evaluating Nanitics for a new project

```
/nanitics-fit "<one-paragraph description of what you want to build>"
```

The verdict is one of *Strong fit*, *Workable fit with caveats*, or *Probably the wrong tool*. If the verdict is favourable, the recommended next step is `/design`.

### Greenfield agent build

```
/design        → design.md
/plan          → implementation-plan.md
/implement     → execute steps
/review        → pre-commit
```

### Adding a feature to an existing Nanitics-based app

```
/design       # or /ask if the choice is small
/plan         # or skip if the feature is small enough to implement directly
/implement
/review
```

### Agent producing wrong output

```
/diagnose
[follow the recommended next skill — usually /plan or /implement]
```

### Specific SDK question

```
/ask "<your question>"
```

---

## Planning hierarchy

This overlay collapses to a single design + plan flow:

- **`design.md`** — architecture decisions and why. Produced by `/design`.
- **`implementation-plan.md`** — the step-by-step. Produced by `/plan`.

For very small features the design can be skipped (state explicitly) and the plan written directly. For very large efforts (multiple sub-systems, multiple agents, multiple weeks of work) consider producing more than one design + plan pair, one per sub-system. This overlay does not impose a Program/Epic/Phase hierarchy — feel free to add your own if your team uses one.

---

## References

- `references/coding-standards.md` — types, error handling, observability, testing, security, naming.
- `references/diagnostic-ladder.md` — the diagnostic domain map for misbehaving agents (eight domains plus an SDK check, with a symptom-to-domain routing table).
- `references/nanitics-doc-map.md` — which Nanitics guide and example covers which topic, with live URLs.

## Templates

- `templates/design.md` — produced by `/design`.
- `templates/implementation-plan.md` — produced by `/plan`.

---

## Checkpoints

The skills are conversational. At each step:

- **Approve** — continue.
- **Modify** — request changes; the agent revises and re-presents.
- **Stop** — abort.

Nothing auto-chains. The human drives the sequence.
