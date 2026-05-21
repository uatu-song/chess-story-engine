# Example dataset — D&D narrative game

A real captured dataset from a classroom D&D/narrative game run with the
methodology in this repo. It is included as a **worked example** of the kind
of raw material a project produces before the chess scaffold and steward
agents are applied to it.

## Privacy

The source workbook identified players by school email address. Those have
been anonymized: every email is replaced with `playerNN@example.com` and every
`playername` field with `playerNN`, consistently across all sheets and inside
the embedded JSON. No real personal data is present in these files.

The original `.xlsx` and the email mapping live in the gitignored
`projects/dnd-narrative/` directory and are not part of this repository.

## Files

| File | Source sheet | Rows | Contents |
|------|--------------|------|----------|
| `characters.csv`   | Characters    | 17  | Character sheets, arcs, motifs, pod assignments. `Character JSON` / `Spells JSON` columns hold the full character data as JSON. |
| `roster.csv`       | Roster        | 17  | Player roster with display names and active flag. |
| `sessions.csv`     | Sessions      | 1   | Session structure: hook, complication, crisis, resolution. |
| `encounter_log.csv`| Encounter Log | 192 | Per-scene player actions with dice roll results and outcomes. |
| `pending.csv`      | Pending       | 179 | Submitted-but-unresolved actions awaiting a roll. |
| `writing.csv`      | Writing       | 17  | Player writing notes and drafts tied to sessions. |
