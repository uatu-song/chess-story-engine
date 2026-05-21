# 3 — The Triplet System

The triplet is the heart of the toolkit. It is what turns one chess game into
many simultaneous stories.

## What a triplet is

Each character is assigned **exactly three chess pieces** from the scaffold
game. Those three pieces are that character's **interpretive lens**: when the
steward reads a move, it reads it through these pieces and no others.

A triplet is **not** a label ("the queen represents the hero"). It is a
cognitive architecture — a fixed, repeatable way of seeing. Give a steward the
same three pieces every time and it will read every move with the same
instrument. That consistency is what produces a coherent character voice across
dozens of beats.

## Why three

One piece is a symbol — too thin to sustain a character. Five pieces is a
crowd — no coherent lens. Three is the smallest set that can hold a tension:

- a piece for the character's **public/passive self** (what others see),
- a piece for the character's **agency** (what they actively do),
- a piece for the character's **vulnerability or cost** (what it takes from
  them, or what they could become and might not).

That triad — *seen / does / costs* — is a complete character in miniature. It
is a strong default, not a law. A character defined by a single overwhelming
relationship might take three pieces that are all facets of that relationship.
Trust the triad first; deviate deliberately.

## How to assign a triplet

For each character, work through four questions.

1. **What is their public face?** Find a piece whose *position* matches. A
   piece everyone protects. A piece that sits exposed. A piece on the back
   rank. This is usually the "seen" piece.

2. **What do they *do*?** Find a piece whose *activity* matches. A knight that
   leaps and forks. A rook that makes the most captures. A bishop that strikes
   once and is lost. Look at the move list of candidate pieces — capture
   counts, how long they survive, how often they are threatened.

3. **What does it cost them?** Find a piece whose *fate* matches. A piece
   captured early. A piece pinned and helpless. A pawn that marches the whole
   board and is taken one square from promotion. This is the vulnerability
   piece, and it is often a pawn.

4. **Do the three relate?** A good triplet has an internal story. "Diminishing
   status, increasing meaning" — queen, then rook, then pawn. "Three scales of
   one person" — king (what others see), knight (what she does), pawn (what she
   could become). Write that relationship down. If the three pieces are just a
   list, the triplet is weak.

## The four rules

### Rule 1 — Triplets are rebuilt per game
A triplet is a lens onto **this game**, not a permanent character schema.
Characters keep their identity, voice, and arc across books or projects — but
when the scaffold game changes, the triplet is reassigned from scratch. A
character's piece in book one does not constrain their piece in book two.

### Rule 2 — Pieces may recur across triplets
The same piece can appear in several characters' triplets. **This is
encouraged.** Divergence is the point: the same piece, read by different
characters, means different things. One character reads the white king as
"the prize I protect"; another reads it as "the square I stand beside but may
never occupy"; a third reads it as "the asset I signed off on." Same piece,
three valid simultaneous readings. Maintain a **shared-piece index** (see
below) so you can see, at a glance, every recurrence and every reading.

### Rule 3 — Cross-faction lenses are allowed
A character's triplet may include a piece from the *opposing* side when that
piece **defines or shaped** the character. A piece the character does not
control, cannot move, but reads everything through — the shape of their grief,
the enemy that made them. Cross-faction pieces are **interpretive only**: the
character never moves them, but they are part of how that character reads the
board. Use sparingly; one cross-faction piece in a triplet is plenty.

### Rule 4 — Piece-fate is not character-fate
This is the most important interpretive rule. **See the next section.**

## Piece-fate ≠ character-fate

Chess language is violent and casual about it: pieces are "captured," "killed,"
"lost," they "die." **In this system those are chess events, not narrative
deaths.**

When a character's piece is captured, the steward translates that into a
narrative event **consistent with that character's canon**. The character does
**not** literally die unless `CANON_CONSTRAINTS.md` says so.

Translate piece-fate like this:

- **A capture suffered by the character's piece** = a narrative defeat, a
  near-miss, a loss of capability, a witnessed death of someone else, a moment
  of being overpowered. *Not* the character's death.
- **A capture made by the character's piece** = a takedown, an arrest, a
  confrontation won, an obstacle removed. *Not necessarily lethal* — match it
  to the character's established methods.
- **A piece that promotes** = a transformation, an ascension, a becoming.
- **A piece that reaches the brink of promotion and does not** = an arrested
  transformation — one of the most powerful shapes the game offers.
- **A piece that never moves** = stasis, paralysis, an observer pinned in
  place by circumstance.

Before a steward interprets any piece-fate as character-fate, it must check
`CANON_CONSTRAINTS.md`. If canon says the character survives, a captured piece
is a *defeat*, full stop.

## The shared-piece index

Maintain a table of every piece used in more than one triplet, with each
character's distinct reading. It is your check against accidental convergence:
if two characters read a recurring piece the *same* way, one of the triplets is
not pulling its weight. Template: the bottom section of
`TRIPLET_ASSIGNMENTS.template.md`.

## Anchoring to story tentpoles

If your story has fixed tentpole moments (a series of locked scenes the book
must contain), map each one to a move range and note which triplet pieces are
most active there. This tells you, before any steward runs, whether your
triplets actually have coverage at the moments that matter. If a tentpole move
range has no active triplet pieces, a triplet is mis-assigned.

## When a triplet is wrong

A triplet is a hypothesis. After the first steward run, ask: did this
character's beats feel alive? If a steward read its three pieces and the game
still felt flat, **the triplet is wrong — change it before the next run.**
Reassigning triplets between runs is the intended way to explore alternate
readings of the same game.

> *The triplet is a lens, not a cage.*

## Output of this stage

- `TRIPLET_ASSIGNMENTS.md` — every character, three pieces, the reading of
  each, and the relationship between them.
- The shared-piece index, filled in.
- `PAWN_ARCS.md` if any triplet uses pawns (see `docs/2_CHESS_SCAFFOLD.md`).
- Director ratification before steward runs begin.

Next: `docs/4_STEWARD_EXPERIMENT.md`.
