# 6 — The Evaluation Pipeline

This is what happens *after* the steward run: turning raw footage into a book
outline the Director can hand to prose.

```
steward footage ─▶ 5-agent evaluation ─▶ Enforcer validation
   ─▶ editorial resolution ─▶ cinematic blocking ─▶ assembled outline
```

## Stage 1 — Five-agent evaluation

Run the five core crew agents (Timeline Keeper, Status Tracker, Theme Guardian,
Reader Proxy, Pacing Monitor) against all steward outputs. See `docs/5`. Each
produces a domain report. Capture each report in `EVALUATION_REPORT.md`.

## Stage 2 — Enforcer validation

Pass every evaluation report through an Enforcer session. Only APPROVED reports
advance. REJECTED reports go back to the agent; FLAGGED reports go to the
Director with the concern attached. See `templates/agents/enforcer.md`.

## Stage 3 — Editorial resolution

The evaluation surfaces two different kinds of problem. Treat them differently.

### Canon violations — errors
A steward invented a fact that contradicts `CANON_CONSTRAINTS.md`. There is no
decision to make: the beat is wrong and must be corrected or cut.

### Editorial issues — creative forks
Two stewards, working blind, interpreted the same thing two different ways. A
character is 15 in one steward's beats and 17 in another's. Two stewards both
claim to have caused the same event. A mechanic works one way for one steward
and another way for another.

These are **not bugs**. Each is a fork in the road where the Director chooses
which steward's interpretation becomes canon. They are the precise points where
the system hands authorship back to the human. Expect roughly a dozen per
full-book run.

For each editorial issue, log: the issue, the stewards involved, each
interpretation, and — once decided — the Director's ruling and its rationale.
A ruling may require regenerating the losing steward's affected beats.

Common editorial-issue categories to watch for:

- **Counts and numbers** — quantities a steward stated differently.
- **Ages and timelines** — character ages, how long something took.
- **Mechanics / lore** — a steward inventing or varying how something works.
- **Ownership claims** — two stewards both claiming credit for one beat.
- **Presence** — two stewards placing a character in different places at one
  moment.
- **Timing overlap** — two beats that cannot both occupy the same move.

## Stage 4 — Cinematic blocking

With validated, reconciled footage, the Director directs the **blocking** —
how the beats become scenes. This is a creative pass, supported (not decided)
by the Scene Choreographer and Pacing Monitor:

- Which beats play **simultaneously** versus **sequentially**.
- Where **POV shifts** occur.
- How convergence points **choreograph** across characters — who is physically
  where, who sees what.
- The **intercutting rhythm** between parallel storylines.

## Stage 5 — Assembly

Collapse the per-steward, per-move beats into a **single linear outline** in
move order, with POV and blocking decisions applied. This is the book outline.
Gaps (moves with no beat) get filled or the moves get merged; lumps (too many
beats on one move) get spread or cut.

## Stage 6 — Prose

The assembled outline goes to the prose stage. That is downstream of this
toolkit — the toolkit's job ends with a validated, blocked, assembled outline.

## The division of labour

| Who | Does |
|-----|------|
| Stewards | Generate beats — freely, blind, in character. |
| Crew | Evaluate beats — narrowly, in-lane, sourced. |
| Enforcer | Validate that the crew followed process. |
| **Director** | Resolve forks, block scenes, assemble, approve. **The author.** |

The system never decides the story. It generates options and pressure-tests
them. Every binding choice is the Director's.

## Iterating

After assembly, you may run the whole experiment again with new triplets
(`docs/3`, `docs/4`). Pull the strongest beats from each run. The chess game,
move ownership, convergence points, and canon stay fixed; the triplets and the
resulting readings change.
