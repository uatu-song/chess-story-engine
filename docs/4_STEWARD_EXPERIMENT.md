# 4 — The Steward Experiment

A steward is an AI agent prompted to embody one character and generate that
character's outline beats across the chess scaffold. Running all of a story's
stewards is "the steward experiment." It produces the raw footage of the book.

## What a steward produces

Not prose. **Outline beats.** For each move the steward owns, it writes:

1. **The chess reading** — what its triplet pieces do on this move, the
   evaluation swing, the tactical pattern.
2. **The narrative beat** — what that means for this character: what they do,
   feel, decide, lose.

A steward output file is a sequence of these, move by move, in game order.

## Move ownership

Each move is **owned** by one or more stewards. A steward writes beats only for
moves it owns.

- Distribute ownership so every move has at least one steward and the
  protagonist owns the spine of the game.
- Ownership counts can be very uneven. A steward with one move is not a lesser
  steward. **Constraint produces compression** — in practice the stewards with
  the fewest moves often deliver the most emotionally concentrated beats.
- Some moves are owned by several stewards on purpose: those are convergence
  points.

Record ownership in `SHARED_PREAMBLE.md`.

## Convergence points

Designate a small number of moves (three is a good number for a full book) as
**convergence points** — moves where multiple storylines must touch.

At a convergence point, several stewards all write the same moment. One steward
is the **convergence anchor** (usually the protagonist). The anchor writes
first. Its output for that move is extracted into a `CONVERGENCE_EXTRACT.md`
file and handed to every other steward sharing that point.

The other stewards are instructed: **read the anchor's version, then write your
own. Do not conform to it.** The goal is genuine tension between perspectives —
the same catastrophe seen from incompatible angles — not diplomatic agreement.

## Factions

If your story has sides, assign each steward a faction (and note which side the
chess game says wins). Faction shapes the prompt: a steward on the losing side
writes toward defeat; a steward on the winning side writes from strength.

In practice, **antagonist / winning-side stewards often outperform.** Writing
from a position of strength gives the agent permission for clarity and force.
Do not under-resource your antagonists' prompts.

## How to run it

### Step 1 — Build the shared preamble
Every steward receives the same `SHARED_PREAMBLE.md`: the PGN, the
move-metaphor table, the three rules, the convergence protocol, the move
ownership map, and the locked endpoints. Build it once.

### Step 2 — Build individual steward prompts
One prompt per character, from `STEWARD_PROMPT.template.md`. Each contains, in
order: identity, faction, triplet, move list, convergence protocol, starting
state, emotional core, output format. See `examples/` for a filled example.

These steward prompts are **purpose-built for chess-scaffolded outlining**.
They are not the same as any prose-level character-voice document you may keep
elsewhere — those are for the prose stage.

### Step 3 — Run the convergence anchor first
Run the anchor steward (usually the protagonist) before any other. Extract its
beats for each convergence move into `CONVERGENCE_EXTRACT_M<n>.md` files.

### Step 4 — Run all other stewards in parallel
Each steward runs in its **own** session. It receives: the shared preamble, its
own prompt, and any convergence extracts for points it shares.

Stewards **do not see each other's output** (except convergence extracts). They
work blind. This is mandatory — blind parallel runs are what produce genuine
divergence. If stewards can see each other, they converge, and the method
fails.

### Step 5 — Collect
Save each steward's output as `<character>_run1.md`. You now have the raw
footage. Do not edit it yet — evaluation comes next.

### Step 6 — Visualize
Lay all beats out in move order, colour-coded by faction or character. This
exposes timing overlaps (two characters claiming one moment), gaps (moves with
no beat), pacing lumps (too many beats crammed into the endgame), and
choreography needs (who is physically where during a shared moment).

## What to look for when you read the footage

- **Usable beats** — true to character, advancing the story.
- **Standout beats** — moments better than you would have written alone. These
  justify the method.
- **Editorial issues** — contradictions between stewards (a character's age,
  how a mechanic works, who was present). These are **creative forks**, not
  errors — see `docs/6_EVALUATION_PIPELINE.md`.
- **Canon violations** — a steward inventing a fact that breaks
  `CANON_CONSTRAINTS.md`. These *are* errors.
- **Triplet divergence** — are stewards genuinely reading moves differently?
  If two stewards converge on the same reading, a triplet needs reassigning.

## Expectations

A well-run experiment yields a majority of directly usable material on the
first run, plus a set of editorial issues to resolve. Treat anything in the
60–80% usable range as a successful run. The remainder is not waste — the
contradictions are where the Director's authorship happens.

## Multiple runs

Run the experiment more than once. Hold the chess game, move ownership,
convergence points, canon, and character identities **constant**. Change the
**triplets**. Different pieces as a lens produce different readings of the same
moves — a cheap way to generate alternative versions of the book and pick the
strongest beats from each.

## Output of this stage

- `SHARED_PREAMBLE.md`
- One `STEWARD_PROMPT_<character>.md` per character
- One `<character>_run1.md` output per character
- `CONVERGENCE_EXTRACT_M<n>.md` for each convergence point

Next: `docs/5_AGENT_CREW.md` and `docs/6_EVALUATION_PIPELINE.md`.
