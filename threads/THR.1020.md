---
id: THR.1020
concerns: intent, solution-design
origin: Claude's synthesis
owner: PCHe
priority: low
status: open
---

A mirrored page of the documentation can leave out a fact its owner
carries, and nothing sees it. Found on 2026-12-05 by reading
`docs/reference/repository-layout.md` against its three inputs, after
the release of 7.30: three paths that stand in the comments of the
layouts were gone from the page (`templates/recipe-release-notes.md`
as the shape of the release notes, `docs-map.md` in the entry of
`docs/`, `tmp/research/<run>/` in the entry of `tmp/`), two of them
still on the page of the run before, though the entry in the map asks
for "each comment kept as a fact". The writer reported nothing left
out, the report of the run
(`reviews/2026-12-04-check-documentation-2339-abc5.md`) does not name
the page, and `scripts/docs-check.py` verifies links, the
front-matter, dashes and instance facts, never that a page carries
what its inputs carry. The page also carries one clause no input of
its entry has, "for every new project", from the copy of `CLAUDE.md`
in the writer's context. The need is not new: THR.0620, closed, said
that the writers on the faster model read their inputs loosely and
nothing verifies it, and the brief `next-gen` carries that sentence
among its needs; this thread holds the case that can be repeated and
the kind it narrows the need to. To be settled: whether the forge is
to catch such a loss itself, and where: a rule of the writer for a
page that mirrors a listing (`.claude/agents/docs-writer.md`), whose
every change regenerates every page, or a clause of
`scripts/docs-check.py` that compares a mirrored page with its
inputs. Closed when that is decided and, where something is to be
built, written where it belongs. Claude's view: a check of the paths
a listing names, kept to a reference page that mirrors a listing, is
the smaller of the two and would have caught all three; a rule of the
writer is worth its price only when the writer's definition changes
for another reason. Neither tried. Opened 2026-12-05.

<!-- Shape: templates/thread.md -->
