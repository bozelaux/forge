---
date: 2026-12-06
project: forge
check: documentation
target: the engine (docs/ at the engine root, the map projects/forge/docs-map.md)
reviewer: the documentation run
---

# Check (documentation) — the engine — 2026-12-06

6 findings, new; 8 still open. The run of the release of 7.33: 116
entries, one new (`docs/about/the-core-and-what-is-read-on-demand.md`),
98 regenerated, 17 kept, none removed; the mirrored pages written on
Sonnet, the derived on the session model, Opus 5.5. The planner
rewrote the map after the split of CLAUDE.md into the files of
`.claude/reference/`. The check of the pages found 26 failures on five
pages: a long dash on table rows and lines copied from their owners
(`docs/reference/document-kinds.md`, `docs/reference/id-scheme.md`,
`docs/reference/research-bundle.md`,
`docs/use/share-material-through-a-library.md`) and a word of the
conversation language in the list of names considered
(`docs/about/what-it-is-and-is-not.md`). Each was regenerated once
with its failure named in its task; the second check: 117 files, no
failure. Nothing was read again by the run beyond the failing lines;
the rest stands as the agents reported it.

## Findings

### FND.5510 — medium — The owner of the step of a conflict names git commands the map forbids on its page
- **Where:** `docs/use/settle-a-conflict.md`: its writer reported that
  `scripts/hook-git.py` names `git checkout --ours` and `--theirs`
  among the finishing commands of a conflict, while the entry's
  must-not forbids exactly those on the page.
- **Rule:** POS.0120: where an item and what realises it say different
  things, that is a finding; `templates/docs-map.md`, the must-not of
  an entry.
- **Fix:** The entry's must-not brought to the hook's list, or the
  hook's list to the rule the must-not stands for.

### FND.5520 — medium — The map and the design group the screenplay's sidebar differently
- **Where:** the entry of the screenplay page says the sidebar groups by
  section; the solution design says by file name, as the writer of
  `docs/about/the-screenplay-and-its-player.md` reported.
- **Rule:** POS.0120; `templates/docs-map.md`, the says of an entry
  follows its owner.
- **Fix:** The entry brought to the design's wording, or the design to
  what the player does.

### FND.5530 — medium — Owners' tables carry a long dash a page may not carry
- **Where:** `.claude/reference/document-kinds.md`,
  `.claude/reference/id-prefixes.md`, `templates/research.md` (the
  `usage` value) and the light check's message of a missing library: a
  mirrored page copying them failed the check on every row, five
  pages at this run.
- **Rule:** `scripts/docs-check.py`, its header: no long dash on a
  page; `templates/docs-map.md`, a mirrored entry copies its owner.
- **Fix:** Either the entries of mirrored pages say how a long dash of
  the owner is written, or the owners lose the long dash; the
  principal's choice.

### FND.5540 — medium — The release-notes recipe reads the design's history, its genre says the intent alone
- **Where:** `projects/forge/recipes/release-notes.md` against its
  genre file, as the planner reported under what did not fit.
- **Rule:** POS.0120; a recipe follows its genre.
- **Fix:** The recipe or the genre brought to the other.

### FND.5550 — medium — An entry whose kind does not fit its matter
- **Where:** `docs/extend/what-it-is-made-of.md`: the entry asks for a
  how-to, its matter is a table, a line of flow and the ideas behind
  it; the writer placed them under how-to headings and cut the reasons
  a how-to does not carry. The planner reported the same of
  `docs/start/what-it-is.md` (an explanation in the section start) and
  `docs/use/run-the-tests.md`.
- **Rule:** `templates/docs-map.md`, the kind of an entry and its
  outline.
- **Fix:** The entries given the kind their matter has.

### FND.5560 — low — Reason not recorded: new places
- **Where:** why Forge of Thought was preferred to the other names
  considered, why sponsorship, funding, adoption and delivery lie
  outside the forge (`docs/about/what-it-is-and-is-not.md`); why
  `--undo` refuses on a project outside git; why a new lens, persona or
  check comes only where what it finds genuinely differs (a position
  outside the entry's inputs); why an engine's settings path moves
  into its row (`docs/extend/add-an-engine.md`, the writer inferred one
  from the design).
- **Rule:** The documentation contract: a page says that a reason is
  not recorded rather than inventing one.
- **Fix:** The principal's reasons, one sentence each, in the owners
  named.

## Still open
- FND.5420: the planner's Unowned list stands as at 7.30 (session and
  harness, what Claude is, how the integrator fetches a merge-request
  branch, why a project records no engine version, the reason for
  intent-first, which command runs each script, when each template and
  genre fits), and adds the address of the forge project's own
  repository as something a page may print.
- FND.5430: the planner brought the glossary inputs, REJ.0160's ledger
  clause and the thread placeholder to the owners; the repository
  address has no owner yet (now in FND.5420).
- FND.5440: the entries were narrowed; writers still reported claims of
  their own: the trial command of an engine and its note
  `<name>.trial.md` (`docs/extend/add-an-engine.md`); the commands
  that compose three recipe genres and the creating command of each
  state's template, read from comments (`docs/reference/templates.md`);
  a "You should now see" line (`docs/extend/add-a-command.md`).
- FND.5460: no owner gained the reasons it lists.
- FND.5310: the planner carried the owners unchanged since the last map
  without reading them again, as it reported.
- FND.5320: a writer left `tmp/unused.txt` in the engine's `tmp/`.
- FND.5450: the glossary's writer reported reading its inputs; whether
  all were read again is not shown by the run.
- FND.3920: POS.1090 and SOL.0520 still say web access is approved per
  domain; `.claude/settings.json` holds no such rule, as the planner
  reported.

## Not raised
- The planner's older disagreements of design and scripts (SOL.0510,
  SOL.0900, SOL.0170, SOL.0180, SOL.0660, SOL.0530, SOL.0030), not
  re-checked by it; the carried items of its report (`/man` reads files
  no entry takes, the real count of tests in the test skill, the
  mailmap, the three senses of "engine", instance content in the
  owners, the map's template without a Shape line): nothing new of
  them.
