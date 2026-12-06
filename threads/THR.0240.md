---
id: THR.0240
concerns: intent
origin: the principal
owner: PCHe
priority: high
status: closed
---

The size of CLAUDE.md. 523 lines on 2026-09-03 and
growing with every iteration; THR.0190 already records that a split
moves rules from always-on to on-demand and is a behaviour change, not
a cut. To be dealt with sooner or later whatever becomes of THR.0230,
which would help. Opened 2026-09-03 at the principal's direction. To
think through: what must be always-on, what can live in commands,
skills and templates and be read when its situation arises, and how
the effect is measured — by behaviour, never by line count. Measured
2026-09-06 at the THR.0270 trial (POS.1120): every reviewer subagent
receives, in its first user message before the task, the whole
CLAUDE.md together with `CLAUDE.local.md` (then still carrying the
git identities, since moved out, POS.0950), the assistant's memory
file and the git status — about 600 lines, the largest block of its
context, several times its own agent body and contract together; the
instance facts of `CLAUDE.local.md` (principal, language, git
identities) thereby reach an isolated reviewer that needs none of
them. The cost of CLAUDE.md is paid once per reviewer run, not once
per session. The single-source-of-truth check of 2026-09-06 (history
3.49) took CLAUDE.md from 636 to 584 lines by citation alone; what
must be always-on is still this thread's question. First instance
of the answer, 2026-09-14: the walkthrough paragraph became one
sentence and a pointer to a skill, with a hook repeating the hard
sentence at every prompt (POS.1170) — always-on is one sentence and
a pointer, the detail a file read when its situation arises.
The single-source-of-truth check of 2026-09-20 found seventeen
restatements; nine were settled the same day (history 4.16) and
eight low ones deferred until after THR.0390, whose condition fell
when that thread closed on 2026-09-26 — they are on the table
again, with no date set. They reach
into the wording of CLAUDE.md and into the Commands table the
README and `/man` derive from: state vocabularies enumerated in
three places, the critic contract restating prime directive 8, the
brief's rules restated in two state files, genre checklists beside
their skeletons, index fields and ledger columns restated by
`/ingest` and `/research`, the bundle index entry as a declared
copy, sentences echoed inside CLAUDE.md and in skills, rosters
written out by name. The report is not filed; a re-run of the check
gives them again.

2026-09-28: the elicitation per artefact (POS.1310) is the move of
the rules of particular artefacts out of CLAUDE.md into their
definitions. The brief's estimate is 43 to 53 lines fewer of 663
in the always-on part, the state files growing by about as much;
the line count is an effect, the proof is conduct (POS.1380).

2026-10-02: the move is done, by walkthrough (intent 4.49). The
eight low restatements, filed that day as findings of the check,
are settled with it; one stays parked, FND.0650, the genre
checklists beside their skeletons. What must be always-on beyond
that is still this thread's question.

2026-10-22: 815 lines, the first release of the brief collaboration
and the hook on git among what grew it; FND.0650 stays parked.

2026-11-13: worked in the brief `00-brief-engine-split.md` (0.1),
sections The boundary and The order I see: CLAUDE.md cleaned and
the include made is the first step the principal pictures, and what
must be always-on stays among the brief's open points. This thread
closes when the brief is mined.

2026-11-14: a first try at the cut, in progress, nothing decided.
Drafts only, in `tmp/split/` (not in git): `CLAUDE.anvil.md`, the
rules of every project, 171 lines; `forge-layer.md`, the rules of the
forge alone, 91 lines; `kam-co-slo.cs.md`, where each section of
today's 920 lines went. Said in the conversation and not decided: a
division of the rules of conduct between the base and the forge
layer, with one write per round in the base and elicitation in the
layer; intent-first widened to what is built from an intent outside
the chain. The principal stopped the walk: the division was made
without being shown whole and was then put to him as isolated
decisions; he doubts this is the right way and is thinking it over.
Next: his word on how to go on, before any item of the draft is taken
up again. Nothing here is to be read as agreed.

2026-11-15: the principal's word on how to go on: a map of the whole
first, so that the division is seen whole before any piece is
decided. Made the same day as a work product, `work/engine-map.xlsx`
with its specification: 323 rows, CLAUDE.md taken apart into 215
pieces and the rest of the tree into 108 mechanisms, the targets
Claude's proposals until judged. The work runs on the branch
`claude-md-optimisation` of both repositories. Open: the principal's
judgement of the map (TBC.0300), then the boundary.

2026-11-16: the cut is steps 1 and 4 of the plan in the brief
`00-brief-engine-split.md` (0.6), section The plan. Done today: the
cases in which the forge went worse written down
(`sources/engine-split/conduct-baseline.md`), the line on skills
added to the per-prompt hook, and step 1 verified piece by piece in
the map (`work/engine-map.xlsx`): 102 pieces and 412 lines of 866,
26 a clean strike, 35 a strike with citations to repoint, 38 with
their owner to be completed first, and three catalogues last, with
their readers. The first batch is struck the same day: 23 of the 26
clean strikes, CLAUDE.md from 920 lines to 863, the tests green.
Three were left standing, the reason beside each in the map: 27, the
whole of prime directive 8, whose strike would renumber directives
cited by their number; 114, three lines of the layout tree that a
page of the documentation mirrors; 215, a rule whose wording stands
nowhere else. Before the strike the documentation map and the
citations of a directive by its number were read, which the agents
had not read; the recipes that take CLAUDE.md whole were not, and are
covered by the renders made again on `main` and read before a
release. The rest of step 1 is then taken by the sections of CLAUDE.md
and no longer by the kind of verification, since the sentences of a
section are interleaved: whatever of step 1 remains in a section is
done together, a strike, a citation repointed, an owner completed.
Step 1 is walked whole that day, no piece of it left untouched. Done:
41 pieces struck and 15 moved, CLAUDE.md from 920 lines to 671, the
tests green at every save. The last batch went the principal's way of
that day: the table of commands and the layout of the engine's root
moved word for word into files of their own read on demand,
`.claude/reference/commands.md` and
`.claude/reference/repository-layout.md`, which CLAUDE.md names by a
path written as text, never as an import, and which their readers
read there, the manual, the engine check and the documentation's
planner. Not verified: that Claude Code loads nothing of that folder
by itself; a new session on the branch will show. Deferred and not
decided, the principal's word of that day, 46 pieces and about 152
lines: they wait for three decisions and not for more striking. First,
how the reviewers get the rules of isolation without three copies in
their contracts: the section Isolated reviewers is the one owner about
thirty-five citations point to. Second, where the checks read their
rules if not in CLAUDE.md: the light check reads Versioning & status,
the project check the ID scheme and prime directive 6, every rule
there; a file CLAUDE.md names may be the answer, at a higher risk,
since a rule must hold when the file is not open. Third, how a
template comment copied into the files of the projects is changed:
most of what is deferred in Document chain cites one or would be owned
by one. The map carries the record of what is done
(`work/engine-map.xlsx`: the state of each piece, what was done to it,
and a log of the steps), and its log names the pages of the
documentation to be looked at when it is made again on `main`. Next:
the principal's word on the three decisions, or step 2 of the plan.
First in the next session, on the branch: look that nothing of
`.claude/reference/` is loaded, and run the engine check as the test
of the day's changes. Seen that day, for the measure: the line on
skills in the per-prompt hook did not stop one case of a skill's work
done by hand, the tests run beside another command in the middle of a
turn, where the hook's reminder does not reach.

2026-11-16, later that day. The day's changes were tested on the
branch by four checks. The project check and the light check on
this project conform. The engine check filed three findings
(`reviews/2026-11-16-check-engine-2239-caa3.md`), one of them the
day's own consequence: the solution design still places the table of
commands and the layout in CLAUDE.md, and neither it nor the intent
names `.claude/reference/` (FND.4760). The single-source check filed
eleven
(`reviews/2026-11-16-check-single-source-of-truth-2240-31c3.md`),
none of them a second wording made by a move. Five immediate fixes
are on disk and not saved, the tests green, 253 passed. A sixth, the
comment of `templates/history.md` (FND.4830), was made and taken
back: the light check compares that comment with its copy in every
history companion, and it had been taken back once before
(FND.4750). From it the third decision was taken up in a round on
the intent, interrupted to finish the checks. Accepted by the
principal and not yet written into the intent, a new position beside
POS.1070: "A skeleton's comment stays in the skeleton. The comment
of a template says how a file is made and kept, and is read there by
whoever makes the file or checks it; no file made from the template
carries it, a history companion and a resource index no more than an
artefact. A rule a comment owns therefore stands once (POS.1070),
and a change of a template's wording changes no file of any
project." Proposed by Claude and not judged: new threads are born
without the comment, open threads lose it at the migration, closed
threads keep it, being immutable, and the check leaves them out.
Still to be worked in that round: the solution design, where the
fixture's histories and indexes carry the comments; the comparison
in `scripts/forge-check.py`, turned into a finding on a file that
still carries a comment; the migration that strips it. The findings
of the two reports were walked and written the same day, one left
open for that round (FND.4830). The principal's word of that day: when
the slimming, or a phase of it, is done, the intent and the solution
design are brought to where it got, and the folder
`.claude/reference/` is worked in with that. Where that round stands
for the next session: the position is accepted and not written into
the intent; the second item was put and not judged, now with
`decisions.md` in it: new files of every kind are born without the
comment; open threads, history companions, the indexes and
`decisions.md` lose it at the migration; closed threads keep it,
being immutable, and the check leaves them out, no exception to
immutability being made for it. Known of the size: the record of
2026-11-10 at SOL.0950 says every `decisions.md` carries a copy too,
and the record of 2026-11-13 in the intent's history counts 84 history
companions across the projects. After that item come the solution
design, the comparison in `scripts/forge-check.py`, the migration and
its tests; then FND.4830 closes. The IDs cited in
`work/engine-map.xlsx` were read by no check of the day.

2026-11-17: the third decision is taken and written: a file made
from a template carries one line naming its template and none of the
template's comments (POS.2030, intent 7.12; SOL.0970, solution design
0.72). The shape of a file against its template is read at two
depths, by the light check at a save for what the save added and by
the project check at a release for the whole, the artefacts of the
chain included. A file made before may keep its comment, no check
reports it, and the owner of a project may have it replaced by the
line. Nothing of it is built. The build, next: the templates with the
line; the commands that make a file, which delete the comments and
keep the line; the Lens of the light, project, brd and user-stories
checks; the three comparisons of a comment out of
`scripts/forge-check.py`; the step of `scripts/forge-migrate.py`; the
fixture and the tests. FND.4830 closes with the build. Said by the
principal that day and standing in no position: a template is never
deleted, at most marked as no longer valid. The script as a part of a
check is set aside in THR.0530. Seen in the session of that day, one
session and no test: nothing of `.claude/reference/` was loaded into
the context by itself.

2026-11-17, later that day: the build is done on the branch, the
tests green, 260 passed. Built: the templates carry the line `<!--
Shape: templates/<name>.md -->` above their comment, the thread's at
its end, the two of a research among them; the rule for whatever
makes a file stands once, in CLAUDE.md, Templates, and `/forge`,
`/recipe` and `/work` cite it; the light check has a point for what a
save added and the project check one for the whole of a file against
its template, `check-brd` and `check-user-stories` leaving the shape
to it; the three comparisons of a comment are out of
`scripts/forge-check.py`; `scripts/forge-migrate.py --comments`
replaces a skeleton's comment by the line, dry without `--apply`,
described in `/migrate`; the fixture's files carry the line and
`tests/test_forge_migrate_comments.py` tests the step (SOL.0970,
solution design 0.73). FND.4830 is closed: the comment of
`templates/history.md` cites the thread skill. Where the build left
the plan: one test went with the helper only the comparisons used;
`/thread`, `/ingest`, `/research` and `/new-project` were not
changed, saying only "from the template"; the principal's word of
that day, final: closed threads are left as they are, as every
immutable file is, and no research that exists is touched. Not
verified: no check by a model has run on the new Lens, no file has
been made the new way, and whether the second engine of a research
copies the line. Waiting: the migration of the principal's own
projects, each on `main` on his word; a dry run on this project
would change 82 files and leaves six recipes whose genre the file
does not tell, ba-intro, ceo-pitch, contributing, cto-pitch,
executive-pitch and forge-evolution, for him to judge.

2026-11-17, the afternoon: step 1 is walked whole and nothing of it
is left put off; CLAUDE.md stands at 594 lines, 674 that morning,
920 the morning before; the tests green, 260 passed. Of the 46 pieces
put off on 2026-11-16, 23 are done, 19 moved to step 4 and 4 to step
2, none of those decided, each standing where it will be worked
(`work/engine-map.xlsx`, the state of each row and five rows of the
log). The two decisions the pieces waited for, the principal's of
that day: a check reads a rule at the owner its Lens names, and when
a rule leaves CLAUDE.md the Lens gets the new owner in the same
step, no new mechanism; the rules of isolation stay in CLAUDE.md,
the one text every isolated agent receives, so that no copy stands
in three contracts. Done by them: the comments' pieces (the bundles
to the ingest skill, two sentences on recipes and one on the
companion to the comments of their templates, the sentence on the
README and the release notes struck, the two steps of an output
shortened and not struck); two sentences held by a defect, the
script of the light check no longer raising the principal's own file
in `published/`; the table of prefixes word for word in
`.claude/reference/id-prefixes.md`, the archive of an old history in
the Lens of the light check, the language's exceptions at their
owners; the section Isolated reviewers cut to the rules of isolation,
one sentence on the three jobs and the paragraph on contracts. Found
on the way and mended: the documentation's planner did not read
`.claude/reference/`, since 2026-11-16; it does now, and the log of
the map names the pages to be read when the documentation is made
again on `main`. The two checks of that day, light and project, ran
before the afternoon's changes and conform; the project check read
the long files by their headings and fields, not whole, and found
that recipes name their inputs from two bases, the engine's root and
the project's, with no rule that fixes one. Not verified: no
reviewer has run since the contracts and the commands took sentences
from CLAUDE.md; how the map opens in Excel. Waiting: the principal's
word on a thread for what a render and a publish are, his of that
day, a render makes the content and sometimes the form, a publish
the form alone; and, before `main` takes the step, the cases in
which the forge went worse read again, the engine check, the merge
by his hand, the release with the documentation made again and
read, then the comments of his projects. The principal's thought of
that day, for step 4: an index of what is read on demand, each file
with the moment it is reached for, as a resource index has it, or
the same files kept as skills that are no commands, whose list the
harness keeps; his word: tried next, on one file, the table of
prefixes, as a step of its own saved apart from step 1.

2026-11-17, the evening, for the next session. Step 1 is saved
(engine 29d0159, project d64a9dd). The principal's order of work,
his word: first the rules loaded with a kind of file are gone
through and the templates mended again by them; `main` takes nothing
before that; then the trial of a skill that is no command. Found
that day and standing in no artefact: the project's own note
`research/2026-10-03-anthropic-guidance-for-claude-code-and-where-the-forge-departs.md`,
which the research index names for exactly this thread, was not
opened in two days of the work. By it, verified on the documentation
of 2026-10-03: a file of `.claude/rules/` with `paths` loads
whenever a matching file is read or written, whatever command runs,
which is the mechanism for the principal's concern of that morning,
that Claude writes into a file made from a template without holding
its shape; the note's caveat is that the mechanism is untried in
projects that are repositories of their own outside the engine's
git. The line `Shape:` and the two checks (POS.2030, SOL.0970) were
designed without it and are to be judged again beside it. By the
same note a skill with `user-invocable: false` is left to the model,
its description always listed within a budget of one per cent of the
context, the documentation naming skills as the place of
instructions that need not be in context all the time; and a loaded
skill is weaker late in a long session than the same rule in
CLAUDE.md. The note is six weeks old: it is checked against today's
documentation before it is built on, on the principal's word, since
that touches the network. The trial of the skill, designed and not
done: `.claude/reference/id-prefixes.md` becomes
`.claude/skills/id-prefixes/SKILL.md`, the table word for word under
a header with a description that says when it is reached for (an ID
whose prefix is not at hand, a new ID, a new prefix) and
`user-invocable: false`; six readers repointed, CLAUDE.md ID scheme,
`templates/intent.md`, `/new-artefact` twice, the engine check and
the project check; the engine check's exception of the reviewers'
contracts, in its comparison of the skills with the table of
commands, widened to every skill that is no command; saved as one
commit; judged in a new session by three questions that do not name
the file, what a rarely used prefix means, a new item with an ID,
which prefixes a BRD may carry: it holds where the skill is loaded
before the answer each time. Claude's proposal, not judged: a rule
with `paths` over the engine's own operating layer (`.claude/**`,
`CLAUDE.md`, `templates/**`, the hooks) that names the note, as the
first trial of that mechanism, where the caveat does not apply.

2026-11-17, a later session: the two matters left for it are tried
and both dropped, the principal's decisions. The note of 2026-10-03
was first checked against the documentation of Claude Code as it
stands that day, by an agent reading the web; the page on memory was
read whole, the pages on skills, subagents and hooks through a
summary or by search, not word for word. A rule with `paths` loads
when Read, Write or Edit touches a matching file, or `cat` or `head`
on one file; Glob, Grep and a write by a script are not named; its
patterns run from the directory that holds `.claude`; a compaction
summarises it away and it loads again at the next touch, where a
rule without `paths` and the root CLAUDE.md are put back from disk;
of a repository nested and ignored nothing is said.
`user-invocable: false` stands as the note has it; the list of
descriptions has a budget of one per cent of the context and drops
the descriptions of the least used skills first, the names staying.
The note's sentence that a loaded skill is weaker late in a session
was not found. Tried, one run each in a new session, with a rule
over `projects/*/threads/*.md` carrying a made-up word: on a Read of
a thread of this project the rule loaded, so the note's caveat on a
repository of its own falls for reading; on a Write of a new file
and on an Edit with no read before it the rule loaded only after the
write. A hook was looked at as the way to be in time: by the
documentation, what a hook before a tool adds to the context arrives
with the tool's result, after the write, and only a deny acts before
it; a deny the first time and a pass the second is no documented
pattern and needs a state of its own, which is wrong after a
compaction. Decided: no rule with `paths` and no hook is built for
the shape of a file; the line `Shape:` and the two checks (POS.2030,
SOL.0970), judged beside the mechanism, stand as built. Left as a
candidate for step 4: a rule with `paths` for what Claude is to know
when he reads a file. Not tried: a rule in an isolated agent, a rule
after a compaction. The trial of a skill that is no command was not
done. Measured first, today's arrangement, the file in
`.claude/reference/` and the sentence of CLAUDE.md that says when it
is reached for, answered the three questions of the trial's design
in three new sessions, the file found unasked and each answer right:
what SCR means, which prefixes a BRD may carry, the ID of a first
fact of this intent. A skill has nothing to better there, and its
description can fall out of the list where the sentence of CLAUDE.md
cannot. `.claude/reference/` stays as it is and no reader is
repointed; the sentences of CLAUDE.md that name its files are the
index of what is read on demand the principal thought of for step 4.
The files of the trials are deleted. Standing: `.claude/reference/`
is worked into the intent and the solution design when a phase of
the slimming is done. Next, before `main` takes the step: what the
afternoon's paragraph lists.

2026-11-17, the same session, before `main`: the cases in which the
forge went worse are read again and counted the same way, now as a
work product, `work/conduct-measure.md` with its specification, one
table to which every later measurement adds rows; on Fable 5.2 the
share of modify and reject among the principal's verdicts is 33 %
before step 1, 19 % while it was done and 11 % after it was saved,
the last from 18 verdicts, and the share of strong signs did not
fall; the limits stand in the file. The engine check filed three low
findings, all of the day's own work, and all three are resolved
(FND.4860 to FND.4880), the tests green, 260 passed. The old branch
`cut-forge-project` is deleted by the principal's hand. The state of
`main` before the merge is tagged `v7-before-slimming` on both
repositories, on his word.

2026-11-17, the same session, the release: `main` took step 1. The
branch was merged into `main` by hand in both repositories, with no
conflict. Two tests of the record script failed on `main` after the
change of branch, the fixture written out with the line breaks of
the machine; both now read the line break the file carries, 260
passed. The documentation was made again in another session, 108
pages, two of them new, and its check filed 25 findings, walked
there: the intent 7.13 and the solution design 0.74 carry what was
resolved, three findings are parked by decision (DEC.0530 to
DEC.0550). The README and the release notes are rendered again, the
notes with thirteen new sections, 7.1 to 7.13. Released as 7.13 and
pushed; the state render first landed in the engine's repository by
Claude's mistake and was moved to the project in a save of its own.
The announcement of the release, the principal's story of the worse
conduct after the change of the model and of the plan, is agreed
and waits for the release on GitHub. Next by the plan of the brief:
step 2, the cut in two. Open: the comments of the templates in the
principal's own projects, each on his word; the next measurement of
conduct after more sessions on the new version.

2026-11-28: the thread is taken up again after the release of 7.13,
the intent meanwhile at 7.22. Standing rule of work on this thread,
the principal's word of that day: the map (`work/engine-map.xlsx`) is
the fixed point everything of the cut is derived from. Whenever this
thread is worked, the map is brought to the engine's present state
first, through `/work engine-map`, and the principal sees to it
himself; no check and no script guards it. Found that day: the map
describes CLAUDE.md as it stood on 2026-11-15, 920 lines, with a log
of what was done to it, while CLAUDE.md stands at 601 lines; the
sentences written into it during step 1 and since have no row of
their own, the skill `github`, the scripts `forge-github.py` and
`forge-ci.py` and the three files of `.claude/reference/` have none,
and the principal's verdict stands beside no row. How an update is
made stands in the specification (0.7, its section Making). The first
update was made the same day by those steps: the map stands at
CLAUDE.md of commit 6349394, 336 rows, each of the 553 content lines
of its 601 in exactly one row. The old division held without a fault,
all 79 pieces that left are gone and all 136 that stand stand; seven
sentences born during step 1 and since have rows of their own (324 to
330), six mechanisms too (331 to 336), and five pieces changed after
step 1 was saved, seven lines in all. Not verified: the descriptions
of the mechanisms that changed since 2026-11-15, and how the summary
computes in Excel. The two scripts of the update lie in the engine's
working folder, outside git. Next: step 2 of the plan, from the map.

2026-11-28, later the same day: the division of CLAUDE.md is judged.
The principal went through the map section by section in a
walkthrough and his verdict stands beside all 143 standing pieces;
nine changed their layer, and the 553 lines now part as 421 of the AI
engine, 87 of the framework, 27 to be parted (piece 123, the tree of
a project), 10 of the framework definition and 8 of the repository.
What was decided beyond the map stands in the brief (0.7, The
boundary): the mechanism of review in the AI engine in all three
kinds, the step of consent in the AI engine, which artefacts there
are the framework's. Roles and prime directive 2 stay the framework's
by his word of 2026-11-15. On the way Claude proposed to move eight
pieces against that word without having read the map's column of
impact, where it stands with its reason; they were judged again once
it was read, and a sentence on reading that column before a row is
put to the principal is proposed for the map's specification. The
principal's idea of that day, not decided, a variant for step 4:
whether the forge must be parted at all, or CLAUDE.md be put
together for a session by a script from the modules a project names,
short for a simple project. Verified that day on the documentation
of Claude Code: a CLAUDE.md of a subdirectory loads once a file
there is read or written; an included file loads with the file that
includes it; the root CLAUDE.md is read again from disk after a
compaction; no hook changes which instruction files load; whether
the hook of a session's start runs before CLAUDE.md is loaded is not
said. Claude's view, his own: the script is not to be built, since
the one file on disk is seen by every session and every isolated
agent, and the idea is the second of the ways scored
(`work/ways-scoring.md`), which the project's own CLAUDE.md can
carry by including the files of its kind; it parts nothing that the
map does not part already. By the map, of the 267 lines that are to
stay always loaded 186 are the AI engine's: a project of the forge
would save nothing, both layers being needed, a project of another
kind about eighty lines; and 81 of the 267 need not hold in every
message. Open now: the layers of the mechanisms, which the principal
has not judged, among them whether the contracts of the critic and
the challenger name the chain; the cut of piece 123; the wording of
the AI engine's sentences that lean on the framework's, Roles and
the word principal. Next: step 2 itself, first the trial whether an
isolated agent sees an included file, then the cut on a branch.

2026-11-30: a source on the optimisation of CLAUDE.md is registered,
`sources/generated-claude-md-commands.md`, an article with figures
from public CLAUDE.md files, and its thoughts are to be worked in
this thread, the principal's word of that day. Three questions he
named first: whether CLAUDE.md is to become AGENTS.md; an include by
`@` against a path written as text; what of CLAUDE.md can leave for
a hook. What follows is Claude's view, his own, not judged; the
documentation of Claude Code was not read for it, and what is called
verified is what the paragraphs above verified. On AGENTS.md: not
now. The article advises it to teams whose people use several agents,
while the rules of CLAUDE.md lean on skills, isolated agents and
hooks, which another agent would read and not have, so that the wall
before git would not hold and no reviewer would exist; nearly every
skill, check and page cites "CLAUDE.md" with a section, and it is
the one text every isolated agent receives. The question has its
place at step 2, as whether a standalone AI engine is for Claude Code
alone. Not verified: the article's sentence that Claude Code reads
AGENTS.md where no CLAUDE.md exists, and whether an isolated agent
would receive it. On the include: the forge already does what the
article advises, read as a path written as text, opened when needed,
against an import, loaded always; Claude is not sure of that reading
of the article's words. The files of `.claude/reference/` are named
as text since 2026-11-16 and were found unasked in three sessions; an
included file loads with the file that includes it (verified
2026-11-28). For step 2: `@` only for what must hold in every
message, a path as text for the rest. The article's line of 200
lines, for orientation only, the measure being conduct: by the map
267 lines are to stay always loaded and 81 of them need not hold in
every message. On hooks: four rules can be held by a program, as a
deny before the write, the one thing that acts in time (2026-11-17):
the histories and `decisions.md` written by `forge-record.py` alone,
a deny of Edit and Write on them; the ledger written by nobody, the
same on `ledger.md`; the immutable documents, a deny of a change to a
file that exists in reviews, challenges, research, the sources and
the closed threads, the birth of a file allowed, with the exceptions
of an index and of the renumbering at a clash; a render never edited
by hand, the weakest, since `/render` writes there itself. The rules
of judgement cannot go: consent before a step, propose never decide,
the language, plain speech. The gain is reliability and not lines,
the sentence with its reason staying in CLAUDE.md; CLAUDE.md says
today that immutability is a process rule and not a mechanism, so a
hook there is a change of the intent; the matter overlaps the gate in
front of the tools (THR.0400). Not verified: whether a hook holds for
the writes of an isolated agent. Further thoughts of the article
worth working: a rule that names a path or a command that does not
exist is stale and can be found by a test of `tests/`; a sentence of
why beside every rule, which the forge keeps in the positions of the
intent, the parked findings FND.3690 to FND.3800 being that debt; a
rule switched off on trial after a new model, which leans on the
measure of conduct (`work/conduct-measure.md`) and on the test of
behaviour (THR.0600). Open now: the principal's verdict on each
point, and the three unverified sentences checked on today's
documentation, on his word, since that touches the network.

2026-12-04: a fourth file of `.claude/reference/` is read on demand,
and the first that no sentence of CLAUDE.md names: the index of the
scripts, `.claude/reference/scripts.md`, made from the scripts'
headers, which the per-prompt hook tells Claude to read once in a
conversation before anything else (POS.2100, SOL.1050; the course and
the trials stand in THR.0990). The listing imported into CLAUDE.md was
weighed there and set aside by this thread's measure: it would load
into every session and every reviewer's run. The hand-kept list of
scripts left the layout of the engine's root for a pointer to the
index, fifty lines of that file replaced by seven; CLAUDE.md is
unchanged. For the
measure of conduct: in fresh contexts the page was read first and the
script used, the counts small; whether a page once read is acted on
late in a long session, and whether the hook's sentence is followed
there at all, is watched in use, the principal seeing it at the start
of a session and after a compaction. The second research note of that
day
(`research/2026-12-04-a-listing-of-scripts-standing-in-the-context-of-claude-code.md`)
answers on the vendor's documentation two of the questions this thread
left unverified, how an import and a hook at the start of a session
load and what survives a compaction. Not done: the map
(`work/engine-map.xlsx`) has no row for the lister and the page.
Where the thread stands is unchanged: the principal's verdict on the
points of 2026-11-30, then step 2 of the plan.

2026-12-04, a later session: an external review of CLAUDE.md by
another model is registered in the growing bundle,
`sources/engine-split/gemini-claude-md-review.md`, its role inferred:
six findings by weight and a warning on the citations of sections.
The principal's word of that day: it is not walked; the source is
cited here with Claude's view of it. What follows is that view, his
own, not judged. Read against the disk that day, the review's line
numbers hold at 606 lines and most findings point at real places; it
does not know this thread's history, step 1 or the decisions of
2026-11-17, and it names no kind of place the brief
`00-brief-engine-split.md` does not have. It is wrong in three ways.
Of findings 3, 4 and 5 it says that a skill already owns the rule and
CLAUDE.md repeats it, where the skills ingest, render, publish,
release and new-reviewer cite CLAUDE.md as the owner: a move there is
the choice of a new owner with its citations repointed, not the
strike of a copy. It counts about 60 citations of a section of
CLAUDE.md, where a search finds about 170: 108 in `.claude`, 25 in
the scripts, 36 in the templates, 3 in the tests. Among its targets
it names `projects/forge/CLAUDE.md`, a file that does not exist and,
by what was verified on 2026-11-28, would not load when `scripts/`
is worked. Finding by finding: 1, the trees of a project and of a
library, holds and is the largest single block, 94 lines of the 122
of Repository layout; 2, rules of conduct said several times, holds
as an observation, but the repetition by the hook is the design
(POS.1170) and this is where a cut risks most, to be done only beside
the measure of conduct (`work/conduct-measure.md`), the sentence on
how the hook is wired (lines 109 to 113) being its one low-risk
piece; 3, Document chain, holds for details only, the public folders
of `docs/`, the outline of the documentation and the fields of an
index, the rules staying; 4, Portability and The system's own
project, about 29 lines that hold only while the engine is worked,
are the candidate for the rule with `paths` left on 2026-11-17, while
the preconditions of the commands stay, one owner cited by the skills
of those commands; 5, the paragraph on contracts and a Lens stands in
CLAUDE.md alone and is read by the isolated agent itself, so only its
half on how a reviewer is authored could leave; 6, exceptions and
dense sentences, belongs to the wording of what stays and is not done
without the measure. All six are work of step 4, where the plan has
step 2 next: the order of the steps is the principal's to judge.
Found the same day on the tree, before the review arrived: only the
root of the engine left CLAUDE.md on 2026-11-16; the trees of a
project and of a library were put to step 4 by an assumption of
Claude's (ASM.0270 of the map's specification), by its own record
against the map's rule, and by Claude's reading of the records the
doubt it names, that the notes stand in no other place, was weighed
against a strike, before the move word for word into a file read on
demand existed; no record was found of the trees judged again by that
way. Decided by the principal the same day, on Claude's
recommendation: the two trees leave CLAUDE.md first, then the rules
that hold only while the engine is developed. The trees, rows 123 to
129 of the map, 94 lines, move word for word into a new file read on
demand, `.claude/reference/project-layout.md`, the row on a project's
own CLAUDE.md and `/export` (128) with them; the section Repository
layout keeps its heading, one sentence naming the two files with the
moment each is reached for, and the entries of the root that carry a
rule. The map records the rows as moved, as it did the root's, with a
row for the new file, one for the new sentence and one of the log, in
the same step as the move; the parting of row 123 between the layers
stays open and passes to the new file; ASM.0270 leaves the map's
specification with a record. The readers to repoint: the project
check in three places, whose Lens must name the new file since the
tree no longer reaches it in CLAUDE.md, the release skill, the genres
readme and release-notes, two messages of `scripts/forge-check.py`,
the opening of `.claude/reference/repository-layout.md`, three places
of the solution design and seven pages of the documentation map; six
recipes take CLAUDE.md whole, the contributing recipe reading the
names of the chain's files from it. Nothing of the move is done. The
map was found current: it was brought to CLAUDE.md of commit 435793f
earlier the same day (its log, row 25), CLAUDE.md has not changed
since, and it lacks only rows for `scripts/forge-scripts.py` and
`.claude/reference/scripts.md`; four templates of definitions are
named by no row of a mechanism, not looked into. The rules of
development are analysed and not decided: 33 lines, Portability, The
system's own project and the entries SECURITY.md and
CODE_OF_CONDUCT.md; of four carriers weighed Claude recommends an
import from the developer's `CLAUDE.local.md`, the rules staying
always loaded for whoever develops the engine and costing no one
else anything, against a rule with `paths`, the forge project's own
CLAUDE.md and a file read on demand; it needs a trial that such an
import is expanded, returns after a compaction and reaches an
isolated agent, which step 2 of the plan needs as well, and a
position in the intent first. Not verified: why the paragraph on
contracts stayed on 2026-11-17; whether the light check reads the
tree in other words. Open now: the move of the trees, on a branch;
the principal's word on the carrier of the rules of development; his
verdict on the points of 2026-11-30; step 2 of the plan.

2026-12-04, the same session, the move: the trees of a project and of
a library are out of CLAUDE.md, on the branch `project-layout` of the
engine and of this project; `main` is untouched. CLAUDE.md went from
606 lines to 514, 466 of them content. The 94 lines stand in
`.claude/reference/project-layout.md`, read on demand, and the section
Repository layout keeps its heading, one sentence naming the two files
with the moment each is reached for, and the entries of the root that
carry a rule (engine commit 6a5237b). Repointed with it: the project
check in three places, which reads the file first, the release skill,
the genres readme and release-notes, two messages of
`scripts/forge-check.py` and the layout of the root. Four comments of
the tree cited a section of CLAUDE.md by its bare name and now name
CLAUDE.md first, as the layout of the root does since its own move:
the one change of wording the move brought (commit b80e7db). The tests
passed, 366 on the machine, and CI passed at both commits, four jobs
each. The map is brought to it through `/work engine-map` (its log,
row 26; the specification 0.9): rows 123 to 129 are moved; the
sentence on the root is changed (326); the new sentence has a row
(339) and the file one (340), to which the parting of row 123 between
the layers passed, still open; the index of the scripts and its lister
have their rows (341, 342); the four templates of definitions are
covered by row 231; ASM.0270 has left the specification with its
record. The new rows carry no verdict of the principal. Not done,
before `main`: a trial that the file is reached for without a prompt,
three questions in fresh sessions, and one run of the project check,
which has not run since the move; the solution design, which names the
layout in CLAUDE.md in three places, and the intent brought to it; the
seven pages of the documentation map that take `CLAUDE.md#Repository
layout`; the recipes that take CLAUDE.md whole, the contributing
recipe looked at for the names of the chain's files; then the merge,
by the principal's hand. Open now: that trial and what stands before
`main`; the principal's word on the carrier of the rules of
development; his verdict on the points of 2026-11-30; step 2 of the
plan.

2026-12-04, the same session, the trial and the design: the file is
reached for without a prompt, in three runs of three. Three isolated
agents on Opus, each in a fresh context with one question that did not
name the file (what `renders/state.md` is and what writes it; where a
file made by hand may lie; what a library consists of), opened
`.claude/reference/project-layout.md` first and answered right, by
their own reports and the count of their tool uses, two, two and one;
no transcript was read. Three runs, fresh contexts, isolated agents:
it says nothing of late in a long session or of a session after a
compaction. The project check ran once on the branch, on Opus where
its agent file names the session model: one finding, low, apart from
the move, three paths of the solution design with a space inside them
(FND.5350), nothing on Structure; its report does not show whether the
agent opened the new file. The solution design is 0.93: SOL.0640,
SOL.0670 and SOL.0720 name `.claude/reference/project-layout.md` where
they named Repository layout of CLAUDE.md, SOL.0720 the table of
prefixes for the THR row, and the finding is mended in SOL.0330 and
SOL.0930 and closed (project commit cd3df63, the light check
conforming before it). The intent names the layout of a project
nowhere and does not change. The map carries it through `/work
engine-map` (its log, row 27; the specification stays 0.9): what was
measured, with its limits, at the row of the sentence (339), the run
of the check at the row of the file (340), and the origin of the rows
of the five files read on demand and of the sentences that point at
them brought to the design as it stands, each naming the items that
name its file by path; the two rows of the root's layout (326, 335)
named SOL.0640 and SOL.0950 where the design names the file in
SOL.1050, and are mended; CLAUDE.md has not changed since row 26. Not
done, before `main`: the seven pages of the documentation map that
take `CLAUDE.md#Repository layout`; the recipes that take CLAUDE.md
whole, the contributing recipe looked at for the names of the chain's
files; then the merge, by the principal's hand. Open now: what stands
before `main`; the principal's word on the carrier of the rules of
development; his verdict on the points of 2026-11-30; step 2 of the
plan.

2026-12-04, the same session, the recipes and the documentation: every
recipe of every project on the machine was read for what it takes
from CLAUDE.md. Eight take CLAUDE.md among their inputs, six of this
project and two of another; one asked it for what moved, the names of
the files of the chain: `recipes/contributing.md` is 0.14 and reads
them in `.claude/reference/project-layout.md`. No other recipe asks
for the tree of a project or of a library; the two genres were
repointed with the move. The documentation was read and not run:
`/document` runs on `main` only, so the pages follow the merge and
cannot come before it, against what the paragraph above says. Nothing
in the run fails: the section Repository layout still stands, so the
input `CLAUDE.md#Repository layout` of seven entries of the map
resolves, its content has changed and the script marks the seven pages
to be regenerated. Four of them take from that section what is no
longer there, the tree of a project or of a library:
`docs/reference/repository-layout.md`, which mirrors it whole,
`docs/reference/history-companion.md`,
`docs/use/share-material-through-a-library.md` and
`docs/about/projects-and-the-engine.md`. They come out whole only if
the planner names the new file among their inputs, which its
definition tells it to and which it did for the layout of the root in
November; if it does not, the writer writes the page thinner and says
so in its report, and `docs-check.py` does not see it. To look at, at
the first run on `main`: the inputs of those four entries in the new
map, before the writers are launched. Not done: the merge, by the
principal's hand, and after it the documentation run. Open now: the
merge; the principal's word on the carrier of the rules of
development; his verdict on the points of 2026-11-30; step 2 of the
plan.

2026-12-04, the same session, the merge and the carrier: the three
checks of a release ran on the branch before the merge, light
conforming, engine five findings and project one, all six settled
(FND.5360 to FND.5410; the solution design 0.94, the intent 7.30);
the reports carried the machine's paths, which opened THR.1000. The
principal merged both branches into `main` by fast-forward, the
project first (89b9323), then the engine (e225857), CI passing on all
four jobs; step A stands on `main`. The documentation run is put off
by the principal's word until after step B, so that it runs once;
until then the pages on the layout of a project stay a step behind.
At that run, before the writers are launched, the inputs of the four
entries named above are looked at in the new map. Step B is to run on
a branch of its own from `main`. The carrier of the rules of
development, as Claude proposes it after the principal's remark that
anyone who sends a pull request develops the forge, not he alone: the
rules in a public file of the engine, such as
`.claude/reference/development.md`; the line that imports it written
into each developer's own `CLAUDE.local.md` by `/setup` on his yes,
offered also where a clone of `projects/forge` stands beside the
engine; CONTRIBUTING saying it in one sentence; a contributor without
the line still held by CI and by the check `engine`, which would read
the file from disk. Against: a CLAUDE.md of the forge's own project,
which Claude, unverified, understands to load only when files beneath
it are read. To verify at the vendor and by a trial on Opus before
anything is written: that the import is expanded, returns after a
compaction and what an isolated agent sees of it. Not decided: the
principal's verdict on this carrier. Open now: that verdict; step B;
the documentation run after it; his verdict on the points of
2026-11-30; step 2 of the plan.

2026-12-05: the documentation run did not wait for step B: it came
with the release of 7.30 on 2026-12-04, 66 pages regenerated. The
inputs of the four entries were looked at in the map after the run,
not before the writers: all four name
`.claude/reference/project-layout.md`. The four pages were read for
what they take from the layout of a project,
`docs/about/projects-and-the-engine.md` in the parts that name it:
none is thinner for the move. Two things were found beside it and are
settled or set aside elsewhere: `docs/reference/repository-layout.md`
lost three paths of the comments without its writer saying so
(THR.1020), and `docs/about/projects-and-the-engine.md` says that a
library's repository is at its creation the project file alone, which
was the reason of POS.1590 and is gone from it since the intent 7.31;
the page follows at the next run. Open now: the principal's verdict
on the carrier; step B; the documentation run after it; his verdict
on the points of 2026-11-30; step 2 of the plan.

2026-12-05, the same day, the cut: the principal turned step 2 of the
plan. CLAUDE.md is cut into three parts, AI engine, framework and
development, inside the one file and with no import for now, so that
a script can later take the AI engine out into a repository of its
own; development may later be loaded on choice at the start of a
session; regrouping the file by part is a later step on a branch,
measured by `work/conduct-measure.md`, the numbers of the directives
kept. Decided by him in the conversation and standing nowhere else
yet: a part is marked by a hidden comment on a line of its own from
the first column, directly above its unit and holding until the next
mark, `<!-- RUL.0420 | framework -->`, with the items of the intent
the unit comes from as a third field where it has them; the prefix
RUL, a rule, one unit of the operating layer that can be cited alone,
numbered by the ID scheme; a rule of CLAUDE.md is cited by its name
and its ID, the section's name dropping. These belong into the intent
as a position, into `.claude/reference/id-prefixes.md` as a row and
into CLAUDE.md, ID scheme, as a sentence, in a round of `/forge
intent`. What was tried: one headless run on Opus
(`tmp/comment-trial/`) saw a comment stripped when it stood on a line
of its own from the first column, above a paragraph, between the
items of a list and over several lines, and not stripped when
indented in an item, at the end of a line, inside a sentence or in a
code block; not tried are a mark directly under a heading, a mark
between a paragraph and the first item of a list, the legend at the
head, an import, a subagent and a compaction. What was researched:
`research/2026-12-05-vendor-guidance-on-the-form-of-standing-instructions.md`,
by which reasons are cut last, emphasis first, a "never" is taken as
absolute and what may not fail belongs in a hook. What was made, all
in `tmp/split/` and so on this machine only, `tmp/` not being in git:
`CLAUDE.draft.md`, the file cut into 116 units with the words kept
(85 of the AI engine, 23 of the framework, 8 of development; 4648
words against 4617, 528 lines against 514), its notes, and
`CLAUDE.concise.draft.md`, the same with the provenance moved into
the marks and the units of several rules laid out as sub-items (4599
words, 552 lines); `words.py` compares them word by word. An isolated
reader at the effort `xhigh` compared the concise draft with CLAUDE.md
for meaning: 14 findings, three that could mislead, none a rule lost
whole (`CLAUDE.concise.verify.md`); four were settled with the
principal and the rest handed over to Claude, whose settling stands
at the end of that file and is not judged; the fixed drafts were not
read again. What the trial showed, Claude's reading: laying the rules
out as points does not shorten the file, since the reasons and the
guards stay; the lines to win are what serves one command and can
move to its skill, which is step 4. The engine map stands at b80e7db,
CLAUDE.md unchanged since; the mechanism files changed since are not
compared with their rows and rows 339 to 342 have no verdict. Opened
beside it: THR.1030, on the tools of a research agent. Open now: the
principal's judgement of the eight units marked development, of the
name `Honest opinion`, of the sub-headings in Document chain, of the
tree as a list and of which draft becomes CLAUDE.md; the three
positions of a mark not tried, on the real file on a branch; RUL into
the intent, the table of prefixes and the ID scheme; step 2 of the
brief `00-brief-engine-split.md` reworded; the change of about two
hundred citations to a name with an ID and a test that every cited
RUL exists; and from before, his verdict on the carrier, step B and
the points of 2026-11-30.

2026-12-05, a later session, the plan of finishing: the principal
found the thread tangled, three steps of the plan left and more added
with every session, and had it sorted. What he wants of CLAUDE.md, his
word of that day: structure, wording and shortening, what can leave
moved elsewhere, and the cut into three parts. The plan he accepted,
on one branch with one merge and one release: first the move, by the
targets the map carries; second the wording of what stays, one draft
by Claude, one isolated reader for the meaning, his verdict section by
section, a section left as it stands where the difference does not
convince, and no second round; third the three parts, by a mark that
carries the part alone and stands only where the part changes; fourth
the landing on `main`, the tests, the three checks, the trial by
questions in fresh sessions, the merge by his hand, the documentation
and the release, the intent and the solution design brought to it in
one round, and this thread closed. Shortening comes from the move and
not from the wording: the concise draft of that morning came out
longer than the file. Put off by that plan: the prefix RUL with the
change of the citations to a name and an ID, decided that morning,
until something needs to cite one rule alone, Claude's view being that
a mark stripped before loading leaves the model no ID to find and
that 116 marks serve the ID where the part changes in 32 places; the
concise draft; and, outside this thread and in no thread of their own
yet, the hooks for what may not fail, the rules loaded with a kind of
file and AGENTS.md. The export of the AI engine stays in the brief
`00-brief-engine-split.md`, whose step 2 still carries the old wording,
and this thread does not wait for it. The carrier of the rules of
development and step B are settled by the plan: they move to a file
read on demand, `.claude/reference/development.md`, an import from the
developer's own file being left for later. The principal's word on the
way of work, against Claude's proposal of that session to run a
selection of his own beside the map and to bring the map up only at
the end: the map is held to; what is to happen stands in it, he judges
it there, and it is brought up with every step. The map's targets
were stale, fifteen pieces aiming at a rule loaded with a kind of
file, dropped on 2026-11-17, and ten at hooks that do not exist; they
were brought to what holds through `/work engine-map` (its log, row
28; the specification 0.10, which gained the carrier a file read on
demand and the layer development). By the map now, of the 466 content
lines of CLAUDE.md 391 stay, 302 of the AI engine, 87 of the framework
and 2 of development, and 75 leave in fourteen pieces: 33 to the new
`.claude/reference/development.md` (Portability, The system's own
project but for its last sentence, the entries SECURITY.md and
CODE_OF_CONDUCT.md, the public folders of `docs/`), 21 to a new
`.claude/reference/document-kinds.md` (the table of kinds and the
files without a kind), 9 to the skill `new-reviewer`, 7 to the skill
`save` (the step of a conflict) and 5 struck (how the per-prompt hook
is wired). Forty-one pieces whose target lay outside CLAUDE.md stay:
the guards that must hold without exception, the rules of isolation,
and short pieces inside sentences the checks, the templates or `/man`
cite, whose wording is the second step's. The principal's verdict on
these targets is one accept of the whole proposal in the conversation,
not row by row, and the map says so at each row. The drafts of
`tmp/split/` are material and none of them becomes CLAUDE.md as it
stands. Not verified: what of piece 193 the skill `new-reviewer`
already says; why the paragraph on contracts (195) stayed on
2026-11-17; how the summary of the map computes in Excel. The step of
a conflict moves at a risk named in the map: it holds at a merge by
hand too, when the skill `save` is not read, so the hook before git
and the messages of the scripts must name the skill's path. Open now:
the move, on a branch `claude-md`, row by row of the map; step 2 of
the brief reworded; the principal's verdict on rows 339 to 342.

2026-12-05, the same session, the move done: step 1 of the plan of
finishing is done on the branch `claude-md` of the engine and of this
project, in five batches, each one commit in both repositories with
the map brought up in the same step (rows 29 to 33 of its log): the
sentence on the per-prompt hook struck (39); the step of a conflict
in the save skill, a pointer left and the scripts naming the skill's
path (141, 142, 145); the paths struck from the sentence on personas,
lenses and checks, whose rule stays, against the target of the
morning (193); the table of the document kinds in a new
`.claude/reference/document-kinds.md` (61, 65); what holds only while
the forge is developed in a new `.claude/reference/development.md`
(105, 115, 146, 147, 148, 211, 212). CLAUDE.md has 453 lines, 408 of
content, 514 and 466 before. The tests passed after every batch
(366), CI on the branch after every push, and the light check of the
project at the end conforms. Not verified: whether the new files are
reached for without a prompt, which nobody measured; the pages of the
documentation that read the changed sections; the intent and the
solution design, which still describe the sections as they were. The
served page `docs/videos/index.html` carries the old copy of the
skeleton's comment until `md2video` writes it anew. Open now: step 2,
the wording of what stays; step 2 of the brief reworded; the
principal's verdict on rows 339 to 342 of the map and on the rows of
the two new files (345, 347).

2026-12-05, the same session, step 2 proposed and not yet judged by
the principal: Claude writes one draft of the whole file into
`tmp/claude-md/CLAUDE.draft.md`, CLAUDE.md untouched until the
verdicts; the draft splits long sentences, joins broken lines,
strikes what CLAUDE.md says twice and the telling of how a rule came
about, which is the history's; it changes no rule and keeps the
reasons, the names of the sections, the numbers of the prime
directives, the names of the working methods, the IDs and the paths,
which about 200 citations address. One isolated reader on Opus
compares the two versions section by section; the principal judges
section by section; the accepted sections are written at once, then
the tests, the map and the save. Claude recommends a high effort for
the step.

2026-12-05, a later session, step 2 done: the wording of what stays
is written into CLAUDE.md on the branch `claude-md`, not saved yet.
Claude wrote one draft of the whole file
(`tmp/claude-md/CLAUDE.draft.md`), one isolated reader on Opus at the
effort `xhigh` compared it with CLAUDE.md for meaning
(`tmp/claude-md/CLAUDE.draft.verify.md`: nine findings, two that
could mislead), and the principal judged all fifteen sections in a
walkthrough and accepted each, five with a change against the draft.
Long sentences are split, broken lines joined and long paragraphs
parted by rule; no rule changed, and the names of the sections, the
numbers of the directives, the names of the methods, the IDs and the
paths stand. Struck as said elsewhere: the sentence on the layers
below the intent in What this workspace is, the second spelling of
the verdict line in Step by step, the bracket with POS.1980 in
Persistence, and "how many scripts there are is not a rule", against
the reader's first finding, since no count stands in CLAUDE.md and
the intent carries the sentence. Three sentences moved inside their
section. Taken back on the reader's findings: the two sentences on
the numbering of files and the colon at the resource indexes.
CLAUDE.md has 486 lines, 419 of content, 453 and 408 before: longer
by the blank lines between paragraphs, as the plan expected of
wording. The tests passed (366) and the map is brought to it through
`/work engine-map` (its log, the row of step 2). Left for a round on
the intent, the principal's word: the word "round" in the rule of
the header (POS.1570), which does not fit one version bump per round
(prime directive 9), and "what only the ledger knew" (POS.1610),
which tells the past. Not verified: how the new wording behaves late
in a long session, which `work/conduct-measure.md` measures; the
pages of the documentation that read the sections. Open now: the
save of this step; step 3, the three parts by a mark where the part
changes; step 2 of the brief reworded; the principal's verdict on
rows 339 to 342, 345 and 347 of the map; then the landing on `main`.

2026-12-05, a later session, step 3 done: the three parts are marked
in CLAUDE.md on the branch `claude-md`, not saved yet. Step 2 stands
saved (engine 7ee25d3, project f31d606). The mark is a hidden comment,
`<!-- part: AI engine -->`, `<!-- part: framework -->` or `<!-- part:
development -->`, on a line of its own from the first column, above
the text it opens and under the heading where it opens a section, and
only where the part changes: 22 marks. A legend under the title, a
hidden comment too, says what the marks are, that a heading goes with
every part that has text under it and that a sentence added to the
file goes under the mark of its part; it is the one owner of that rule
until the intent has a position. Where the part changed inside an item
of a list, where a mark cannot stand, the principal decided each place
in a walkthrough, on Claude's recommendation: the sentence on `??`
left Propose, never decide for a method of its own named `Honest
opinion`, its words unchanged; the sentence on source content entering
the intent and the boundary between chain and render stay where they
stand and pass from the framework to the AI engine (rows 83 and 94 of
the map), so that an item holds one part. A mark was first put above
a heading and moved under it: `scripts/docs_map.py` cuts a section
from its heading to the next, and a mark above a heading would fall at
the end of the section before. Tried twice on a copy of the file with
a made-up word in every mark (`tmp/comment-trial/marks/`, outside
git): one headless session on Opus without tools and one isolated
agent each time returned none of the 23 words and did return the plain
control word, so the marks and the legend are stripped before loading
in a session and in a subagent, under a heading, under the title and
between a paragraph and the first item of a list as well; not tried
are a compaction and late in a long session. By the map, of 420
content lines 328 are the AI engine's, 84 the framework's and 8
development's. CLAUDE.md has 521 lines on disk, 486 before, the loaded
text one line more. The tests passed (366). The map is brought to it
through `/work engine-map` (its log, the row of step 3; the
specification 0.11): marks and legend are no content, the mark in the
file and the layer in the map say the same and an update verifies it;
the row of the file as a whole (216) carries the trial and its limits.
Left for the round on the intent in step 4: a position on the marks,
whose ID the legend then names, and whether the position Propose,
never decide (POS.0860) is parted as the method was. Not verified: the
pages of the documentation that read the sections, and how a writer or
a renderer that reads CLAUDE.md from disk takes the marks. Open now:
the save of this step; step 2 of the brief reworded; the principal's
verdict on rows 339 to 342, 345 and 347 of the map; then the landing
on `main`.

2026-12-05, the same session, after the save: step 3 is saved (engine
38f8fc0, project 0b77c68), the light check conforming and CI passing
on the engine, four jobs. The principal judged the six rows of the map
that had no verdict (339 to 342, 345, 347) in a walkthrough and
accepted each as proposed; nothing is parted physically now, the layer
"to be parted" of two files read on demand being a note for the
export. For the file of development nothing is built: whether it is
reached for is watched in use, in a thread of its own (THR.1040). The
principal's word of that day on the measure: the size of CLAUDE.md is
said in characters that go into the context, tokens by estimate only,
and lines stay the addresses of the map; by that measure 57,917
characters on 2026-11-15 and 25,526 today, the marks and the legend
not loaded. His note of that day, not a decision: he may yet work on
what the AI engine and the framework are; 328 lines of the AI engine
are too many and the engine will have to be made lighter, so the
layers of the map stand as a sorting for now. The map carries the
verdicts and the characters through `/work engine-map` (the
specification 0.12). Open now: step 2 of the brief reworded; the
landing on `main`, with the files read on demand among the questions
of its trial.

2026-12-05, the same session, the brief brought to the plan: step 2 of
the plan of `00-brief-engine-split.md` (0.8) no longer cuts CLAUDE.md
in two with an include and says what was done, the parts marked in the
one file; what keeps the cut safe speaks of the trial of the marks,
and a point of What is known says that a comment at the first column
is not loaded, with what was not tried. The point on an included file
stays as the research said it. The round before is saved (project
d962b62), the light check conforming. Open now: the landing on `main`,
with the files read on demand among the questions of its trial.

2026-12-05, the same session, the landing begun: the order the
principal accepted is the tests, the round on the intent and the
solution design, the trial by questions in fresh sessions, the three
checks on the branch, the merge by his hand, the release, this thread
closed; the intent comes before the checks because the engine check
reads the core against it. The tests passed (366). The round on the
intent and the solution design is written, handed over to Claude and
accepted whole: the intent 7.33 holds what this thread decided in two
new positions, what is always loaded and what is read at its moment,
with the measure in characters (POS.2110), and the parts sorted where
they stand (POS.2120); Honest opinion is a position of its own
(POS.2130), parted from Propose, never decide (POS.0860); the header
(POS.1570) and the records (POS.1610) are reworded, the table of
document kinds (POS.1080) no longer placed in CLAUDE.md. The solution
design 0.96 has the files read on demand (SOL.1060) and the marks of
the parts (SOL.1070), the universal core (SOL.0010) and five citations
brought to them. Where this thread was cited for the pattern, the
intent and the solution design now cite POS.2110. CLAUDE.md follows in
three places: the legend names POS.2120, a header carries nothing that
changes with an operation, and the sentence of Ledger on the state a
document's body does not say. Read for the round were the places that
name CLAUDE.md, `.claude/reference` and this thread, not the two
documents whole. Open now: the tests after the change of CLAUDE.md,
the map brought to it, the save of both repositories; then the trial
by questions, the three checks, the merge, the release.

2026-12-06, the trial by questions: five isolated agents on Opus, each
in a fresh context with one question that named no file. All five
answered rightly; by their own reports three opened the file read on
demand, `id-prefixes.md` first and alone, `development.md` second,
after a page of the documentation, `document-kinds.md` third; two did
not, `commands.md` and `repository-layout.md`, because the question
could be answered a shorter way, from the skill and from
CONTRIBUTING.md, a fault of the questions that says nothing of the
files. The limits: one run a file, an isolated agent and no working
session, nothing of late in a long session or after a compaction, the
transcripts not read. The principal took the trial as done with these
limits. By the way it showed three files of the forge without a kind,
a thread of its own (THR.1050). The round on the intent is saved
(engine b3c4cda, project 57945bc), the map brought to it, the tests
passing (366), CI passing on the engine. Open now: the three checks on
the branch, the merge, the release.

2026-12-06, the three checks on the branch: light and project on the
project conform; engine found one thing, low, the header of
`scripts/forge-migrate.py` still saying a field "that changes with a
round" (FND.5480), mended in the same hour and closed, the tests
passing (366). Claude had seen the script in the round on the intent
and left it as telling the past; that held for its line on what only
the ledger knew, not for the line on today's shape of a project. Open
now: the merge into `main` by the principal's hand, in both
repositories; then the release and the closing of this thread.

2026-12-06, the landing and the close: the principal merged the
branch `claude-md` into `main` by fast-forward in both repositories
(project cae8372, engine e4c53d0), and the engine was released as
7.33 (engine 883a489, project 46df668): the tests passed (367), the
three checks of the release found two things, both mended and closed
(FND.5490, FND.5500), and the documentation was made again, 98 pages
rewritten and one new on the core and what is read on demand, its
run report filing six findings left for a round after the release.
What this thread decided stands in the intent 7.33, what is always
loaded and what is read at its moment with the measure in characters
(POS.2110), the parts sorted where they stand (POS.2120) and Honest
opinion (POS.2130), in the solution design 0.98 (SOL.1060, SOL.1070),
in the five files of `.claude/reference/` that CLAUDE.md names, and
in the map `work/engine-map.xlsx`. CLAUDE.md stands at 25,526
characters loaded, 57,917 on 2026-11-15. Watched elsewhere: whether
the file of development is reached for (THR.1040) and the files
without a kind (THR.1050); the export of the AI engine stays in the
brief `00-brief-engine-split.md`. Put off by the plan of finishing
and standing in no thread of their own: the prefix RUL, the hooks for
what may not fail, the rules loaded with a kind of file and AGENTS.md;
a thread is opened for any of them on the principal's word. The
thread is closed.

<!-- A thread (POS.1680), one file per thread in threads/; the header
is its state: what it concerns, where it came from, whether it is
open. The rules of a thread, its life and its closing:
`.claude/skills/forge/states/intent.md`, Threads and files. -->
