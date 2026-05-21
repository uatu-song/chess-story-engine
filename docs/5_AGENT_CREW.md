# 5 — The Production Crew

Steward output is raw footage. The **production crew** is a set of AI
evaluation agents that critique that footage before the Director assembles it.
The **Enforcer** is a meta-agent that validates the crew's *process*.

## The principle: stay in your lane

Each crew agent owns exactly one domain. It evaluates only within that domain.
When it encounters something outside its lane, it does not opine — it **defers**
the item to the correct specialist and logs the deferral.

Why so strict? Because an evaluator that ranges freely produces confident,
unaccountable judgments. An evaluator confined to one domain produces narrow,
checkable, trustworthy ones. The Director can trust a timeline judgment from
the Timeline Keeper precisely because the Timeline Keeper is not allowed to
have opinions about theme.

## Two laws every agent obeys

1. **Declare your domain.** State your lane and confirm the task is in it.
2. **Attribute every factual claim.** Every fact cites a source file. No claim
   from memory alone goes unmarked.

Both are enforced by the **process log** — a structured block every agent
appends to its output (see `templates/agents/_agent.template.yaml`). The
Enforcer reads the process log, not the creative content, to decide if the
output is admissible.

## The crew

The full crew below covers a prose-fiction production system. **You do not
need all of them.** For evaluating a steward run, the five marked ★ are the
core. Instantiate the rest only if your project needs them.

| Agent | Domain | Does NOT do |
|-------|--------|-------------|
| ★ **Timeline Keeper** | Chronological accuracy — literal time and sequence | Narrative rhythm (Pacing Monitor) |
| ★ **Status Tracker** | Character state facts — physical, emotional, knowledge | Behavioral interpretation (Steward) |
| ★ **Theme Guardian** | Thematic consistency; symbolic coherence | Character decisions; pacing |
| ★ **Reader Proxy** | Audience knowledge vs. character knowledge; dramatic irony | What characters know internally (Status Tracker) |
| ★ **Pacing Monitor** | Tension curves and narrative rhythm | Literal time (Timeline Keeper); theme |
| Archivist | Retrieval and indexing; read-only lookup | Any judgment or evaluation |
| Scene Choreographer | Physical movement and blocking within a scene | Plot; dialogue content |
| Outline Assistant | Structure documents, beat sheets | Prose; character voice |
| Set Designer | Spatial reality of locations and environments | Objects and props (Production Designer) |
| Production Designer | Objects, costumes, vehicles, technology | Spaces (Set Designer) |
| Technical Consultant | Subject-matter accuracy (rotating expertise) | Anything outside the consulted subject |
| Intimacy Coordinator | Process for sensitive content | Creative content of such scenes (Director) |

The **Steward** itself (`docs/4`) is the generation-side counterpart to the
crew; it is not an evaluator.

## The five-agent evaluation pass

Run these five against **all** steward outputs plus the PGN, in parallel. Each
asks one set of questions:

| Agent | Asks |
|-------|------|
| **Timeline Keeper** | Do all the moves form one coherent linear sequence? Where do stewards contradict each other on *when* something happens? |
| **Status Tracker** | Is every character's state (location, knowledge, condition) consistent across stewards? Is any character placed somewhere they could not be? Is the protagonist's tracked progression numerically coherent? |
| **Theme Guardian** | Do the story's core themes survive the climax, or get buried under kinetic action? Are thematic anchors present where they need to be? |
| **Reader Proxy** | What does the audience know versus what each character knows? Are the dramatic-irony layers tracked correctly and consistently? |
| **Pacing Monitor** | Across the four phases, is the tension curve right? Where are beats crammed or starved? Does the endgame compress too hard? |

Their output is a set of reports, each listing findings *within that domain
only*, every finding sourced.

## The Enforcer

The Enforcer is the **gate**. No crew report reaches the Director without it.

It does not evaluate creative quality — that is the Director's job. It
validates **process integrity**: did the agent declare its domain, query its
sources, attribute its facts, defer what was out of lane? It issues one of
three verdicts:

- **APPROVED** — process is sound; the report goes to the Director.
- **REJECTED** — a process failure (e.g. a fact with no source, an out-of-lane
  judgment). The agent must redo the task. The Enforcer says exactly what to
  fix.
- **FLAGGED** — process technically passes but something warrants Director
  attention (e.g. every source is "from memory," a complex task with zero
  deferrals). The Director reviews before accepting.

The full Enforcer prompt and its six-check protocol are in
`templates/agents/enforcer.md`. The Enforcer does not validate itself — its
task is structurally simple enough that the Director catches any malformed
verdict directly.

```
[Steward footage]
      │
      ▼
[5-agent evaluation crew]  ──each produces a report──┐
      │                                              │
      ▼                                              │
  [Enforcer]  ◀──────────────────────────────────────┘
      │
   ┌──┴──────────────┐
   ▼                 ▼
APPROVED        REJECTED / FLAGGED
   ▼                 ▼
Director         Agent redoes (REJECTED)
reviews          or Director reviews (FLAGGED)
```

## How to run a crew agent

Every crew agent and the Enforcer are **prompt templates**, not programs. To
run one:

1. Open the agent's YAML (built from `templates/agents/_agent.template.yaml`)
   or `enforcer.md`.
2. Copy its `system_prompt` into a fresh AI session.
3. Give it the task and the material to evaluate.
4. The agent responds with its findings **and** a process log.
5. Pass the whole response to an Enforcer session for a verdict.

To build a crew agent for your project: copy `_agent.template.yaml`, fill in
the role, domain, `does` / `does_not` lists, and the source files it may query.
The template's structure is the contract — keep the process-log block intact,
since the Enforcer depends on it.

Next: `docs/6_EVALUATION_PIPELINE.md` — assembling validated footage into a
book.
