# tools/

Two optional, bundled assets. The toolkit works without them — they are
drafting aids for the chess-scaffold stage (`docs/2_CHESS_SCAFFOLD.md`).

## `chess_narrative_engine.html`

A single self-contained browser tool. No install, no server — open the file in
any modern browser.

What it does: paste a PGN, assign chess pieces to narrative roles, and it walks
the game move by move producing draft narrative beats, genre trope suggestions,
and an evaluation-swing view.

Use it to **sketch your `MOVE_METAPHOR_TABLE.md` quickly**. It is a drafting
aid, not a replacement for the steward run — it produces a generic first pass,
not character-specific beats. The steward experiment (`docs/4`) is where the
real outlining happens.

## `CHESS_ENGINE_SPEC.md`

A design specification for building a richer chess-to-narrative engine —
PGN parsing with a chess library, engine analysis via Stockfish WASM, tactical
pattern detection (forks, pins, skewers), and a chess-event-to-story-beat
mapping schema. Reference material if you want to build your own tooling. Not
required to run a project.

Both files were already project-agnostic in the source system and are included
unchanged.
