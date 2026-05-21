# Chess Story Engine

A reusable toolkit for structuring fiction with a chess game as scaffold.

It packages a methodology proven on a multi-book novel series: take a real
chess game, map its moves onto narrative beats, assign each character a
**triplet** of chess pieces as a cognitive lens, then run **steward** agents
that independently outline the story from each character's perspective. A
**production crew** of evaluation agents validates the result before a human
assembles it into a book.

This repo is **methodology + templates + manuals**. You bring the characters
and the story — the only content here is one anonymized example dataset
(`examples/dnd-narrative/`) showing the kind of raw material a project
produces. It also bundles one optional browser tool
(`tools/chess_narrative_engine.html`) for PGN-to-beat mapping.

---

## The idea in one paragraph

A chess game is a neutral external structure. It does not care about your
characters, so it cannot flatter your plot. Its natural shape — opening,
middlegame, crisis, endgame — maps onto story structure, and its evaluation
swings map onto tension. By forcing each character to read the *same* game
through a *different* set of three pieces, you generate genuine divergent
perspectives on every beat. The contradictions between those perspectives are
the creative material.

---

## What's in here

| Path | What it is |
|------|------------|
| `WORKFLOW.md` | The end-to-end checklist. Start here when running a project. |
| `docs/1_METHODOLOGY.md` | Why chess scaffolding works; core concepts. |
| `docs/2_CHESS_SCAFFOLD.md` | Selecting a game, PGN, phases, move-metaphor mapping. |
| `docs/3_TRIPLET_SYSTEM.md` | The triplet system — full methodology manual. |
| `docs/4_STEWARD_EXPERIMENT.md` | Running steward agents to generate outline beats. |
| `docs/5_AGENT_CREW.md` | The production crew + Enforcer — evaluation agents. |
| `docs/6_EVALUATION_PIPELINE.md` | Turning raw steward footage into a book outline. |
| `templates/` | Blank fill-in templates for every artifact the workflow produces. |
| `templates/agents/` | Generic agent skeleton + the Enforcer prompt. |
| `tools/chess_narrative_engine.html` | Optional browser tool: PGN in, draft beats out. |
| `tools/CHESS_ENGINE_SPEC.md` | Design spec if you want to build a richer engine. |
| `examples/EXAMPLE_steward_prompt.md` | A worked example showing a filled-in steward prompt. |
| `examples/dnd-narrative/` | An anonymized captured dataset (CSV) from a real classroom narrative game — example raw material a project produces. |

---

## Quick start

1. Read `WORKFLOW.md`.
2. Copy the `templates/` directory into a new project folder.
3. Pick a chess game, save its PGN, fill in the templates in order.
4. Run your steward agents, then the evaluation crew.
5. Assemble the footage into your outline. You are the author; the system
   produces material, not manuscript.

No installation. No runtime. Every artifact is Markdown, YAML, or a single
self-contained HTML file you open in a browser.

---

## Roles

- **Director** — the human author. Owns every creative decision. Nothing
  becomes canon without Director approval.
- **Steward** — an AI agent embodying one character, generating outline beats.
- **Production crew** — AI evaluation agents (Timeline Keeper, Theme Guardian,
  etc.), each owning one domain and staying in it.
- **Enforcer** — a meta-agent that validates every crew output's *process*
  before the Director sees it.

---

## Provenance

Distilled from the production system of an 8-book SF series. All
project-specific names, plot, and canon have been removed; what remains is the
machinery. The bundled `chess_narrative_engine.html` and `CHESS_ENGINE_SPEC.md`
were already project-agnostic and are included unchanged.
