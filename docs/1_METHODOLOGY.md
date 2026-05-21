# 1 — Methodology

## What this is

A method for plotting fiction. Instead of asking *"what happens next?"*, it
asks *"what does this moment mean to **this** character?"* — once for every
character, simultaneously — and treats the disagreements between those answers
as the raw material of the story.

The structure that makes this possible is a **chess game**.

## Why a chess game

A chess game is the right scaffold for three reasons.

1. **It is neutral.** The game was played by strangers who never heard of your
   story. It cannot bend to flatter your plot, cannot resolve your tension
   conveniently, cannot give a character an easy win. It pushes back. Every
   borrowed structure that *was* designed for narrative (three-act templates,
   beat sheets, the hero's journey) carries narrative assumptions. A chess game
   carries none.

2. **Its shape is already dramatic.** A real game has an opening (positioning,
   low stakes), a middlegame (commitment, complication), a crisis (the sharpest
   tactics), and an endgame (resolution). That is a story shape. You are not
   imposing it; you are discovering it.

3. **It is quantified.** Every position has an engine evaluation. The swing in
   that number from move to move is a tension curve you did not have to invent.
   A blunder is a gut-punch beat. A long quiet maneuvering phase is a breather.
   The +/- sign tells you who is ascendant.

The game is scaffolding, not metaphor. You are not saying "the story *is* the
chess game." You are using the game's skeleton to hang narrative on, the way a
sonnet's 14 lines are a skeleton, not a meaning.

## The five core concepts

### The scaffold
One real chess game in PGN notation. Each move (or half-move) maps to one
narrative beat. The game's result and key turning points are locked endpoints
the story must honor. See `docs/2_CHESS_SCAFFOLD.md`.

### The triplet
Each character is assigned **three chess pieces** as an interpretive lens. They
read every move that matters to them through those three pieces. The triplet is
chosen to encode the character's arc — their public self, their agency, their
vulnerability. See `docs/3_TRIPLET_SYSTEM.md`.

### The steward
An AI agent prompted to *embody* one character — their voice, worldview, and
emotional core. A steward does not write prose. It generates **outline beats**:
for each move it owns, the chess reading plus the narrative meaning that falls
out of it. See `docs/4_STEWARD_EXPERIMENT.md`.

### Divergence by design
Stewards run independently and never see each other's work. The same move read
through different triplets produces genuinely different beats. At designated
**convergence points**, multiple stewards write the same moment — and are
instructed to produce tension, not agreement. The contradictions that result
are creative forks for the Director to resolve, not bugs.

### Generation vs. evaluation
Two separate phases, never mixed. Stewards **generate** freely and
imaginatively. A **production crew** of evaluation agents then critiques the
output rigorously — timeline coherence, theme, pacing, dramatic irony. Mixing
the two kills both: a steward that self-censors is timid; an evaluator that
invents is unreliable. See `docs/5_AGENT_CREW.md`.

## The principles

1. **Character-first, not plot-first.** "What would I do?" beats "what should
   happen?"
2. **Constraint produces creativity.** Locked endings, assigned moves, and a
   fixed triplet force invention within walls.
3. **Divergence is the point.** Stewards work blind to each other.
   Contradictions are features.
4. **Generation and evaluation are separate phases.**
5. **The Director is the author.** The system produces footage. The human
   assembles the film. Nothing reaches manuscript without Director approval.
6. **The chess game is neutral scaffolding** — structure without prescription.

## What the system is not

- It is not an automatic novel generator. It produces *footage*; assembly is
  human work.
- It is not a chess-themed story generator. The reader never needs to know a
  chess game was involved. The scaffold is invisible in the final prose.
- It is not deterministic. Run it twice with different triplets and you get
  two different books from the same game.

## Where to go next

`docs/2_CHESS_SCAFFOLD.md` — pick your game and build the move table.
