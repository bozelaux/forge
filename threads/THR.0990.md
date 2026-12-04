---
id: THR.0990
concerns: intent, solution-design
origin: the principal
owner: PCHe
priority: medium
status: closed
---

The way to a script: the forge has some thirty scripts that Claude is
to use in place of raw tools, and no way to find the one for a job at
hand. The principal's words of 2026-12-04: the scripts are a heap,
Claude is to use them and has no efficient way to find them, and the
layout page (`.claude/reference/repository-layout.md`), a list of
directories with a hand-kept list of scripts among them, cannot serve
as their index. What there was: a script named at the rule or the
skill that uses it, that list, and a line of the per-prompt hook
pointing at the folder (THR.0400 holds the gate that enforces the use
of a script; this thread holds the finding of one). To be settled: how
Claude comes to know, when a job arises, that a script exists for it,
with nothing kept by hand that can go stale and without adding to
what is always loaded (THR.0240). Closed when the way is built, tried
and written into the forge intent and the solution design. Opened
2026-12-04.

2026-12-04: built and tried the same day, nothing written into the
intent until the trial was read. Research first
(`research/2026-12-04-making-a-set-of-scripts-findable-for-a-coding-agent.md`):
a tool named in loaded context is called and one not named almost
never, a file pointed at in words is opened only if the agent decides
to, a hand-kept catalogue rots; so the description of a script stays
with the script and any list is made from it. Built on that: every
script's help is its header (SOL.0620), and `scripts/forge-scripts.py`
lists the scripts from the first sentences of their headers, prints
the header of one and names the headers out of shape; a test runs it
over the engine's own `scripts/`. The headers were audited for it and
unified: the first sentence names the jobs a script does and not its
way, the SYNOPSIS carries every option, WHAT IT DOES opens with a
line `Writes:` so that reading is told from writing before a script
is run, the examples name no project of an instance, change history
and status that goes stale left the headers, and `--help` of every
command prints its header (`forge_tools.parser`). The trials:
isolated agents on Opus with the hook's lines in the task, since a
hook does not reach an agent, the job one whose script its name does
not reveal (scanning a file for instance facts, `docs-check.py
--file`). A line asking to run the listing "before a command of your
own" was not followed, none of one; reworded to "before a job by
hand, with a command or the built-in tools alike" it was, two of two;
in the working session itself the same line, printed at every prompt,
was never acted on to find a script, which the principal saw, and
Claude's word that the mechanism was good was withdrawn. A second
research
(`research/2026-12-04-a-listing-of-scripts-standing-in-the-context-of-claude-code.md`)
set the carriers side by side. Weighed and set aside: the listing
imported into CLAUDE.md, which loads it always and into every
reviewer's run, against THR.0240; a hook at the start of a session
that prints it, a program run at every start with a cap of 10,000
characters on its output; a sentence in CLAUDE.md alone, the same
pointer said once; a local MCP server with the scripts as tools, by
Claude's estimate the strongest for finding and by far the largest
build, the next step only if the rest fails. Chosen, the principal's
way: an index page, `.claude/reference/scripts.md`, one row per
script with the first sentence of its header, written by
`forge-scripts.py --write` and held to the headers by a test, and the
hook's line pointing at the page to be read. Tried: with the line
"before you do a job by hand, read the page" the agent given the scan
read the file itself and searched it by hand, judging the job plain
reading, none of one, while the agent given the check of a note's web
addresses went by the page to `forge-cite.py`, one of one; with the
line "if that page is not in this conversation yet, read it now,
before you do anything else" both agents given the scan read the page
first and ran the script, two of two. Where it stands: built, the
suite green (366 tests), in no commit yet; the counts are small and
of fresh contexts, and whether the page once read is acted on late in
a long session is seen only in use. Open now: the write into the
intent and the solution design.

2026-12-04, closed: the way to a script is built, tried and written.
A script is found through one page made from the scripts themselves,
read once in a conversation on the per-prompt hook's word (POS.2100,
intent 7.29). The page, the script that makes it and the test that
holds it to the headers are SOL.1050; the shape of a command's header
is SOL.0620; the hook's line is SOL.0030 (solution design 0.92). In the
engine: `scripts/forge-scripts.py`, `.claude/reference/scripts.md`, the
line of `scripts/hook-walkthrough.py`, `tests/test_forge_scripts.py`;
the hand-kept list of scripts left
`.claude/reference/repository-layout.md` for a pointer to the page, and
the engine check reads the page in its place
(`.claude/agents/check-engine.md`). At the closing the suite is green,
366 passed, and no header is out of shape; nothing of it is in a
commit, the save being the principal's word. What stays open is held
elsewhere: whether the page once read is acted on late in a long
conversation is watched in use (THR.0240, its paragraph of this day);
the gate that enforces the use of a script is THR.0400's; a local MCP
server, the next step only if this way fails, returns as a thread of
its own.

<!-- Shape: templates/thread.md -->
