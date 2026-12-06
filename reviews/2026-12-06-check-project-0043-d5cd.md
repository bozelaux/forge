---
date: 2026-12-06
project: forge
check: project
target: projects/forge
reviewer: check project (isolated context)
---

# Check (project) — projects/forge — 2026-12-06

1 finding

## Findings

### FND.5500 — low — Two parts of the solution design carry sentences after their `Where`, so the field that should close the item does not
- **Where:**
  - C:\pche\_dev\forge-of-thought\projects\forge\40-solution-design.md:663-664 — SOL.0670 "The project file": after the list of paths comes "A fixture project carries `fixture: true` (SOL.0830)."
  - C:\pche\_dev\forge-of-thought\projects\forge\40-solution-design.md:1719-1724 — SOL.0800 "The migration": after the list of paths comes "The tag before a migration is taken per project immediately before its `/migrate` ... (CHL.0420)."
- **Rule:** An item has its description first and then the fields `Realises:`, `Choice:`, `Where: \`<path>\`` in that order, `Where` being the path (C:\pche\_dev\forge-of-thought\templates\solution-design.md, Parts; C:\pche\_dev\forge-of-thought\.claude\skills\forge\states\solution-design.md:95-97). The whole file is read against its template (the Lens, point 6; SOL.0970). In both items a sentence of the description stands behind `Where`, where a reader of the paths does not look for it.
- **Fix:** immediate fix: move each trailing sentence up into the description of its item, before `Realises:`, wording unchanged, so that `Where` closes the item.

## Facts
- **`logo.png`:** the project has none; it is optional (POS.1010).
- **Coverage of this run, since the Lens asks for the whole:** the intent was not read whole. `10-intent.md` has 3318 lines; lines 1-859, 1236-1279, 2102-2165, 2976-2995 and 3296-3318 were read, the rest was covered only by search (headings, the ID of every item, IDs outside four digits or outside the tens, code spans broken at a line end, the citation of every mined brief). A shape defect inside the unread positions and rejected directions would not have been seen.
- **Read whole:** `project.md`, `.gitattributes`, `.gitignore` (each against its template), `40-solution-design.md`, `work/engine-map.spec.md`, the three companions in `published/`, THR.1020, THR.1030, THR.1040, THR.1050, the three latest reports of this check.
- **Read in part or by search:** the nine recipes (header, section order, Inputs, Format); the other three work specifications (header, sections, ASM and TBC items); the briefs (headers); the renders and `README.md` (provenance only); `sources/00-INDEX.md`, both bundle indexes and `research/00-INDEX.md` (header, entry headings, field counts); `decisions.md` (headings, and whole from DEC.0550); `docs-map.md` (header, Paths, section headings); the other threads (status, and dated continuations by search); the history companions (records since 2026-12-04, first fields only); `ledger.md` (lines 1-250 and the Findings table by search).
- **Not opened:** the text of the renders, `work/engine-map.xlsx`, the three Markdown work files, the research notes and bundles, the source files, the closed threads, the archives. Git was not read.
- **Recipe inputs:** every declared input exists on disk, the engine's files among them.
- **Earlier findings of this check:** none is open in the ledger. FND.5410 was looked at again while the solution design was read whole: no path or name is split inside a code span any more. The states earlier decisions accept were not raised: POS.0005 and REJ.0125 outside the tens (DEC.0110), `00-brief.md` as a placeholder (DEC.0010); the rejected FND.2720 (DEC.0330), FND.2960 (DEC.0350), FND.3560 (DEC.0370) and FND.5220 (DEC.0560) concern files not opened in this run.
