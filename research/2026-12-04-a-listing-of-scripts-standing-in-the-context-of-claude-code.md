---
date: 2026-12-04
project: forge
topic: a listing of scripts standing in the context of Claude Code without being fetched
status: immutable
engine: claude
model: claude-fable-5-2
usage: —
run: tmp/research/2026-12-04-a-listing-of-scripts-standing-in-the-context-of-claude-code/01-listing-in-context
derived_from: a quick research of one card with no plan file, the card as confirmed on 2026-12-04; the known notes research/2026-12-04-making-a-set-of-scripts-findable-for-a-coding-agent.md and research/2026-10-03-anthropic-guidance-for-claude-code-and-where-the-forge-departs.md; web sources below
---

# How Claude Code documents four ways for a listing to stand in the model's context: an import, a rule file, a hook at the start of a session, and a file pointed at in words

<!-- Shape: templates/research.md -->

## In short

Three of the four forms are documented to put a text in context
without the model fetching it; the fourth is not. A file imported into
CLAUDE.md and a rule file without `paths` load whole at launch, are
sent with every request, and belong to the layer Claude Code re-reads
from disk after compaction; a subagent that is not a fork receives the
same instruction files unless it is Explore, Plan, `web-fetch` or sets
`omitClaudeMd` [1] [3] [4]. The rule file is named in each of those
statements; the import is named for launch only and follows its
CLAUDE.md by implication. What a hook prints at `SessionStart` is
added before the first prompt, but as a message of the conversation:
it is capped at 10,000 characters with no setting to raise the cap, is
summarised away at compaction unless a hook matching `compact` prints
it again, is not among what a subagent starts with, and runs only once
the workspace is trusted [2] [4] [5]. A file pointed at in words is
seen "only if it decides to open the file" [1]. The disconfirming
query confirmed the expectation and found most of the opposite it
looked for on the hook's side: the cap, the loss at compaction, the
trust dialog, and the vendor's own advice that for context at every
session start one should "consider using CLAUDE.md instead" [5]. On
the files' side it found an approval that can be refused only for an
import leading outside the working directory, the target of 200 lines
per file, and two user reports of May 2026 that imports and rules did
not reach a subagent, both closed as duplicates with no maintainer's
answer [15] [16]. The documentation is firm and mostly read as raw
text; parts of the hooks reference and of the subagents page came
through the fetch tool's model and are marked. Unexpected: instruction
files are read at session start and held in memory, so a listing
remade during a session is not seen until `/clear`, `/compact` or a
restart [7].

## Question

#### Card 1: a listing of a repository's scripts standing in the agent's context without being fetched
- **Question:** By which mechanisms does Claude Code document that a
  text of about a hundred lines, kept in or made from the repository's
  own files, stands in the model's context from the start of a session
  without the model deciding to fetch it: a Markdown file imported
  into CLAUDE.md, a rule file under `.claude/rules/`, the output of a
  hook at the start of a session, and, as the form to compare against,
  a Markdown file that the loaded text points at in words? For each:
  when it loads, whether it is there again after the conversation is
  compacted, whether a subagent receives it, and what limits or costs
  the documentation states.
- **Why it matters:** a trial in the project showed that a line
  telling the agent to run a command that prints the listing is not
  acted on; the next design puts the listing itself in context, and
  the choice between a file on disk loaded by the harness and a
  program run by a hook rests on how each is loaded.
- **What would answer it:** per mechanism, the documentation's own
  statements on the time of loading, on compaction, on subagents, on
  size limits and on what the user must approve; for the hook, what
  becomes of its output and at which events it runs; for the import,
  whether the imported file may be a generated one and how its path
  is resolved.
- **Where to look:** the Claude Code documentation: the page on memory
  (imports, rules, how CLAUDE.md files load, what survives
  compaction), the hooks reference and the hooks guide (the event at
  the start of a session, its sources, where its output goes, limits
  on output; an event at the start of a subagent), the page on
  subagents (what context a subagent starts with), the page on the
  context window or on costs. Must turn up: the memory page, the
  hooks reference, the subagents page.
- **Disconfirming query:** expected is that an imported file loads
  whole at launch and is loaded again after compaction, and that the
  output of a hook at the start of a session is added to the context.
  The opposite to look for: an import that is not passed to a subagent
  or needs an approval that may be refused, hook output that is
  capped, shown to the user only or dropped at compaction, and
  guidance against loading a list of this size at launch.
- **Stop rule:** each of the four forms has a statement from the
  vendor's documentation on loading, compaction and subagents, or is
  said to have none; ten to fifteen pages opened.

What the note must beat. The attached notes already settle that an
import loads at launch and does not lower the context cost, that it
runs to four hops and asks approval for a path outside the working
directory; that a rule without `paths` loads at launch and one with
`paths` when a matching file is read, written or edited; that the
project-root CLAUDE.md is re-read after compaction; that a subagent
which is not a fork starts with the CLAUDE.md hierarchy unless
`omitClaudeMd` is set; that a hook's added context is capped at 10,000
characters; that a file pointed at in words is seen only if the model
opens it; and that the always-loaded file is to stay short. What they
say of hooks and of subagents rested on a digest of those two pages.
Neither note sets the four forms side by side, says what becomes of
each at compaction and in a subagent, what the cap does to output over
it, what must be approved, or where the documentation is silent. This
note has to bring those, with the deciding sentences verbatim and the
section each stands in, and to correct what the digest got wrong.

## Key findings

A quotation marked † came through the fetch tool's model, which was
asked for the passage word for word; a quotation without the mark was
read as raw text. Markdown links inside quotations are given as their
visible words.

**F1. Three of the four forms are documented to stand in context
without a fetch, and they differ in what happens after the start.**
[single source; vendor documentation, stated across several of its
pages] The findings below take the cells in turn; "not named" means
that the documentation's statement does not mention the form, not
that it excludes it.

| Form | When it loads | After compaction | A subagent that is not a fork | Limits and costs stated | What the user must approve |
|---|---|---|---|---|---|
| File imported into CLAUDE.md by `@path` | at launch, whole, with the CLAUDE.md that imports it [1] | the project-root CLAUDE.md is re-read from disk and re-injected [1] [4]; the import is not named | receives the instruction files the main conversation loads, but for Explore, Plan, `web-fetch` and an agent with `omitClaudeMd` [3] [12]; the import is not named | 4 MiB per file, over it nothing loads; target under 200 lines per file, an import counted as a file of its own; four hops; sent with every request [1] [6] | nothing inside the working directory; a path leading outside it once per project, and a refusal is final [1] |
| Rule file in `.claude/rules/` without `paths` | at launch, as `.claude/CLAUDE.md` [1] | re-injected from disk, named [4] | "project rules" named among what it loads [3] | counted as a file of its own for the recommended length; no figure of its own at launch; sent with every request [1] [7] | nothing; a symlink leading outside counts as an external import [1] |
| Output of a hook at `SessionStart` | when the hook runs, before the first prompt: new session, resume, `/clear`, compaction, fork [2] | what was added earlier is summarised; added again only by a hook that runs for `compact` [4] [5] | not among what it starts with; a hook at `SubagentStart` can add context to it [2] [3] | 10,000 characters per string, no setting to raise it; over it a path and a preview of 2,000 characters; ten minutes of default timeout; no context cost unless output is returned [2] [5] [6] | the workspace trust dialog in an interactive session; none under `-p` [2] [8] |
| File pointed at in words | only if the model opens it [1] | only as one of up to five files re-read, the most recently modified first [4] | does not see the files the main conversation read [3] | the read itself [4] | nothing for a read inside the working directory [8] |

**F2. An imported file loads whole at launch as part of the CLAUDE.md
that names it, and its path is resolved from that file.** [single
source; vendor documentation, raw text] "Imported files are expanded
and loaded into context alongside the CLAUDE.md that references them"
(Import additional files) [1]; imports "don't reduce its context cost,
because imported files load together with the CLAUDE.md that imports
them" (Write effective instructions) [1]; and "CLAUDE.md and
CLAUDE.local.md files in the directory hierarchy above the working
directory are loaded at launch" (Choose where to put CLAUDE.md files)
[1]. On the path: "Both relative and absolute paths are allowed.
Relative paths resolve relative to the file containing the import, not
the working directory", with "a maximum depth of four hops"; a space
in a path needs a backslash, "A path wrapped in quotes isn't imported
at all", and "Import parsing skips Markdown code spans and fenced code
blocks", so an `@path` in backticks is text and not an import (Import
additional files) [1]. The content arrives "as a user message after
the system prompt, not as part of the system prompt itself" (Claude
isn't following my CLAUDE.md) [1]. On what kind of file may be
imported the page gives an example and no rule: "See @README for
project overview and @package.json for available npm commands for
this project" [1], a readme and a manifest that other tools keep.
Nothing is said of a generated file. That an import is loaded can be
observed: the `InstructionsLoaded` hook fires "When a CLAUDE.md or
`.claude/rules/*.md` file is loaded into context", and its load
reasons include `include` and `compact` (How hooks work; Filter hooks
with matchers) [5].

**F3. A rule file without `paths` loads at launch like CLAUDE.md and
needs no line that names it.** [single source; vendor documentation,
raw text] "Rules without `paths` frontmatter are loaded at launch with
the same priority as `.claude/CLAUDE.md`"; "All `.md` files are
discovered recursively" (Set up rules) [1]. "`paths` is the only field
Claude Code reads from a rule; any other field is ignored without an
error. Claude Code removes the frontmatter before loading the rule
into context", and frontmatter that does not parse makes the rule
load "as if it had no `paths`" (Rule frontmatter reference) [1].
"Project rules are skipped if you exclude `project` from
`--setting-sources`" (Set up rules) [1]. The page's own caution on the
form: "Rules load into context every session or when matching files
are opened. For task-specific instructions that don't need to be in
context all the time, use skills instead" (Organize rules with
`.claude/rules/`) [1]. A rule with `paths` is the other case, settled
in the attached notes: it loads when a matching file is read, written
or edited.

**F4. After compaction the file forms come back from disk; the
documentation names the root CLAUDE.md and the unscoped rules, not
the import.** [single source; vendor documentation, raw text; the
import by the agent's inference] "Project-root CLAUDE.md survives
compaction: after `/compact`, Claude re-reads it from disk and
re-injects it into the session" (Instructions seem lost after
`/compact`) [1]. The table of the context-window page has the row
"Project-root CLAUDE.md and unscoped rules" with "Re-injected from
disk", and the rows for rules with `paths:` and for nested CLAUDE.md
with "Claude Code reloads them on demand" (What survives compaction)
[4]; of those two it says they "load into message history ... so
compaction summarizes them away with everything else. If a rule must
persist across compaction, drop the `paths:` frontmatter or move it to
the project-root CLAUDE.md" [4]. The caching page says the same of the
layer: "Project context: Claude Code reloads this layer from disk"
(Compacting the conversation), the layer being "CLAUDE.md, auto
memory, unscoped rules" (How the cache is organized) [7]. No sentence
names an import at compaction. The agent's inference: an import is
"expanded" into the CLAUDE.md that is re-read from disk, so it returns
with it, in whatever state the file has on disk at that moment; the
load reason `compact` of `InstructionsLoaded` [5] is the documented
way to see whether it does.

**F5. A subagent that is not a fork starts with the instruction files
the main conversation loads; three built-in agents and any agent with
`omitClaudeMd` do not; two user reports of May 2026 say they observed
otherwise.** [contested; vendor documentation against two user
reports on the vendor's issue tracker, practitioner claims] The
subagents page lists what a non-fork subagent's initial context
holds: "every level of the CLAUDE.md hierarchy the main conversation
loads, including `~/.claude/CLAUDE.md`, project rules,
`CLAUDE.local.md`, managed policy files"; "The built-in Explore,
Plan, and `web-fetch` agents skip this"; an agent with `omitClaudeMd`
"loads only the managed policy files" (What loads at startup) [3]†.
Raw text of two other pages agrees: "A custom subagent loads it the
same way the main conversation does, unless it has `omitClaudeMd` set
in its definition" (Check common causes) [12], and the built-in
Explore and Plan agents "start with neither" CLAUDE.md nor git status
(Understand how features load, Subagents) [6]. "Project rules" are
named in the first passage only, which came through the fetch's
model; imports are named in none. A fork is the other case: "a fork
sees the same system prompt, tools, model, and message history as its
parent conversation" (Fork the current conversation) [3]. The page's
own advice where a rule must reach an agent that skips the files:
"restate it in the prompt you give Claude when delegating" [3]†.
Against this stand two reports. One describes a CLAUDE.md with three
`@` imports in a test directory given to a subagent as its working
directory: "The `CLAUDE.md` was treated as if it contained no
instructions — `@`-imports were not expanded" (opened 2026-05-14)
[15]†. The other, on version 2.1.148, found a subagent's first
payload with "no `claudeMd` block, no `.claude/rules/*.md` block"
(opened 2026-05-22) [16]†. Both were closed by a bot as duplicates of
an older issue, not opened in this run, and later locked as resolved;
neither has a maintainer's answer. The agent's reading: the first
report tests a CLAUDE.md that the main conversation did not load,
which by today's wording a subagent would not receive in any case, so
it does not bear on an import in the session's own CLAUDE.md; the
second bears directly on the rule file, is older than the pages read
here, which name versions up to v2.1.326, and nothing read shows
whether the behaviour changed.

**F6. The limits stated for the file forms are wide in size and
narrow in advice, the cost is every request, and the copy in the
session is the one read at its start.** [single source; vendor
documentation, raw text] Size: "Claude gets the whole of each
CLAUDE.md file that loads at launch, as long as the file is 4 MiB or
smaller. Claude Code skips a file over 4 MiB and loads none of it"
(Auto memory, How it works, note) [1]; the smaller per-file limit of
40,000 characters on a 200K window applies to files that load on
demand, path-scoped rules among them, not to files loaded at launch
(Claude ignores the end of my subdirectory CLAUDE.md) [1]. Advice:
"target under 200 lines per CLAUDE.md file. Longer files consume more
context and reduce adherence" (Write effective instructions) [1], and
the count is per file: "You also see a warning when files that are
each within that length add up past a combined limit at session
start. Each CLAUDE.md, rules file, and `@path` import counts as a
separate file" (My CLAUDE.md is too large) [1]. The size of that
combined limit is not given. Cost: the row for CLAUDE.md reads
"Session start", "Full content of each file that loads at session
start", "Every request" (Context cost by feature) [6]; "those tokens
are present even when you're doing unrelated work" (Move instructions
from CLAUDE.md to skills) [9]; "every line in it takes a little of
Claude's attention on *every* task" (Keep CLAUDE.md short) [10]. The
layer is cached and changes "Session starts, or after `/clear` or
`/compact`" (How the cache is organized) [7]. And the copy is fixed
for the session: "Claude Code reads these files at session start and
holds them in memory. To reload them, run `/clear` or `/compact`, or
restart Claude Code" (Editing CLAUDE.md mid-session) [7], said of the
project-root and user-level CLAUDE.md; that it holds for an import
and for an unscoped rule is the agent's inference from their place in
the same layer.

**F7. What a hook prints at `SessionStart` is added to the context
before the first prompt, at five kinds of start.** [single source;
vendor documentation; the reference through the fetch's model, three
other pages as raw text] The event "Runs when Claude Code starts a
new session or resumes an existing session"; its matcher values are
`startup`, `resume`, `clear`, `compact` ("Auto or manual compaction")
and `fork`; "Only `type: "command"` and `type: "mcp_tool"` hooks are
supported" (SessionStart) [2]†. "Without a matcher, a hook fires on
every occurrence of its event" (Filter hooks with matchers) [5]. The
output: "For `UserPromptSubmit`, `UserPromptExpansion`,
`SessionStart`, and `PostModelSwitch` hooks, Claude Code adds stdout
it treats as plain text to Claude's context" (Read input and return
output, Hook output) [5]; "A hook that only adds context can print it
without building JSON" (SessionStart decision control) [2]†; and it is
there for the first turn: "Claude Code sends your prompt once the
synchronous SessionStart hooks finish, so Claude has their context"
(SessionStart) [2]†. A page on large repositories uses the event in
just this way, for a lookup in a map committed to the repository:
"Claude Code adds plain text the hook prints to stdout to Claude's
context before the first prompt" (Recommend the right plugin at
session start) [11]. The JSON field `additionalContext` is the other
carrier: Claude Code "wraps the string in a system reminder and
inserts it into the conversation at the point where the hook fired.
Claude reads the reminder on the next model request, but it doesn't
appear as a chat message in the interface" (Add context for Claude)
[2]†. So the output is shown to the model and not to the user; what
is shown to the user only is the stderr of a hook that exits 2, and
"Claude never sees stderr from a hook that exits 0" (Exit code 0;
Exit code 2 behavior per event) [2]†.

**F8. The hook's output is capped at 10,000 characters, and over the
cap the model gets a path and a preview it is not asked to follow.**
[single source; vendor documentation, through the fetch's model; the
figure also stands in the attached note of 2026-10-03] "A hook's
`additionalContext`, `systemMessage`, and `initialUserMessage`
strings, and its plain stdout, are capped at 10,000 characters";
over the limit Claude Code "replaces the output with the file path
and a preview of up to the first 2,000 characters. The
10,000-character cap has no setting or environment variable to raise
it"; "Claude Code doesn't ask Claude to read the file, so keep
anything Claude must always see within the cap" (JSON output) [2]†.
Each string is measured on its own, "even when several hooks run for
the same event" [2]†. The agent's arithmetic, not the vendor's: a
hundred lines of 72 columns are about 7,300 characters and pass; a
hundred lines of 100 columns, or a table with wide rows, reach the
cap, and what lies over it is then replaced by a pointer in words,
the form the project's trial found not to be acted on. Other limits
stated: a command hook's default timeout is "10 minutes"
(Limitations) [5], and the first prompt waits for a synchronous hook
(F7). On wording: "Write the text as factual statements rather than
imperative system instructions"; text "framed as out-of-band system
commands can trigger Claude's prompt-injection defenses, which causes
Claude to surface the text to you instead of treating it as context"
(Add context for Claude) [2]†. The context cost is "Zero, unless the
hook returns output that gets added as messages to your conversation"
(Understand how features load, Hooks) [6].

**F9. At compaction the hook's earlier output is summarised with the
conversation; it is there again only if a hook runs for the `compact`
source.** [single source; vendor documentation, raw text; one
tension with the vendor's own article] The table has two rows:
"Context that hooks added earlier" with "Summarized with the rest of
the conversation", and "SessionStart hooks that match the `compact`
source" with "Claude Code runs them and adds their output to the
compacted context" (What survives compaction) [4]. The guide: "Use a
`SessionStart` hook with a `compact` matcher to re-inject critical
context after every compaction" (Re-inject context after compaction)
[5]. Read with the sentence on matchers in F7, a `SessionStart` hook
with no matcher runs at compaction as well; that reading is the
agent's own. `PostCompact` is not a carrier: "PostCompact hooks have
no decision control", and the event is for reacting, "for example to
log the generated summary or update external state" (PostCompact)
[2]; this contradicts the attached note of 2026-10-03, which had from
a digest that `PostCompact` adds context. On resume: "Claude Code
saves the injected text in the session transcript", and
"`SessionStart` hooks run again on resume ... so they can refresh
their context" (Add context for Claude) [2]†; that an identical text
is skipped the second time is stated for an asynchronous hook only
(Run hooks in the background, Limitations) [2], so for a synchronous
hook a second copy after a resume is neither stated nor excluded.
The tension: the vendor's article on steering says in its comparison
table that hooks "Bypass compaction entirely" [14]†; the
documentation's table is the more exact and is taken here: the
configuration is untouched by compaction, the text it added is not.

**F10. A hook's output at `SessionStart` is not among what a subagent
starts with; the documented way into a subagent is a second hook at
`SubagentStart`.** [single source; vendor documentation;
`SubagentStart` read as raw text] The list of a non-fork subagent's
initial context names the system prompt, the task message, the
CLAUDE.md files, git status, preloaded skills and a roster; it names
no hook output, and the subagent "doesn't see your conversation
history" (What loads at startup) [3]†. The event for it: `SubagentStart`
"Runs when Claude spawns a subagent with the Agent tool, when Claude
resumes a subagent, and each time an in-process agent team teammate
handles a new message"; "SubagentStart hooks can't block subagent
creation, but they can inject context into the subagent"; the field
`additionalContext` is a "String added to the subagent's context at
the start of its conversation, before its first prompt"; and "After
auto-compaction discards that copy, Claude Code injects the next
run's context again" (SubagentStart) [2]. The matcher is the agent
type, with `general-purpose`, `Explore` and `Plan` among the values
(Filter hooks with matchers) [5], so this route reaches the built-in
agents that skip CLAUDE.md; for the `web-fetch` agent it runs "from
managed settings only" (SubagentStart, note) [2]. `SubagentStart` is
not in the list of events whose plain-text stdout is added (F7), so
the text has to be returned in the JSON field; that reading is the
agent's own. A fork inherits the message history (F5) and with it,
by the agent's inference, whatever a `SessionStart` hook added to it.

**F11. What must be approved: nothing for a file inside the working
directory, the workspace trust dialog for a hook.** [single source;
vendor documentation, raw text but for the errors page] Import: "An
import in a project-level memory file is external when its path
resolves outside your working directory ... The first time Claude
Code encounters external imports in a project, it shows an approval
dialog listing the files. If you decline, the imports stay disabled
and the dialog doesn't appear again" (Import additional files,
warning) [1]; no dialog is stated for an import that stays inside.
Rule file: none stated; a rule reached through "a symlink whose
target is outside your working directory" is treated "like an
external import" (Share rules across projects with symlinks) [1].
Either file is withheld where a read restriction covers its path:
the notice `Instruction file not loaded` means "a memory file that
exists wasn't loaded. A read restriction is in force", the first
reason listed being "`a Read deny rule covers it`" (Instruction file
not loaded) [13]†. Hook: "Claude Code checks workspace trust before
it runs any hook from a settings file"; in an interactive session it
"holds back hooks from every settings file, including your own
`~/.claude/settings.json`, until you accept the workspace trust
dialog for the folder, or for a parent directory whose trust extends
to it"; in a `-p` or SDK session it "never shows the dialog and
treats the folder as trusted" (Workspace trust) [2]; the permissions
page lists hooks in settings files as "Used" both where only a
parent folder was trusted and under `-p` (What runs before you trust
a folder) [8]. A hook can be switched off where a file cannot: by
`disableAllHooks`, which a project's settings can set back (Configure
hook location) [5], and by an organisation's `allowManagedHooksOnly`,
under which hooks in "user, project, and local settings files don't
run and aren't listed" (`/hooks` shows no hooks configured) [5]. Both
forms are absent in the bare and safe modes: "`--bare` skips your
hooks, skills, MCP servers, and `CLAUDE.md` files" (Run Claude from a
script) [10], and `--safe-mode` disables CLAUDE.md and hooks alike
(Test against a clean configuration) [12]. And the hook is a program:
"Command hooks execute shell commands with your full user
permissions" (Security considerations, Disclaimer) [2].

**F12. A file pointed at in words is loaded only by the model's own
decision, returns after compaction only by chance, and is not seen by
a subagent.** [single source; vendor documentation, raw text] "Claude
sees `AGENTS.md` only if it decides to open the file" (Remove an
earlier AGENTS.md workaround) [1], as the attached note of 2026-12-04
already has it. The documentation treats two of its own fallbacks the
same way: of an on-demand file over its limit, "until Claude chooses
to, the later instructions aren't in its context" [1]; of hook output
over the cap, Claude Code "doesn't ask Claude to read the file" (F8).
Once read, the file is a tool result in the conversation: "each file
read adds to context" (What the timeline shows) [4]. After
compaction: "Claude Code re-reads up to five, most recently modified
first", and "A file over 5,000 tokens comes back as a path reference
without its content" (What survives compaction) [4]; a listing that
nobody edited in the session is, by the agent's inference, seldom
among the five. A subagent "doesn't see ... the files Claude has
already read" (What loads at startup) [3]†; it receives the pointer
if the pointer stands in CLAUDE.md and must again decide to follow
it. A read inside the working directory needs no approval
(Permission system, table) [8].

**F13. The vendor's own advice between the file and the hook:
unchanging content belongs in CLAUDE.md, a hook's context is for
state.** [single source; vendor documentation] "Use
`additionalContext` for information Claude should know about the
current state of your environment or the operation that just ran",
with the examples of the current branch, conditional project rules
and external data; "For instructions that never change, prefer
CLAUDE.md. It loads without running a script and is the standard
place for static project conventions" (Add context for Claude) [2]†.
The guide, after showing the `compact` hook: "For injecting context
on every session start, consider using CLAUDE.md instead"
(Re-inject context after compaction) [5]. The memory page treats a
hook that prints an instruction file as a workaround to be removed
once the file loads by itself: "A `SessionStart` hook that prints
`AGENTS.md`: remove it. Once Claude reads `AGENTS.md` directly, the
hook adds a second copy to the context" (Remove an earlier AGENTS.md
workaround) [1]. The one place where the vendor shows a hook at
session start carrying content from the repository is a lookup that
depends on the launch directory [11]. The agent's reading: a listing
of scripts changes when a script changes and not with the session;
in the vendor's terms it stands nearer the static convention than the
state of the environment.

## Unexpected

The card sets the three loaded forms side by side as ways to stand in
context "from the start of a session". The documentation divides them
by layer, not by maker: an import and an unscoped rule are project
context, re-read from disk and cached with the prefix [7]; a hook's
output is a message of the conversation, even when it is the first
one [2] [6]. Every difference found after the start follows from
that: the summary at compaction, the second copy on resume, the
absence in a subagent. The card is answered as put; the lead is that
the choice is less between a file and a program than between the
project-context layer and the conversation.

Neither loaded form is made at read time in the sense the attached
note of 2026-12-04 uses. An instruction file is read at session start
and held in memory until `/clear`, `/compact` or a restart [7]; a
hook runs at the session's starts and at compaction [2]. A script
added in the middle of a session is in neither until one of those
moments. The difference between them is what is true at the start: a
hook prints what the scripts say then, a file says what they said
when it was last made.

Reach into subagents can be chosen per kind of agent only on the
hook's side. The file forms reach every custom subagent that loads
the instruction files, and none of Explore and Plan; the one switch
is `omitClaudeMd`, per agent, which removes all of the user, project
and local files together [3]. A `SubagentStart` hook is matched by
agent type and reaches the built-in agents as well [2] [5]. The
attached note of 2026-10-03 records that the project's reviewers
carry the whole always-loaded file and that `omitClaudeMd` is unused;
a listing added by file would be carried by them too. A lead, not a
finding.

The documentation offers its own instrument for the two things it
leaves unsaid of an import. `InstructionsLoaded` fires for every
instruction file with a reason, `include` for an import and `compact`
for a reload after compaction, and names the importing file [2]† [5];
`/context all` lists what loaded under Memory files [1]. A trial that
logs the event through one compaction would settle whether an
imported file returns. Whether the event fires inside a subagent was
not found.

On Windows a plain-text hook may print more than its script wrote.
The guide says of hooks: "Git Bash and some configurations ... still
source your profile, and anything the profile prints reaches stdout
ahead of your hook's JSON" (Shell profile output before the JSON)
[5]. For a hook that returns plain text the profile's lines would, by
the agent's inference, be added to the context with the listing and
count against the cap.

A file of its own does not lengthen CLAUDE.md in the vendor's count:
an import and a rule file are each "a separate file" for the
recommended length, with a combined limit beside it whose size is not
stated [1]. A hundred lines in an imported file are therefore judged
as a file of a hundred lines; what they add to the combined warning
cannot be told from the page.

## Not found

- No sentence that names an import among what is re-injected after
  compaction or among what a subagent loads. Looked for on the memory
  page, the context-window page, the subagents page, the features
  overview, the caching page and the page on debugging configuration.
  The statements name CLAUDE.md, the hierarchy, and unscoped or
  project rules.
- No statement on a generated or a gitignored file as the target of
  an import, on an import whose file is missing, or on whether the
  stripping of HTML comments applies to imported files. The errors
  page speaks only of a file "that exists" and is withheld by a read
  restriction.
- No statement that the output of a `SessionStart` hook reaches a
  non-fork subagent, and none on whether `SessionStart` or
  `SubagentStart` hooks run for a fork. Looked for in both sections
  of the hooks reference and on the subagents page.
- No statement on what a subagent's own compaction re-injects: the
  section on a subagent's auto-compaction covers the trigger and the
  log entry only; the one sentence found is the hook's, in F10.
- No statement on the order, at launch, between the loading of
  instruction files and the running of `SessionStart` hooks, and so
  none on whether a hook could remake a file that the same launch
  then loads. The reference says only that skill discovery "normally
  runs before SessionStart hooks finish".
- No statement on whether a synchronous `SessionStart` hook's text is
  skipped on resume when the transcript already holds it.
- No statement that CLAUDE.md, rule files or imports inside the
  working directory wait for the workspace trust dialog: the table of
  what runs before a folder is trusted lists hooks, allow rules and
  MCP servers, not instruction files.
- No size for the "combined limit at session start", and no per-file
  limit stated for an unscoped rule at launch apart from the 4 MiB
  said of CLAUDE.md files.
- No guidance that names a size for a hook's context other than the
  cap, and no statement or measurement of whether the model follows
  context added by a hook as well as context loaded from a file.
- No maintainer's word on the two user reports of F5, and no change
  note read that says the behaviour they describe was changed.
- Read in part only: the errors page, of whose 655,058 characters the
  first 100,000 and the last 100,000 were read. Not opened, so not
  claimed here: the settings reference, the command-line reference,
  the page on non-interactive use, the glossary entry on the system
  reminder, the tools reference, and the older issue the two reports
  were closed as duplicates of.

## Options

**A. A generated file, imported by one `@` line in CLAUDE.md.** For:
loads whole at launch as part of the file that names it; the line in
CLAUDE.md shows a reader what is loaded; the path resolves from the
importing file, so the listing may lie anywhere inside the working
directory; nothing to approve there; no cap short of 4 MiB. Against:
its return after compaction and its arrival in a subagent rest on
implication, not on a sentence; it is a derived file that must be
remade when a script changes and checked for staleness; the session
keeps the copy read at its start; it is paid with every request and
by every subagent that loads the instruction files.

**B. A generated file as a rule without `paths` under
`.claude/rules/`.** For: the one form named in all three statements,
at launch, after compaction and in a subagent; nothing to approve.
Against: the place is fixed, and it loads without any line in
CLAUDE.md naming it, so what is loaded is no longer visible in one
file; the directory would be a second home for always-loaded text,
which the attached note of 2026-10-03 lists as untried in the
project; the same points on derivation and cost as A; and the user
report that rules did not reach a subagent bears on this form
directly [16].

**C. A hook at `SessionStart` that prints the listing.** For: made at
every start, resume, `/clear` and, without a matcher, at every
compaction, so never older than the session's last start; no derived
file in the repository. Against: capped at 10,000 characters, and
over the cap it turns without notice into a pointer; it is a message
of the conversation, summarised at compaction and possibly present
twice after a resume; it does not reach a subagent without a second
hook at `SubagentStart` returning JSON; it waits for workspace trust
and can be switched off by settings; it runs a process before the
first prompt of every session; the vendor's own advice is to prefer
CLAUDE.md for content that does not change.

**D. A file for the main conversation, a `SubagentStart` hook only
where a subagent must have the listing and skips the files.** For:
each part does what the documentation states of it; the reach into
subagents is chosen by agent type. Against: two mechanisms and two
places that say where the listing comes from; needed only if a
built-in agent or an agent with `omitClaudeMd` is to run scripts.

## Relevance to this project

The recommendation is a file loaded by the harness, option A or B,
and against the hook as the carrier. It rests on four things. First,
the file forms stand in the layer that is re-read from disk at
compaction, while a hook's output is conversation and is summarised
(F4, F9); the project's working conversations are long, as the
attached note of 2026-10-03 records. Second, the hook has a cap that
a listing of about a hundred lines comes near, and its failure over
the cap is silent and takes the very form the project's trial found
wanting (F8). Third, a subagent receives the files by the
documentation's statement and the hook's output only through a
second hook (F5, F10). Fourth, the vendor says in three places that
unchanging content belongs in CLAUDE.md and a hook's context is for
state (F13). It is chosen against C because every one of the
opposites the card's disconfirming query looked for was found on the
hook's side, and what the hook gives in return, a listing never
older than the session's start, can be had for a file by remaking it
when a script changes and checking it in the project's own tests.
These weighings are the agent's own.

Between A and B the documentation is firmer for B, the rule file,
which is named at launch, at compaction and for subagents. The agent
would still start with A, the import: it is one visible line in the
file the project already has, the listing can lie where the project
wants it, and the two points on which the import is not named can be
settled in one trial with `InstructionsLoaded` and `/context all`,
with B as the fallback if the import does not return after
compaction. That preference is the agent's own and turns on how much
the project values one visible home for always-loaded text.

Three things the findings add to the design whatever the form, each
the agent's inference. The listing will be carried by every custom
subagent that loads the instruction files, the reviewers among them,
unless `omitClaudeMd` is set for them; that is a cost to decide, not
a defect. The listing in a session is as old as the session's start
or last compaction, so a script added mid-session is not in it. And
the vendor's target of 200 lines is per file and is advice, not a
limit; the listing as its own file does not break a limit, but every
line of it is sent with every request and, in the vendor's words,
takes a little of the model's attention on every task.

What is not known and would change the recommendation: whether an
imported file is in fact re-injected after compaction and received
by a subagent on the version the project runs, against the reports
of May 2026; and whether a listing that stands in context is acted
on where a line pointing at a command was not. Both are a trial in
the project; no source measured either.

Consult when: the listing of scripts is put into context and the
carrier is chosen; a hook at the start of a session is proposed for
any content; something must reach the reviewers or another subagent
from the start; a rule file under `.claude/rules/` is considered;
context seems lost after compaction or after a resume; an import
does not load or a file is to be imported from outside the working
directory; a hook's output nears 10,000 characters.

## Sources

1. "How Claude remembers your project", Claude Code documentation,
   Anthropic. Undated; read 2026-12-04; the newest version it names
   is v2.1.309. https://code.claude.com/docs/en/memory.md Primary.
   Raw text, in full. Original.
2. The hooks reference of the Claude Code documentation, Anthropic
   (the page's title was not captured). Undated; read 2026-12-04; the
   newest version named in the parts read is v2.1.296.
   https://code.claude.com/docs/en/hooks.md Primary. 299,787
   characters, read in three parts. Characters 0 to 100,000 through
   the fetch's model, asked for these passages word for word: Exit
   code output, Exit code 0, Exit code 2 behavior per event, JSON
   output, Add context for Claude, Hooks in skills and agents, the
   `/hooks` menu and the disabling of hooks. Characters 100,000 to
   200,000 through the fetch's model, which copied the sections
   SessionStart and InstructionsLoaded in full. Characters 200,000 to
   the end as raw text, of which were read in full SubagentStart,
   PreCompact, PostCompact, the limitations of asynchronous hooks and
   Security considerations, and elsewhere the lines matching a
   search. Original.
3. The subagents page of the Claude Code documentation, Anthropic
   (the page's title was not captured). Undated; read 2026-12-04; the
   newest version named in the parts read is v2.1.314.
   https://code.claude.com/docs/en/sub-agents.md Primary. 114,531
   characters. Characters 0 to 100,000 through the fetch's model,
   asked for these passages word for word: What loads at startup, the
   row on `omitClaudeMd`, the head of Auto-compaction, Resume
   subagents. Characters 100,000 to the end as raw text, in full: the
   rest of Auto-compaction, Fork the current conversation, the
   examples. Original.
4. "Explore the context window", Claude Code documentation,
   Anthropic. Undated; read 2026-12-04; names v2.1.304.
   https://code.claude.com/docs/en/context-window.md Primary. Raw
   text, in full. Original.
5. "Automate actions with hooks", Claude Code documentation,
   Anthropic. Undated; read 2026-12-04.
   https://code.claude.com/docs/en/hooks-guide.md Primary. Raw text
   returned whole; read partially: in full the sections Re-inject
   context after compaction, How hooks work, Filter hooks with
   matchers, Configure hook location and Limitations and
   troubleshooting, and elsewhere the lines matching a search for the
   session-start event, compaction, trust, stdout and subagents.
   Original.
6. "Extend Claude Code", Claude Code documentation, Anthropic.
   Undated; read 2026-12-04.
   https://code.claude.com/docs/en/features-overview.md Primary. Raw
   text, in full. Original.
7. "How Claude Code uses prompt caching", Claude Code documentation,
   Anthropic. Undated; read 2026-12-04; names v2.1.290.
   https://code.claude.com/docs/en/prompt-caching.md Primary. Raw
   text, in full. Original.
8. "Configure permissions", Claude Code documentation, Anthropic.
   Undated; read 2026-12-04.
   https://code.claude.com/docs/en/permissions.md Primary. Raw text
   returned whole; read partially: in full the sections Project allow
   rules and workspace trust, When your local settings file needs
   trust and What runs before you trust a folder, the head of the
   page with the table of the permission system, and elsewhere the
   lines matching a search for CLAUDE.md, rules and imports.
   Original.
9. "Manage costs effectively", Claude Code documentation, Anthropic.
   Undated; read 2026-12-04; names v2.1.305.
   https://code.claude.com/docs/en/costs.md Primary. Raw text, in
   full. Original.
10. "Best practices for Claude Code", Claude Code documentation,
    Anthropic. Undated; read 2026-12-04.
    https://code.claude.com/docs/en/best-practices.md Primary. Raw
    text returned whole; read partially: in full the sections Keep
    CLAUDE.md short, Scope rules to one part of the codebase, Know
    what subagents cost and Keep cost and context down, and elsewhere
    the lines matching a search. Original.
11. "Set up Claude Code in a monorepo or large codebase", Claude Code
    documentation, Anthropic. Undated; read 2026-12-04.
    https://code.claude.com/docs/en/large-codebases.md Primary. Raw
    text, in full. Original.
12. "Debug your configuration", Claude Code documentation, Anthropic.
    Undated; read 2026-12-04; names v2.1.326.
    https://code.claude.com/docs/en/debug-your-config.md Primary. Raw
    text, in full. Original.
13. "Error reference", Claude Code documentation, Anthropic. Undated;
    read 2026-12-04; the section read names v2.1.292.
    https://code.claude.com/docs/en/errors.md Primary. 655,058
    characters; read partially, through the fetch's model: characters
    0 to 100,000, which hold nothing on the question but a table row,
    and characters 555,000 to 655,000, from which the section
    Instruction file not loaded was quoted word for word. Original.
14. "Steering Claude Code: CLAUDE.md files, skills, hooks, rules,
    subagents and more", the Claude blog, Anthropic, under a staff
    byline. 2026-06-18, dated by the page as the fetch reported it.
    https://claude.com/blog/steering-claude-code-skills-hooks-rules-subagents-and-more
    Primary; a vendor's article on its own product, linked from [6].
    Summarised fetch with short quotations; the fetch declined longer
    ones and did not reproduce the comparison table. Original.
15. "@-imports in CLAUDE.md not expanded in subagent context (Agent
    tool): docs say they are loaded at launch", issue 58940 of the
    Claude Code issue tracker, a user report. Opened 2026-05-14,
    closed as a duplicate 2026-05-17, dated by the page as the fetch
    reported it.
    https://github.com/anthropics/claude-code/issues/58940 Primary
    for what the reporter observed; a practitioner claim, no
    maintainer's answer. Summarised fetch. Original; found through an
    aggregator's copy, which is not cited.
16. "Subagents don't inherit .claude/rules/*.md auto-loaded context —
    'always-on' rules silently skipped", issue 61467 of the Claude
    Code issue tracker, a user report on version 2.1.148. Opened
    2026-05-22, closed as a duplicate 2026-05-26, dated by the page
    as the fetch reported it.
    https://github.com/anthropics/claude-code/issues/61467 Primary
    for what the reporter observed; a practitioner claim, no
    maintainer's answer. Summarised fetch. Original; found through an
    aggregator's copy, which is not cited.

Of the project, read from disk in this run: the packet and the two
attached notes, whole. Nothing else.

## Opened and not used

None. Every page opened is cited above.

## Search record

Queries, in order:

1. Claude Code CLAUDE.md imports rules SessionStart hook context
   compaction subagent: returned the memory page [1] and the vendor's
   article [14] beside practitioner posts; the result summary named a
   disagreement on whether CLAUDE.md is re-read after compaction,
   which the documentation settles in F4.
2. Disconfirming: SessionStart hook output capped 10,000 characters
   not added to context after compaction: returned user-filed reports
   on an aggregator of the vendor's issue tracker, on output over the
   cap and on a hook matched to `compact` whose context did not
   arrive, and practitioner posts. None opened; nothing is claimed
   from them.
3. Disconfirming: CLAUDE.md @import not loaded in subagent
   omitClaudeMd external import approval declined: returned further
   reports on the same aggregator; the two that bear on the card were
   opened at the vendor's own tracker, [15] and [16].

The other pages were not found by search: the packet named the memory
page, the hooks reference, the hooks guide and the subagents page,
and the rest were reached by the links those pages carry (the
context window, the features overview, caching, permissions, costs,
best practices, large repositories, debugging configuration, the
error reference).

Pages opened: sixteen, in twenty-five fetches. In order: [1], [2],
[3], [4], [5], [6], [8], [9], [7], [13], [10], [11], [14], [12],
[15], [16]. The hooks reference was fetched five times and the
subagents page five times, for their later parts and for passages
asked word for word, one of those fetches returning a summary with
nothing usable; the error reference twice.

What the disconfirming query found. The expectation holds: an
imported file loads whole at launch [1], the root CLAUDE.md it is
part of is re-read from disk after compaction [1] [4], and what a
hook prints at the start of a session is added to the context [2]
[5]. Of the opposite: an import that is not passed to a subagent was
found by documentation for three built-in agents and for any agent
with `omitClaudeMd` [3], and by one user report whose case differs
from the card's [15], with a second report on rules [16]; an approval
that may be refused was found for an import leading outside the
working directory only, the refusal being final [1]; hook output is
capped, at 10,000 characters with no setting [2]; it is not shown to
the user only, the reverse holds, the model sees it and the interface
does not [2]; it is dropped at compaction in the sense that it is
summarised with the conversation, and returns only through a hook
that runs for `compact` [4] [5]; and guidance against loading a list
of this size at launch was found as the target of 200 lines per file
and the advice to keep the file to what every session needs [1]
[10], with no figure that a hundred lines in a file of their own
would break.

Why the run ended: the card's stop rule was met, each of the four
forms having a statement from the vendor's documentation on loading,
compaction and subagents or being said under Not found to have none;
and the opening budget, one page past its upper mark of fifteen.
