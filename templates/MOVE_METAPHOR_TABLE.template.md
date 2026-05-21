# Move-Metaphor Table — {PROJECT TITLE}

One neutral, structural line per move. This is the shared macro reading of the
game given to every steward. It says what the **board** did and the rough
narrative weight — *not* what a move means to any one character (that is the
steward's job).

**Game:** {game} · **{TOTAL} moves** · **Result:** {1-0 | 0-1 | 1/2-1/2}

How to read the columns:
- **Move** — M1, M2, ... (one row per full move; split into half-moves only if
  you need that resolution).
- **Notation** — the move(s) in algebraic notation, with annotation marks
  (`!`, `?`, `?!`, `??`) kept — they signal beat weight.
- **Eval** — engine evaluation after the move (+ favours White). The *swing*
  from the previous row is your tension delta.
- **Phase** — Opening / Middlegame / Crisis / Endgame.
- **Narrative line** — one neutral sentence: what structurally happened.

---

## Opening (M1–M{n})

| Move | Notation | Eval | Phase | Narrative line |
|------|----------|------|-------|----------------|
| M1 | {e.g. e4 c5} | {+0.2} | Opening | {first positioning} |
| M2 | {...} | {...} | Opening | {...} |

## Middlegame (M{n}–M{n})

| Move | Notation | Eval | Phase | Narrative line |
|------|----------|------|-------|----------------|
| M{n} | {...} | {...} | Middlegame | {...} |

## Crisis (M{n}–M{n})

| Move | Notation | Eval | Phase | Narrative line |
|------|----------|------|-------|----------------|
| M{n} | {...} | {...} | Crisis | {...} |

## Endgame (M{n}–M{n})

| Move | Notation | Eval | Phase | Narrative line |
|------|----------|------|-------|----------------|
| M{n} | {...} | {...} | Endgame | {final move — the result} |

---

## Evaluation curve — notes

Call out the moves where the evaluation swings hardest; those are your major
beats. Mark the peak before the result — often the climax.

- **Biggest swing:** M{n} — {what happened} — {tension delta}
- **Climax candidate:** M{n} — {why}
- **Quiet stretch (breather):** M{n}–M{n}
