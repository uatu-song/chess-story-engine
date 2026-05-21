# 2 — The Chess Scaffold

The scaffold is the spine of the whole project. Choose it carefully; once
steward runs begin, the game is locked.

## Step 1 — Select a game

You are matching a chess game to a story you already have a feel for. Match on
four properties:

| Property | What to match |
|----------|---------------|
| **Result** | Does your story end in a win, a loss, or a draw? White wins, Black wins, or a draw — pick a game whose result matches your intended ending. |
| **Length** | The number of moves sets your beat budget. ~28 moves suits a tight novella-shaped arc; 130+ moves suits a long, sprawling book. One move ≈ one scene/beat is a good first approximation. |
| **Shape** | Find a game whose drama lands where your story's drama lands. A game decided by one late blunder gives you a slow build to a sudden catastrophe. A game of constant tactics gives you relentless escalation. |
| **Character of the loss/win** | Did the loser collapse through overreach, or get slowly squeezed? That *quality* becomes your story's theme of defeat or victory. |

Sources for games: published master games, World Championship archives, your
own games, or any public game database that exports PGN. A famous game adds
nothing the reader will see — pick on shape, not fame.

> **Worked example.** A series rebuilt one book around Carlsen–Nepomniachtchi
> 2021 WCC Game 6 (136 moves, White wins) — chosen because it is the longest
> WCC game ever, a grinding endgame win, matching a book about endurance.
> Another book used a 28-move game where White holds a +8 advantage and then
> blunders into mate — chosen because the story's theme was *overreach
> punished*.

## Step 2 — Save the PGN

Export the game to `chess_game.pgn` in your project folder. Include, if you
can, the per-move engine evaluations (most analysis boards export these). The
evaluation swing is your tension curve — see Step 4.

## Step 3 — Mark the phase boundaries

Divide the game into four narrative phases. The boundaries are judgment calls;
use the position, not a fixed move count.

| Phase | Chess character | Narrative function |
|-------|-----------------|--------------------|
| Opening | Development, positioning | Setup, introductions, low stakes rising |
| Middlegame | Plans collide, pieces commit | Complication, the central problem deepens |
| Crisis | Sharpest tactics, sacrifices | The sequence where it could all go wrong |
| Endgame | Reduced material, the result resolves | Climax and aftermath |

Record the boundaries in `MOVE_METAPHOR_TABLE.md`.

## Step 4 — Read the evaluation curve

Plot the engine evaluation move by move. This is a free tension graph:

- **A large swing** = a major beat. A blunder is a catastrophe; a brilliant
  move is a triumph.
- **A flat stretch** = a breather, a maneuvering scene, character work.
- **The sign** (+ White / − Black) tells you who is narratively ascendant at
  any moment — useful for deciding whose POV dominates a stretch.
- **The peak before the result** is often your climax. In an upset, the side
  that *was* winning is the side that overreached.

## Step 5 — Build the move-metaphor table

For every move, write one line: a high-level narrative interpretation. This is
*not* the final beat — stewards generate those. It is a shared, neutral
reference so all stewards read the same game the same way at the macro level.

Use `templates/MOVE_METAPHOR_TABLE.template.md`. Example rows:

```
| M7  | dxc5  Bxc5 | First contact — an intervention enters the conflict |
| M9  | f4?!  exf4 | Overreach, punished immediately                     |
| M25 | Kd2   Nf2  | The trap closes; the losing side cannot see it yet  |
```

Keep these lines neutral and structural. The *meaning* of M9 to a specific
character is the steward's job. The table only says what the *board* did and
its rough narrative weight.

## Pawns are first-class

Standard chess annotation focuses on the major pieces and tends to ignore pawn
journeys. But a pawn's slow march — dormant for dozens of moves, then advancing
square by square toward promotion — is one of the most useful narrative shapes
the game offers (a long-deferred transformation). If any triplet leans on a
specific pawn, document that pawn's full journey separately in
`PAWN_ARCS.md`. Stewards reading a pawn-based triplet need that file.

## Locked endpoints

From the game, derive the **locked endpoints** — outcomes the story may not
contradict. At minimum: the result, and the key turning point(s). Add your
story's own non-negotiables (a character who must die, an election that must be
lost). Record all of them in `CANON_CONSTRAINTS.md`. Every steward receives
these. They are the walls inside which invention happens.

## The optional browser tool

`tools/chess_narrative_engine.html` is a self-contained tool: open it in a
browser, paste a PGN, assign pieces to narrative roles, and it walks the game
move by move producing draft beats and an evaluation-swing view. It is a
**drafting aid** for Steps 4–5, not a replacement for the steward run. Use it
to sketch the move-metaphor table fast. `tools/CHESS_ENGINE_SPEC.md` is the
design spec if you want to build a richer engine of your own.

## Output of this stage

- `chess_game.pgn`
- `MOVE_METAPHOR_TABLE.md` (phases marked, every move lined)
- `CANON_CONSTRAINTS.md` (locked endpoints)
- `PAWN_ARCS.md` (only if triplets will use pawns)

Next: `docs/3_TRIPLET_SYSTEM.md`.
