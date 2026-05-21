# Workflow — Running a Chess Story Engine Project

This is the operational checklist. Each step links to the manual that explains
it. Work top to bottom; later steps consume the artifacts of earlier ones.

The toolkit produces a chain of artifacts. Copy `templates/` into your project
folder and fill each template as you reach its step.

```
chess game ─▶ move-metaphor table ─▶ triplet assignments ─▶ steward prompts
   ─▶ steward run (outline beats) ─▶ evaluation crew ─▶ Enforcer ─▶ Director
   ─▶ assembled outline ─▶ prose
```

---

## Phase 0 — Setup

- [ ] Decide your story's locked endpoints (the non-negotiable outcomes).
- [ ] List your characters and which "side" each is on.
- [ ] Copy `templates/` into a new project directory (its own repo or folder).

## Phase 1 — The chess scaffold
*Manual: `docs/2_CHESS_SCAFFOLD.md`*

- [ ] Select a real chess game whose shape and result match your story.
- [ ] Save its PGN as `chess_game.pgn`.
- [ ] Identify the phase boundaries (opening / middlegame / crisis / endgame).
- [ ] Fill `MOVE_METAPHOR_TABLE.md` — one narrative line per move.
- [ ] Fill `CANON_CONSTRAINTS.md` — locked endpoints and inviolable facts.

## Phase 2 — Triplets
*Manual: `docs/3_TRIPLET_SYSTEM.md`*

- [ ] Assign each character a triplet of 3 pieces in `TRIPLET_ASSIGNMENTS.md`.
- [ ] If any triplet leans on pawns, fill `PAWN_ARCS.md`.
- [ ] Fill the shared-piece index (which pieces recur, how each is read).
- [ ] Director ratifies the triplets before any steward runs.

## Phase 3 — Steward prompts
*Manual: `docs/4_STEWARD_EXPERIMENT.md`*

- [ ] Fill `SHARED_PREAMBLE.md` — given to every steward.
- [ ] Assign move ownership (which steward writes which moves).
- [ ] Designate convergence points (moves multiple stewards share).
- [ ] Build one `STEWARD_PROMPT.md` per character from the template.

## Phase 4 — The steward run
*Manual: `docs/4_STEWARD_EXPERIMENT.md`*

- [ ] Run the convergence-anchor steward first; extract its convergence
      outputs into `CONVERGENCE_EXTRACT.md` files.
- [ ] Run all other stewards in parallel, each in its own session.
- [ ] Collect outputs as `<character>_run1.md`.

## Phase 5 — Evaluation
*Manuals: `docs/5_AGENT_CREW.md`, `docs/6_EVALUATION_PIPELINE.md`*

- [ ] Run the 5-agent evaluation crew against all steward outputs.
- [ ] Run the Enforcer against each crew report.
- [ ] Collect editorial issues (steward contradictions = creative forks).
- [ ] Director resolves each editorial issue.

## Phase 6 — Assembly

- [ ] Director-led cinematic blocking (sequence, POV, intercutting).
- [ ] Assemble the validated beats into a single linear outline.
- [ ] (Optional) additional runs with different triplets for variant readings.
- [ ] Generate prose from the assembled outline.

---

## Iteration

The system is designed for **multiple runs**. What stays fixed across runs:
the chess game, move ownership, convergence points, canon constraints,
character identities. What changes: the triplet assignments. Different pieces
as a lens produce genuinely different readings of the same moves.
