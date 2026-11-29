---
date: 2026-11-29
project: forge
check: documentation
target: the engine (docs/ at the engine root, the map projects/forge/docs-map.md)
reviewer: the documentation run
---

# Check (documentation) — the engine — 2026-11-29

11 findings, new. The run of the release of 7.26: 115 entries, 7 pages new, 94 regenerated, 14 kept, none removed; 49 mirrored pages written on Sonnet, 52 derived on the session model, Opus 5.5. The check of the pages found 14 failures on three pages (a natural language taken for an instance fact, long dashes); each was regenerated once. Four more pages were written a second time on their writer's report: `docs/use/design-the-solution.md` and `docs/use/bring-in-an-existing-project.md` to take out a claim no input carried, `docs/use/see-where-a-project-stands.md` to undo a placeholder the session itself had asked for against the entry, `docs/extend/add-a-check.md` for its links. What the run read again on disk is said in each finding; the rest stands as the agent reported it.

## Findings

### FND.5240 — medium — Items of the solution design say what the operating layer no longer does
- **Where:** `projects/forge/40-solution-design.md`, read again by the run: SOL.0010 ("the list of commands" among what the core carries); SOL.0170 ("the row of a new prefix in `CLAUDE.md`, ID scheme"), where the table is `.claude/reference/id-prefixes.md`; SOL.0460 and SOL.0660 (`docs/videos/` alone as foreign to the documentation, the index without its articles), where SOL.1040, the document skill and POS.1540 name `docs/articles/` too; SOL.0530 (a release refuses "behind or diverged"), where POS.1710 and the skill add an unreachable origin; SOL.0900 ("two commits with the tag on the engine alone"), where SOL.0510 of the same document, POS.1980 and `scripts/forge-save.py` tag both; SOL.0510 (`unreachable` "Not built" while the next sentences describe what it returns). As reported, not read again: SOL.0180 on what `forge` names; SOL.0800 on the unreachable origin and on what is frozen into the archive; SOL.0520 and POS.1090 on web access (FND.3920).
- **Rule:** POS.0120: where an item and what realises it say different things, that is a finding.
- **Fix:** The items brought to the operating layer's wording in one round.

### FND.5250 — medium — The help of forge-pull shows `forge` as the engine only
- **Where:** `scripts/forge-pull.py`:42, "the engine only (upgrade)", read again by the run; the pull skill and the header's own text name both repositories.
- **Rule:** POS.1980; CLAUDE.md, Portability: each script carries its help in its module docstring.
- **Fix:** The example's comment says the engine and the forge's own project.

### FND.5260 — medium — The ledger script falls back to the archive for more tables than its template names
- **Where:** `scripts/forge-ledger.py`:184, :272, :300, :322 (Documents, Published, Sources, Dependencies), read again by the run; `templates/ledger.md` names the Briefs, Work, Findings and Challenges rows. `docs/about/the-ledger.md` follows the template.
- **Rule:** POS.0120; the template owns the shape of the ledger.
- **Fix:** The template names every table read from the archive, or the script reads the four alone.

### FND.5270 — medium — Two owners differ on whether a research bundle keeps an index of its own
- **Where:** CLAUDE.md, Repository layout (a research bundle is the plan and the notes, no index), against POS.0840 ("A bundle keeps ..."), both read again by the run in part. `docs/about/sources-and-research.md` describes the inner index for bundles of sources only.
- **Rule:** POS.0120.
- **Fix:** POS.0840 says which bundle it means.

### FND.5280 — medium — Further owners that disagree, as the writers report
- **Where:** not read again by the run: POS.0700, which knows the BRD as the one layer existing beyond and not the user stories (`docs/about/where-it-is-going.md`); SOL.0920 and POS.2020 on whether a challenger may be sent to the user stories (`docs/about/the-user-stories.md`); POS.0420, narrower than the challenger's contract on the target (`docs/about/the-challenger.md`); POS.1880 and the header of `scripts/forge-engine.py` on the version floor (`docs/about/another-model-family.md`); POS.1930 and SOL.0900 on what a missing-tool failure names (`docs/about/the-tests.md`); CLAUDE.md and `projects/README.md` ("every project is a repository of its own") and POS.0550, POS.0940 (`docs/about/projects-and-the-engine.md`); POS.1740 without the diverged repository CLAUDE.md names (`docs/about/persistence-in-git.md`); POS.1450, whose last clause leaves to THR.0590 what the planner's definition states (the map).
- **Rule:** POS.0120.
- **Fix:** The principal's judgement of each; a mend lands in the owner.

### FND.5290 — medium — The map and two entries say three kinds of files without a kind, CLAUDE.md names four
- **Where:** the entries of `docs/about/documents-and-records.md` and `docs/reference/document-kinds.md`; CLAUDE.md, Document kinds (an article in `docs/articles/`). Both pages follow CLAUDE.md.
- **Rule:** The documentation contract: an entry keeps to its owner's wording.
- **Fix:** At the next run of the planner the two entries say four.

### FND.5300 — medium — Pages whose writer reports an inference, a slip or a claim weaker than an owner
- **Where:** `docs/reference/templates.md` (an awkward sentence in the intro, an arrow written `->`, two creating commands firmer than the inputs); `docs/reference/commands.md` (two clumsy descriptions); `docs/reference/ledger.md` (the meaning of `current`); `docs/use/migrate-a-project.md` (what the save prints of the tag); `docs/use/critique-the-documents.md` (the target of the example); `docs/use/upgrade-the-engine.md` (the migration before the checks, where the entry names the checks first); `docs/extend/add-an-artefact.md` and `docs/extend/add-a-reviewer.md` (a sign and a command inferred); `docs/about/the-principal-and-claude.md` ("the rules bind Claude, not the principal" reasoned, not stated); `docs/about/the-public-folders.md` (the form of the `output:` line).
- **Rule:** The documentation contract: a page says what its inputs carry.
- **Fix:** The entries name the missing input or cut the claim at the next run; the pages are made again then.

### FND.5310 — medium — Most owners were not read by this run's planner, their entries carried from the previous map
- **Where:** the planner's report: most skills, agents, templates, genre files, script headers, recipes and the briefs, threads and the research index carried unread; SOL.0940 and the design's items on documents, reviewers and first rendering not read.
- **Rule:** `.claude/agents/docs-planner.md`: the map is made from the owners as they stand on disk.
- **Fix:** The next run names the owners changed since the last map and has them read.

### FND.5320 — low — Writers left files behind and read the page they replaced
- **Where:** four stray files in `tmp/` (`scratch-note.txt`, `noop.txt`, `docs-tasks/.scratch-none`, `docs-tasks/.templates-fix-note`), each reported by its writer and deleted by the session; about half of the derived writers read the page's previous version whole and reused its wording, against the isolation (FND.5000, whose sentence was agreed and waits).
- **Rule:** `.claude/agents/docs-writer.md`.
- **Fix:** The sentence of DEC.0550 goes in with the next change of the definition, with one that a writer writes no other file.

### FND.5330 — low — Reason not recorded: new places
- **Where:** the form and the confirmation of a commit message (`docs/about/the-commit-message.md`); why an issue stays listed and only GitHub is read (`docs/about/what-the-forge-reads-on-github.md`); why both public folders are flat (`docs/about/the-public-folders.md`); why there is one output language per project and the briefs are the exception (`docs/about/languages.md`); why a design restates nothing above it (`docs/about/the-solution-design.md`); why two windows are left to git (`docs/about/working-together.md`); why a write of git must go through a script at all (`docs/about/persistence-in-git.md`); why files without a kind have none (`docs/about/documents-and-records.md`); why the archive of the ledger is immutable (`docs/about/the-ledger.md`); why the principal's own files are left alone (`docs/about/renders-and-recipes.md`); why Fable is the default (`docs/start/setup.md`); why the promises of the security policy are what they are (its page).
- **Rule:** The documentation contract: a page says that a reason is not recorded rather than inventing one.
- **Fix:** The principal's reasons, one sentence each, in the owners named.

### FND.5340 — low — Two inputs of the map do not resolve to a heading
- **Where:** `.claude/skills/forge/states/brd.md#Inputs` and the like: the state files mark it as a bold paragraph; `docs/use/share-material-through-a-library.md` and `docs/about/the-document-chain.md`.
- **Rule:** `templates/docs-map.md`, the shape of an input part.
- **Fix:** The template says a bold label is a part, or the entries name the file.

## Resolved by this map
- FND.4990: the readme recipe's Instructions are an input of `docs/start/what-it-is.md`. FND.3630 (parked until this run, DEC.0540): the columns no owner states are dropped from the genres page and the creating command has owners named among the inputs of the templates page. Both by the planner's report, not read again by the run, and not closed by it.

## Not raised
- FND.3940, FND.4980, FND.3580 (parked, DEC.0390) and FND.3400: still Unowned in the map. The reasons the earlier reports list as wanted: nothing new of them.
