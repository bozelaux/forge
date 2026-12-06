---
date: 2026-12-04
project: forge
topic: making a set of scripts findable for a coding agent
status: immutable
engine: claude
model: claude-fable-5-2
usage: —
run: tmp/research/2026-12-04-making-a-set-of-scripts-findable-for-a-coding-agent/01-findable-scripts
derived_from: the principal's word of 2026-12-04 (a quick research of one card, no plan file, the card as he confirmed it that day); the known notes research/2026-10-03-anthropic-guidance-for-claude-code-and-where-the-forge-departs.md, research/2026-10-03-agent-instruction-architecture-beyond-anthropic.md and research/2026-10-04-deterministic-work-by-script-or-by-model.md; web sources below
---

# How a repository's scripts are made findable for a coding agent, and how the catalogue is kept true

<!-- Shape: templates/research.md -->

## In short

The sources document no single way but a layering: the name of a
command in context that is always loaded, a fuller list read on
demand, and the script's own `--help` as the owner of its interface.
Each of the card's three ways has a primary source. The index by the
job is the skill of the Agent Skills format, whose guide says to list
the scripts in the skill's body [4] [2]. The listing made at read
time is `just --list`, the help a parser generates, and the command
output a Claude Code skill injects at invocation [7] [8] [14] [2].
The entry command that lists itself is the same runner and parser,
met by the guidance that for an unknown command-line tool "pointing
it at `--help` is enough" [3]. No harness maker prescribes the second
or the third for a repository's own scripts, and no source compares
the three. The disconfirming query narrowed the expectation and did
not overturn it: the vendor says to cut whatever the agent can work
out by itself, and one controlled study found no general gain in task
success from context files and none from directory overviews, yet
the same study measured that a tool named in the loaded file was
called 1.6 times per task against fewer than 0.01 when not named
[10]. The documentation is firm, most of it read as raw text; the
measurements are preprints on other tasks, read through a summarising
fetch. Unexpected: what loads by path loads when a file is read, not
when a script is run, and a file pointed at in words is seen "only if
it decides to open the file" [1], so the name at the point of use,
which the project has today, is the form with the strongest evidence.

## Question

#### Card 1: making a set of scripts findable for a coding agent
- **Question:** How do agent harnesses and script runners document
  that a repository's own scripts, some thirty of them, are made
  findable for a coding agent at the moment it needs one, so that it
  takes the project's script and not a raw command, and how is that
  catalogue kept true as scripts change? Three ways are to be told
  apart: an index by the job, read on demand; a listing made at read
  time from the scripts' own headers; one entry command with
  subcommands that lists itself. Against what the project has today:
  a script named at the rule or the skill that uses it, a listing by
  folder, and a per-prompt reminder that points at the folder.
- **Why it matters:** the design of the forge's way to a script will
  be proposed against it, and the choice between the three ways rests
  on it.
- **What would answer it:** documented patterns, each with where the
  description of a script lives (one owner or a copy), when it
  reaches the agent's context (always, on demand, by search) and how
  it is kept current; from the tools' own documentation.
- **Where to look:** the documentation of Claude Code (memory files,
  skills that carry scripts, rules loaded by path, hooks, its best
  practices); the Agent Skills specification; the AGENTS.md
  convention; the documentation of a task runner that lists its own
  recipes (`just`) and of command-line tools with subcommands; the
  documentation of tool search over descriptions. Must turn up: the
  Claude Code pages on memory and on skills, AGENTS.md, `just --list`.
- **Disconfirming query:** expected is that a list of the project's
  commands in or beside the always-loaded file is the documented way.
  The opposite to look for: guidance or measurement saying that a
  kept list does not help, or that the agent is to discover scripts
  by itself (`--help`, a directory listing) and no list is to be
  kept.
- **Stop rule:** nothing new from a differently worded query, and
  each of the three ways has a primary source or is said to have
  none; ten to fifteen pages opened.

What the note must beat. The attached notes already settle that the
always-loaded file is for facts held in every session, build commands
among them, and is to stay short; that a procedure belongs in a skill
whose name and description are always listed and whose body loads on
invocation; that a skill's scripts are executed and not loaded; that
a skill can inject a command's output before the model sees it; that
a rule which must hold is a hook and not a sentence; that AGENTS.md
standardises a name and little else; and that one controlled study
found no general gain from context files. None of them asks how a set
of scripts is found. This note has to tell the three ways apart with
a primary source each, say for each where the description lives, when
it arrives and how it stays true, and bring what the notes lack: the
guide on scripts in skills, the runners' own manuals, search over
descriptions, and measurement of whether naming a tool changes its
use and of how hand-kept files rot.

## Key findings

**F1. The documented patterns are seven, and they differ in exactly
the three things the card asks about.** [consensus that each exists;
vendor documentation, an open specification, runner and library
manuals] No source ranks them against each other; the harness pages
present the first, the third and the last as layers used together.
The findings below take them in turn.

| Pattern | Where the description lives | When it reaches the context | How it is kept current | Sources |
|---|---|---|---|---|
| Commands in the always-loaded file | a copy, written by hand in CLAUDE.md or AGENTS.md | always, from launch | review; an audit after the fact | [1] [3] [6] |
| The manifest imported into that file | one owner, the manifest itself | always, the whole file | by construction | [1] |
| A skill that lists its scripts | the job: the skill's description; each script: one line in the body, a copy; the interface: the script's `--help` | description always, within a budget; body on invocation; `--help` on a call | by hand; the validator checks front-matter only | [2] [4] [5] |
| A rule scoped by path, or a nested CLAUDE.md | a copy beside the scripts | on demand, when a matching file is read, written or edited | review; an audit after the fact | [1] |
| A listing made from the definitions | one owner, the comment or the parser beside the code | on demand: when the agent runs the listing, or at a skill's invocation by injected output | by construction | [7] [8] [14] [15] [2] |
| One entry command with subcommands | one owner, the parser; one line of always-loaded text names the command | on demand, one call for help | by construction for what is registered | [3] [4] [14] |
| A catalogue searched by description | one owner, the tool's definition | by search; the few most used kept always loaded | descriptions tuned by watching what is found | [9] [13] |

**F2. The documented default is a short list of exact commands in the
always-loaded file, limited to what the agent cannot work out and
needs in every session.** [consensus; vendor documentation and an
open convention] The Claude Code memory page: "Keep it to facts
Claude should hold in every session: build commands, conventions,
project layout, "always do X" rules" (CLAUDE.md files) [1]; its
generator `/init` "creates a file with build commands, test
instructions, and project conventions it discovers" [1]. The
best-practices page gives the test: the file "works best when it only
holds what Claude couldn't work out from the code itself", first
among which "the exact test, typecheck, and lint commands, and how to
run a single test file", and shows a `# Commands` section of three
lines (Keep CLAUDE.md short) [3]. The AGENTS.md site opens with an
example whose first section is "Setup commands", and to the question
whether the agent runs listed test commands it answers "Yes—if you
list them" (FAQ; summarised fetch) [6]. A survey of such files found
"Build and Run" content in 62.3 per cent and "Testing" in 75.0 per
cent of 332 hand-labelled CLAUDE.md files (Section 4.3, Table 3;
summarised fetch; 2025-11-17) [11]. The list is a copy written by
hand, loaded always, and bounded: "target under 200 lines per
CLAUDE.md file. Longer files consume more context and reduce
adherence" [1], and "every line in it takes a little of Claude's
attention on *every* task" [3]. One documented form has no copy, the
manifest itself imported: "@package.json for available npm commands"
(Import additional files) [1], at the price that an imported file
loads whole at launch. The agent's own inference: a table of some
thirty scripts in the always-loaded file runs against this guidance;
the sources' examples hold three commands, those needed in every
session.

**F3. Way one, the index by the job read on demand, is documented as
a skill: a description of the job always in context, the list of
scripts in the body, the interface left with each script.**
[consensus; open specification and vendor documentation] The Agent
Skills guide: "List available scripts in your `SKILL.md` so the agent
knows they exist", shown as a section "Available scripts" of one line
per script, followed by the steps that run them (Referencing scripts
from `SKILL.md`) [4]. The specification's three levels: `name` and
`description` "loaded at startup for all skills", the body "loaded
when the skill is activated", and files in `scripts/` "loaded only
when required" (Progressive disclosure) [5]. Claude Code the same: a
directory tree marks a script "executed, not loaded", and the page
says to "Reference supporting files from `SKILL.md` so Claude knows
what each file contains and when to load it" (Add supporting files;
digest) [2]. So a script is described twice, in one line of the
skill's body and in full by the script, whose "`--help` output is the
primary way an agent learns your script's interface" [4]. The
one-line copy is kept by hand; the validator "checks that your
`SKILL.md` frontmatter is valid and follows all naming conventions"
[5], not that a listed script exists. Two documented limits bear on a
skill that serves as an index. A skill only the user may start has
its "Description not in context" (Control who invokes a skill;
digest) [2], so the index must be one the model may start. And the
listing has a budget: "The budget scales at 1% of the model's context
window. When the listing overflows, Claude Code drops descriptions
starting with the skills you invoke least" (Skill descriptions are
cut short; raw text; page as it stood on 2026-12-04) [2].

**F4. What loads on demand by path loads when a file is read, and
what is pointed at in words is opened only if the agent decides to.**
[single source; vendor documentation; the bearing on scripts is the
agent's inference] A CLAUDE.md in a subdirectory is not loaded at
launch: "Claude Code loads each one once Claude reads, writes, or
edits another file in that subdirectory" (How CLAUDE.md files load)
[1]. "A path-scoped rule loads when Claude uses the Read, Write, or
Edit tool on a matching file", and also on a shell command that
counts as a read, "such as `cat` or `head` on a single file"
(Path-specific rules) [1]. Running a file is not among the triggers
the page names. On a pointer the same page is blunt, speaking of an
instruction file: "**A `CLAUDE.md` that tells Claude in words to read
`AGENTS.md`**: Claude sees `AGENTS.md` only if it decides to open the
file", and of a hook that prints a file already loaded it says
"remove it … the hook adds a second copy to the context" (Remove an
earlier AGENTS.md workaround) [1]. Inference, not tested: an index
kept in the scripts' folder would arrive when the agent opens a
script, not at the moment it is about to type a raw command; and a
reminder that points at a folder is a pointer in words.

**F5. Way two, the listing made at read time from the scripts' own
headers, is documented in the runner and in the parser library and
has one carrier in the harness; no harness maker prescribes it for a
repository's scripts.** [emerging; runner manual, library
documentation, vendor documentation] In `just` a comment directly
above a recipe is shown as its description by `just --list`, and "The
`[doc]` attribute can be used to set or suppress a recipe’s doc
comment" [8]; recipes "may be annotated with one or more group names"
and are then "listed by group", `just --groups` printing the group
names alone [15]; `set default-list := true`, marked as available
since 1.52.0, makes the bare command print the list [7] (all three
pages: summarised fetches with short quotations). Python's argparse
"automatically generates help and usage messages", built from "the
arguments registered" with the parser [14] (summarised fetch). In
Claude Code a skill's body can carry such a listing made at the
moment of use: "The `` !`<command>` `` syntax runs shell commands
before the skill content is sent to Claude. The command output
replaces the placeholder, so Claude receives actual data, not the
command itself" (Inject dynamic context; digest) [2]. The description
has one owner, the comment or docstring beside the code; it reaches
the context on demand; nothing is kept by hand. That it is therefore
always true is the agent's inference, and it holds for what exists
and how it is worded, not for whether the wording is right; the
argparse page does not make the claim. The group attribute is the one
documented way found to get a listing by the job without a second
file.

**F6. Way three, one entry command with subcommands that lists
itself, has the same runner and library sources and is met by the
guidance that `--help` is the agent's way into a command-line tool;
no harness source prescribes gathering a repository's scripts under
one.** [emerging; vendor documentation, the open standard's guide,
library documentation] Claude Code, speaking of an outside system
with a command-line tool: "If that system has a CLI, that's usually
the easiest way in. … For a CLI it hasn't seen before, pointing it at
`--help` is enough" (Connect the tools Claude needs) [3]. The Agent
Skills guide asks of a script's help "a brief description, available
flags, and usage examples" and adds: "Keep it concise — the output
enters the agent's context window alongside everything else it's
working with" (Document usage with `--help`) [4]. In argparse the
`help=` given to a subcommand's parser becomes that subcommand's line
in the parent's help (Subcommands; summarised fetch) [14]; `just` is
itself such a command [7]. The nearest harness statement on grouping
under one prefix is said of API tools: "Use consistent namespacing in
tool names: prefix by service or resource … so one search matches the
whole group" (Optimization tips) [9]. Against way two this changes
the door and not the owner: the always-loaded text has one name to
hold and the list comes from one call. That reading is the agent's
own; no source states it of repository scripts.

**F7. Where a catalogue is too large to load, the documented way is
search over names and descriptions, and the thresholds stated put
some thirty entries at the boundary.** [vendor claim; vendor
documentation, the method behind the figures not given] The tool
search page: "Claude’s ability to pick the right tool degrades once
you exceed 30–50 available tools" (opening); search is advised when
"You have 10 or more tools available" or the definitions take more
than 10k tokens; what is searched is "tool names, descriptions,
argument names, and argument descriptions"; and the advice beside it
is a layering: "Keep your 3–5 most frequently used tools
non-deferred", "Add a system prompt section describing available tool
categories", "Use keywords in descriptions that match how users
describe tasks" (Limits and best practices; raw text; page as it
stood on 2026-12-04) [9]. An engineering article of the same vendor
describes discovery with no list kept at all: "The agent discovers
tools by exploring the filesystem: listing the `./servers/` directory
to find available servers", then reading the tool files it needs;
"Alternatively, a `search_tools` tool can be added"; its figure of
150,000 tokens brought to 2,000 comes with no account of how it was
measured (2025-11-04; summarised fetch) [13]. Both speak of tool
definitions sent to a model, not of scripts in a repository; carrying
them over is the agent's inference.

**F8. Measured: a tool named in the loaded context file is used; a
directory overview in it does not help the agent find things.**
[single source; controlled study, a preprint in its third version,
2026-09-29; summarised fetch] Gloaguen and others ran four pairs of
agent and model on bug-fixing tasks in Python repositories, with and
without context files. "uv is used 1.6 times per instance on average
when mentioned in the context files, compared to fewer than 0.01
times when it is not mentioned"; repository-specific tools "2.5 times
per instance on average when mentioned, compared to fewer than 0.05
times when they are not" (Section 4.3); such tools are "used almost
exclusively if they are mentioned in the context file" (Appendix A.2)
[10]. The same section is headed "Context files do not provide
effective overviews": eight of twelve developer-written files held an
overview of the codebase, four listed directories, and the number of
steps before the agent first touched a file of the fix did not
meaningfully fall [10]. Set against what the project has today: the
script named at the rule is the kind that was measured to change what
the agent calls; the listing by folder is the kind that was measured
not to help. Limits: Python only, one sample per task, and the
measure is calls, not whether the task was solved.

**F9. Measured: whether a context file pays for itself is contested,
and both studies and the vendor advise the same narrowing.**
[contested; two controlled studies, both preprints; summarised
fetches] Gloaguen and others: context files do "not generally improve
task success rates, while increasing inference cost by over 20% on
average"; developer-written files raised success by 2.4 per cent, not
significant, and cost by up to 19 per cent (Abstract, Section 4.2;
2026-09-29) [10]. Lulla and others, one agent on 124 pull requests of
ten repositories: with an AGENTS.md the median run time fell from
98.57 to 70.34 seconds and the median output tokens from 2,925 to
2,440, while correctness was "beyond the scope of this paper"
(Section 4, Table 1, Section 3.1.8; 2026-03-30) [12]. The two
disagree on cost and neither isolates a list of commands. What the
first recommends, files that "should only contain specific additional
instructions beyond what is already available in the codebase"
(Section 6) [10], is the vendor's rule as well: "only write down what
Claude can't find on its own" [3].

**F10. A hand-kept catalogue is kept true by review and by an audit
after the fact, and its rot is measured; only the generated forms
need no upkeep.** [emerging; vendor documentation and two empirical
preprints] Claude Code: "Review your CLAUDE.md files, nested
CLAUDE.md files in subdirectories, and `.claude/rules/` periodically
to remove outdated or conflicting instructions"; `/doctor
prompt-audit`, from v2.1.283, looks for "references to files or
commands that don't exist" across the instruction files, rules and
skills; the plain `/doctor` "cuts content Claude can derive from the
codebase, such as directory layouts, dependency lists, and
architecture overviews, and keeps pitfalls, rationale, and
conventions that differ from tool defaults" [1]; `/skill-doctor`
flags listed skills never invoked (digest) [2]. AGENTS.md: "Treat
AGENTS.md as living documentation" (summarised fetch) [6]. Treude and
Baltes ran an unmodified checker of README consistency over the
instruction files of 356 sampled repositories: stale references to
code in 23.0 per cent of them (95 per cent interval 18.8 to 27.2),
1.42 per cent of the references in CLAUDE.md files and 1.04 per cent
in AGENTS.md files; of fifty flagged items checked by hand, 64 per
cent were genuine, a deleted script among the examples; the authors
call the figure "a feasibility signal rather than a precise
prevalence", did not measure commands apart, and recommend a check in
continuous integration (Sections 3.3, Tables 1 to 4; 2026-06-08;
summarised fetch) [16]. A survey found such files changed in more
than one commit in 67.4 per cent of cases for CLAUDE.md, in small
additions; it measures activity, not whether the content stays true
(Section 4.2; 2025-11-17; summarised fetch) [11]. For the generated
forms of F5 and F6 no upkeep is documented because none is needed;
that is the agent's inference from how they are made.

## Unexpected

The card puts the three ways as a choice. The harness sources
document them as parts of one arrangement: a short name or
description always in context, a fuller text on demand, and the
interface asked of the tool itself [2] [4] [9]. The card is answered
as put above; the lead is that the design may be a question of which
part carries what, and that the part the project already has, the
name at the point of use, is the one with a measurement behind it
[10].

The skill listing is not unconditional. When it overflows its budget
the descriptions of the skills invoked least are dropped first [2].
In a set of many skills a rarely used index of scripts would be among
the first to lose the words by which the model finds it. Whether the
project's set of skills is near that budget was not looked at.

A skill can remove the friction from its own script: with the
script's path in `allowed-tools`, the page says, "the script runs
without prompting" (Available string substitutions; digest) [2]. A
project script that runs without a prompt beside a raw command that
asks for one is a push toward the script that no list gives. A lead
only; nothing measured.

The checker that found the rot in [16] was built for README files and
was used unchanged. A check that the paths and names a catalogue
cites still exist is therefore cheap and already exists in kind; the
paper does not show that stale references change what an agent does,
and says so.

In [10], Appendix B, generated context files did help, by 2.7 per
cent on average, once the repositories' other documentation was
removed. The authors' reading is that the file then serves as the
only documentation. It suggests that what a list is worth depends on
whether the same thing can be found elsewhere, which for a project's
own scripts, unknown to any model, may differ from the repositories
tested. A lead, from a summarised fetch.

## Not found

- No harness documentation that prescribes making the list of a
  repository's commands from the scripts' own headers. Looked for in
  the Claude Code pages on memory, skills and best practices, in the
  Agent Skills specification and its guide on scripts, and on the
  AGENTS.md site. The mechanism exists (F5); the prescription does
  not.
- No harness documentation that prescribes gathering a repository's
  scripts under one entry command. The same pages; the tool search
  page speaks of prefixes for API tools only.
- No measurement that compares the three ways with each other, or an
  always-loaded list of commands with an index read on demand. Three
  queries; the results beyond the preprints cited were practitioner
  posts and vendors' blogs, excluded by kind and not opened.
- No measurement of how often an agent takes a raw command although
  the project has a script for it, with a list or without. The calls
  per task in [10] are the nearest.
- No source that documents a reminder at every prompt as a way to
  make scripts findable.
- No statement whether a path-scoped rule or a nested CLAUDE.md loads
  when a file of the folder is run and not read; the page names
  reading, writing and editing [1].
- No figure for how many commands an always-loaded list may hold
  before adherence falls; only the 200 lines for the whole file [1]
  and the 30 to 50 for tool definitions [9].
- No raw text of the `just` manual: its three pages came back as
  summaries with short quotations.
- Not opened in this run, so not claimed here: the Claude Code pages
  on hooks, on plugins and on tool search inside the harness, and the
  other vendors' pages on commands. What the attached notes verified
  of them is not repeated.

## Options

**A. Keep what there is and prune.** The script stays named at the
rule or the skill that uses it; nothing new is built. The listing by
folder is no longer counted on as a finding aid, since it is the kind
measured not to help [10] and the kind the vendor's own audit cuts
[1]. Costs nothing; leaves the case of a script no rule names, and
the agent who is at no rule when it reaches for a raw command.

**B. Way one: an index by the job, kept by hand.** A skill the model
may start, or a reference file, with one line per script under the
job it serves, and one always-loaded line that names it. For: it is
the form the open standard documents [4]; it speaks in jobs, which is
how the need arises. Against: every script is described twice and the
copy is kept by hand, where rot is measured [16] and the validator
does not look [5]; it is reached only if the model starts the skill
or opens the file (F4); its description competes for the listing
budget [2].

**C. Way two: a listing made from the scripts' headers.** One small
lister that prints, per script, the first line of its help, grouped
by a tag in the header if a listing by the job is wanted, as the
runner does with its group attribute [15]. It reaches the agent as a
command it runs, or injected into a skill's body at invocation [2].
For: one owner, nothing to keep in step; the project's scripts
already carry their help in their module docstring (CLAUDE.md,
Persistence, read from disk in this run). Against: a new script; the
listing is as good as the first lines of the headers; injection runs
at invocation only and can be switched off by policy (attached note
on the vendor's guidance); the agent must still be told, in loaded
text, that the listing exists.

**D. Way three: one entry command with subcommands.** For: one name
for the always-loaded text, one pattern for a permission rule and a
hook, a list from one call to `--help`, which the sources treat as
the agent's way into a tool [3] [4]. Against: the largest change,
since every place that names a script today changes with it; a
dispatcher is a new mechanism; if it holds its own table of
descriptions it is option B in code, and if it reads the scripts'
headers it is option C behind another door.

**E. The layering the harness pages describe.** Loaded always: the
few scripts used in most sessions, by name, and one line saying how
the rest are listed [9] [3]. On demand: the listing of C. Interface:
each script's `--help` [4]. Enforcement where a raw command must not
run: a hook, as the attached notes have it. For: each part is
documented and none is a copy. Against: it is three parts to explain
where today there is one habit; which scripts count as the few is a
judgement.

## Relevance to this project

The recommendation is option E built on option C, and against a
hand-kept index. It rests on four things. First, the name of a tool
in loaded context is what was measured to change what an agent calls
(F8), so the script named at the rule or skill that uses it should
stay and is not what needs replacing. Second, a hand-kept list is a
second owner, its rot is measured (F10), and the documented remedy is
an audit after the fact; a listing made from the headers has one
owner and the project's scripts already have the headers. Third, the
documented interface for an agent is `--help` (F6), so neither a list
nor an index needs to say how a script is called. Fourth, the
always-loaded file is to hold little (F2), so a table of thirty
scripts there is the one form the sources speak against.

It is chosen against option B because B adds the copy that the rest
of the evidence warns of, and against option D taken alone because D
is the dearest change and no harness maker documents it for a
repository's scripts; D remains open as a later door onto the same
listing. These weighings are the agent's own.

Set against what the project has today, the agent's own inferences:
the script named at the rule is the strongest of the three and is
confirmed; the listing by folder has no evidence as a finding aid and
some against; the reminder at every prompt that points at the folder
is a pointer in words (F4), and if it is kept it would point better
at the command that prints the listing than at a folder to be read.
None of this makes the agent take a script: finding is not enforcing,
and where a raw command must not run the attached notes' answer, a
hook that denies it and names the script, stands apart from this
card.

What is not known and would change the recommendation: whether the
agent, told in one loaded line that a listing exists, in fact runs it
before reaching for a raw command. No source measured it; a trial in
the project would.

Consult when: the forge's way to a script is designed or changed; a
script is added and the question is where it must be named; the
reminder at every prompt is reworded; gathering the scripts under one
command is proposed; an index or roster kept by hand is proposed for
anything else the forge has many of; a check for references that no
longer resolve is considered.

## Sources

1. "How Claude remembers your project", Claude Code documentation,
   Anthropic. Undated; read 2026-12-04; the newest version it names
   is v2.1.309. https://code.claude.com/docs/en/memory.md Primary.
   Raw text returned whole; read partially: in full the sections
   Write effective instructions, Import additional files, How
   CLAUDE.md files load and the head of Organize rules, and elsewhere
   the lines matching a search for commands, scripts, loading,
   imports, audit and AGENTS.md. Original.
2. The skills page of the Claude Code documentation, Anthropic (the
   page's title was not captured). Undated; read 2026-12-04; the
   newest version named is v2.1.335.
   https://code.claude.com/docs/en/skills.md Primary. Two fetches:
   characters 0 to 100,000 as a summarised fetch with quotations
   (marked "digest" above); the remainder, from Run evals with
   skill-creator through Troubleshooting to the end, as raw text.
   Original.
3. "Best practices for Claude Code", Claude Code documentation,
   Anthropic. Undated; read 2026-12-04.
   https://code.claude.com/docs/en/best-practices.md Primary. Raw
   text returned whole; read partially: in full the sections from
   Keep CLAUDE.md short to Connect the tools Claude needs, and
   elsewhere the lines matching a search. Original.
4. "Using scripts in skills", Agent Skills documentation
   (agentskills.io). Undated; read 2026-12-04.
   https://agentskills.io/skill-creation/using-scripts.md Primary.
   Raw text, in full. Original.
5. "Specification", Agent Skills documentation (agentskills.io).
   Undated; read 2026-12-04. https://agentskills.io/specification.md
   Primary. Raw text, in full. Original.
6. "AGENTS.md", the convention's own site, stewarded by the Agentic
   AI Foundation under the Linux Foundation as the page says.
   Undated; read 2026-12-04. https://agents.md/ Primary. Summarised
   fetch. Original.
7. The `just` manual, page on listing available recipes, the `just`
   project. Undated; names version 1.52.0; read 2026-12-04.
   https://just.systems/man/en/listing-available-recipes.html
   Primary. Summarised fetch. Original.
8. The `just` manual, page on documentation comments, the `just`
   project. Undated; names version 1.56.0; read 2026-12-04.
   https://just.systems/man/en/documentation-comments.html Primary.
   Summarised fetch. Original.
9. "Tool search tool", Claude platform documentation, Anthropic.
   Undated; the tool versions carry the date 20251119; read
   2026-12-04.
   https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool.md
   Primary. Raw text, in full. Original.
10. "Evaluating AGENTS.md: Are Repository-Level Context Files Helpful
    for Coding Agents?", T. Gloaguen, N. Mündler-Sasahara, M. N.
    Müller, V. Raychev, M. Vechev. arXiv:2602.11988v3, 29 Sep 2026,
    dated by the page header as the fetch reported it.
    https://arxiv.org/html/2602.11988 Primary; a preprint. Summarised
    fetch of the first 100,000 of 102,647 characters. Original.
11. "Agent READMEs: An Empirical Study of Context Files for Agentic
    Coding", W. Chatlatanagulchai and ten others. arXiv:2511.12884v1,
    17 Nov 2025, dated by the page header as the fetch reported it.
    https://arxiv.org/html/2511.12884v1 Primary; a preprint.
    Summarised fetch of the first 100,000 of 135,130 characters; the
    threats to validity were not read. Original.
12. "On the Impact of AGENTS.md Files on the Efficiency of AI Coding
    Agents", J. L. Lulla, S. Mohsenimofidi, M. Galster, J. M. Zhang,
    S. Baltes, C. Treude. arXiv:2601.20404v2, 30 Mar 2026, dated by
    the page header as the fetch reported it.
    https://arxiv.org/html/2601.20404v2 Primary; a workshop paper as
    a preprint. Summarised fetch. Original.
13. "Code execution with MCP: Building more efficient agents", A.
    Jones and C. Kelly, Anthropic Engineering. 2025-11-04, byline.
    https://www.anthropic.com/engineering/code-execution-with-mcp
    Primary; a vendor's engineering article on its own protocol, its
    figures a vendor claim. Summarised fetch. Original.
14. "argparse — Parser for command-line options, arguments and
    subcommands", Python 3.15.2 documentation, Python Software
    Foundation. Undated; dated by the version it documents; read
    2026-12-04. https://docs.python.org/3/library/argparse.html
    Primary. Summarised fetch of the first 100,000 of 111,271
    characters. Original.
15. The `just` manual, page on groups, the `just` project. Undated;
    read 2026-12-04. https://just.systems/man/en/groups.html Primary.
    Summarised fetch. Original.
16. "Context Rot in AI-Assisted Software Development: Repurposing
    Documentation Consistency for AI Configuration Artifacts", C.
    Treude and S. Baltes. arXiv:2606.09090v1, 08 Jun 2026, dated by
    the page header as the fetch reported it.
    https://arxiv.org/html/2606.09090 Primary; a preprint with a
    preliminary study. Summarised fetch. Original.

Of the project, read from disk in this run: the three attached notes,
whole; one sentence of the engine's CLAUDE.md (Persistence,
Portability: each script carries its help in its module docstring);
the names of the files in `scripts/`, thirty-one Python files.

## Opened and not used

None. Every page opened is cited above.

## Search record

Queries, in order:

1. coding agent discover project scripts AGENTS.md commands list:
   glossaries and practitioner posts; nothing opened.
2. just --list recipes doc comments manual: led to [7] [8] [15].
3. tool search tool defer_loading descriptions Claude documentation:
   led to [9].
4. Disconfirming: AGENTS.md context files do not improve agent
   success, study, tools mentioned used more often: led to [10].
5. Disconfirming: agent should run --help to discover a CLI instead
   of documenting commands in instructions: product pages and
   practitioner posts; nothing opened.
6. Agent Skills using scripts in skills, --help, self-contained
   scripts: led to [4].
7. Disconfirming: measured, does listing commands in CLAUDE.md or
   AGENTS.md help a coding agent, empirical: led to [11] and to the
   trace of [12].
8. Anthropic engineering, code execution with MCP, agents discover
   tools by exploring the filesystem: led to [13].
9. Lulla, AGENTS.md, efficiency of AI coding agents, controlled
   study: led to [12].
10. Differently worded: coding agent bypasses the project's wrapper
    script and runs the raw command; hook, justfile, single entry
    point: practitioner posts and product pages; nothing opened.
11. Differently worded: AGENTS.md or CLAUDE.md list of commands goes
    stale, drift, generate from Makefile or justfile, keep in sync:
    practitioner posts, vendors' blogs, and [16].

Pages opened: sixteen, in seventeen fetches, the skills page [2]
fetched twice for its tail. In order: [1], [2], [3], [4], [5], [6],
[7], [8], [9], [10], [11], [12], [13], [15], [14], [16].

What the disconfirming query found. The expectation holds in a
narrower form. A list of commands in the always-loaded file is the
documented way [1] [3] [6], but only for the few the agent cannot
work out and needs every session. The opposite was found for two
things and not for the third. For a tool's interface the sources say
the agent is to ask the tool: "pointing it at `--help` is enough"
[3]. For the layout of the repository the vendor's audit cuts
directory listings as derivable [1] and the controlled study measured
no help from them [10]. For the existence of a project's tool and its
use in place of another, nothing said the agent finds it by itself,
and the one measurement says the opposite: named, it is used; not
named, almost never [10]. On whether a context file pays at all, the
two studies found disagree on cost and neither shows a gain in
success [10] [12].

Why the run ended: the opening budget, one page past its upper mark
of fifteen. The other parts of the card's stop rule were met by then:
each of the three ways has a primary source, and the two differently
worded queries at the end returned nothing new of a kind that may be
used beyond the one preprint opened last.
