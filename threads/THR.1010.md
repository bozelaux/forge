---
id: THR.1010
concerns: intent, solution-design
origin: the principal
owner: PCHe
priority: high
status: open
---

`/release --auto` needs no permission beyond its one proposition. In
the release of 7.30, on 2026-12-04, `--auto` drew the principal into a
run of the harness's permission prompts, because two steps have no
script and Claude reached for raw commands of his own around them. The
scan of a render: release step 5 stops only on a hit of the scan the
released version did not carry, and `docs-check.py --file` cannot tell
a new hit from a carried one, so the comparison was made by hand with
git; proposal: `--since <ref>`, printing only the hits absent from the
file at that ref. The failed page: `/document` step 6 regenerates a
page that failed "with the failure named in its task", which is a hand
edit of `tmp/docs-tasks/`; proposal: `docs-state.py` takes the
failures of `docs-check.py` and writes them into the tasks itself. A
third slip, the state render written to the engine root and saved
there (moved into the project the same day), came from a relative
`--out`; Claude's proposal: release step 5 names the full path from
the engine root, or the script resolves `--out` against the project.
Claude's own part, not a gap of the forge: the reads he made with
`ls`, `tail` and a compound `git grep` belonged to Read and Grep and
the status script. A release also leaves no trace on GitHub beyond
the commit: no step of `/release` makes a GitHub release or an
announcement, the last release there was v7.13 and the last
announcement v6-last-stable, all of them made by hand, and 7.14 to
7.29 have neither. On the principal's word on 2026-12-05 the release
v7.30 was made by hand with `gh release create`, its tag at the head
of `main`, its body the sections 7.27 to 7.30 of `RELEASE-NOTES.md`,
its announcement in Discussions, Announcements. Both went up
hard-wrapped at 72 columns, broken into short lines, since GitHub
keeps every line break, and were replaced the same day with every
paragraph and list item on one line (`gh release edit`, the
discussion's body through the API); the same slip recurs at every
post, because the forge says only that prose in a document is
hard-wrapped (CLAUDE.md, Document kinds) and nowhere that text posted
to GitHub, an issue, a comment, a release or a discussion, is not.
Claude's proposal: that sentence beside the rule of wrapping in
CLAUDE.md and in the position that owns it, cited by `/github` and by
whatever makes the GitHub release. To settle: whether
every release or only a tagged one gets a GitHub release and an
announcement, what tag a release without one hangs on, which script
makes it, and whether 7.14 to 7.29 are made up. Claude's view: one
GitHub release per release, its body the new sections of the release
notes, made by a script after the push within the one proposition. It
closes when a `--auto` release runs from the tests to its one
proposition with no prompt and makes its GitHub release itself.
Opened 2026-12-04.

2026-12-05: the third slip is settled: release step 5 names the full
path from the engine root, `--out projects/<slug>/renders/state.md`
(`.claude/skills/release/SKILL.md`), the first of the two ways
proposed; the script is left as it is, since its dry run writes
`--out` from the place it is run. Open now: the two steps without a
script, the GitHub release with its announcement, and the sentence on
text posted to GitHub.

<!-- Shape: templates/thread.md -->
