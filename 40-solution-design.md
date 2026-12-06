---
version: 0.99
status: draft
project: forge
audience: whoever realises the solution, a person or an agent
---

# Forge of Thought — Solution design

A proposal, handed over to Claude. The items of 0.1 are a one-off move
(THR.0520, step 4): they stand here as the solution stood in the intent
at 4.55, no choice in them is new, and what they say of a file, a
research note or an open thread beyond the intent was read from that
file by Claude on 2026-10-04. Every item added since carries a date of
its own and names its choices. Every choice below is one the intent
recorded, save where an item says the judgement is Claude's. Where the
intent and its history give no reason for a choice, the item says the
reason is not recorded, and none is invented; where a `Choice` names no
cost, the intent records none. The principal has not judged the design
whole; SOL.0170 he judged on 2026-10-04 (THR.0520, step 5).

This design is the architecture of the forge. The forge cannot yet be
built from its artefacts alone, as POS.1400 asks: the detail of every
part is in the file that realises it, named in `Where`, and the forge
has no technical specification. Whoever rebuilds the forge today needs
the intent, this design and the files of the engine together. A clause
of an older item that cites an item marked "Not built" is not built
either and is built with it: the mark stands once, on the item that owns
the part, and the release's walkthrough turns it over (SOL.0530).

## How the parts work together

The forge is not a program. It is a set of instructions that Claude Code
reads, with deterministic work kept at its edge in scripts. Five ideas
carry it.

One always-on core and everything else read when its situation
arises. `CLAUDE.md` is loaded into every session and every subagent;
a command, a definition, a contract or a template is a file read
when it is invoked. What must hold through a long conversation is
repeated by a hook at every prompt.

State lives in Markdown files of the project, never in the
conversation and never in the assistant's memory. A project is a
directory: the artefacts of the chain, their history logs, the
ledger, the records of the reviewers and the resources.

Isolation is bought with subagents. A reviewer, a check and a render
each run in a subagent that sees the files it is given and never the
working conversation, on the one session model, but for the
exceptions of SOL.0600.

Git, the conversion of documents and the hook are scripts. The
scripts are the door to a write of git; reading git is open, and the
hook holds the line between the two, putting the few commands that
finish the step of a conflict to the principal (SOL.0520, SOL.0840).

Every file has a way of merging and the forge tells git which
(SOL.0730): composed text and the record files merge as text, a
conflict in a record file two tails kept both; derived state is made
at read time and never kept in git, or made only on main and taken as
ours at a merge; immutable files never conflict. Where git leaves a
conflict, Claude lays both sides out and the principal decides
(SOL.0840); the forge still merges nothing itself.

The main courses of events. A round of work: `/forge <state>` reads
the definition of the target artefact, the conversation runs by the
working methods, and one write at the round's end changes the
artefact, appends the records to its history and brings the ledger
current. A review: `/critique`, `/challenge` or `/check` launches
one isolated agent, its report is filed with IDs, the findings are
settled by walkthrough and written in one round. A render: `/render`
generates the Markdown in an isolated subagent from a recipe and its
inputs and writes the provenance; `/publish` makes the designed file
from the render as it lies on disk. Persistence: `/save` runs the
check `light`, unless `--quick`, and commits and pushes through `forge-save`; `/release`
runs its checks, settles them, regenerates the README and the release
notes and then saves with the release message and tag. The release writes the state render
(SOL.0530).

Deliberately not designed here: the wording and the steps of each
command, definition, contract, template and script, which are that
file's; how an artefact is found, which is its definition's; anything
beyond the files the forge makes. No part answers POS.0600, POS.0780, POS.0980, POS.1380 and POS.1780: they state a name, a direction, a
boundary kept by hand or an order of work.

## Parts

### The instruction layer
- **SOL.0010 The universal core.** `CLAUDE.md` in the engine root
  carries what must hold in every session and for every subagent:
  the roles, the prime directives, the working methods in short, the
  chain, persistence, versioning, the ID scheme, the reviewers and the
  ledger. Of what is needed only at a moment it carries one sentence
  with the path and the moment (SOL.1060), and its text is sorted into
  three parts by marks that are not loaded (SOL.1070). A rule of one
  artefact is not here but in that artefact's definition (SOL.0120).
  Realises: POS.0005, POS.0010, POS.0020, POS.0030, POS.0040,
  POS.0050, POS.0060, POS.0070, POS.0150, POS.0170, POS.0190,
  POS.0200, POS.0220,
  POS.0230, POS.0300, POS.0320, POS.0330, POS.0430, POS.0510,
  POS.0860, POS.0880, POS.0890, POS.0900, POS.0910, POS.1080,
  POS.1030, POS.1160, POS.1210, POS.1370, POS.1410, POS.1460,
  POS.1470, POS.1480, POS.2110, POS.2120, POS.2130. Choice: no real
  alternative, Claude's judgement, the intent records none: it is
  the file Claude Code loads into every session;
  what it costs is its size, said in characters as loaded (POS.2110).
  Where: `CLAUDE.md`.
- **SOL.0020 The instance facts.** `CLAUDE.local.md` stands at the
  engine root: gitignored, created from `templates/CLAUDE.local.md`
  and filled by `/setup` on a new machine (SOL.0150). The root is
  where Claude Code looks for it. The git identities are SOL.0550's.
  The session model lives in
  `.claude/settings.local.json`, gitignored (SOL.0600). `CLAUDE.md`,
  Isolated reviewers, which every reviewer contract cites, forbids
  instance facts in a report.
  Realises: POS.0950, POS.0060, POS.0005. Choice: one gitignored
  file at the root against instance facts in the engine's own files;
  the cost is that the file reaches the reviewers, so it must stay
  small and harmless. Where: `CLAUDE.local.md`,
  `templates/CLAUDE.local.md`.
- **SOL.0030 The per-prompt hook.** The harness's `UserPromptSubmit`
  hook adds context at every prompt; the engine's
  `.claude/settings.json` carries one such hook. It prints two lines on
  the walkthrough, the one-item rule itself, since 2026-09-27 with the
  verdict line that closes a proposition, and a pointer to
  `.claude/skills/walkthrough/SKILL.md` for the full shape when a
  walkthrough or an interview runs, and five lines of conduct, the
  principal's rules, worded in `scripts/hook-walkthrough.py`. The line
  on the forge's scripts carries the pointer to their index,
  `.claude/reference/scripts.md`, to be read where it is not in the
  conversation yet, before anything else is done (SOL.1050). The hook's
  command is anchored at the project root: `.claude/settings.json`
  invokes it in exec form, `python` with
  `${CLAUDE_PROJECT_DIR}/scripts/hook-walkthrough.py` as its one
  argument. A relative path is resolved against the session's working
  directory, not the engine root; the placeholder always names the root
  the session started in, and the exec form hands the path to the
  program without a shell. Realises: POS.1170, POS.0850, POS.2100.
  Choice: a hook
  that repeats the rule against trusting text loaded once; the cost is
  that a hook is context and not enforcement. The gate that would
  enforce the lines of conduct is open, THR.0400, its git half built
  (SOL.0520). Where: `.claude/settings.json`,
  `scripts/hook-walkthrough.py`.
- **SOL.0040 The walkthrough skill.** The shape of the walkthrough
  and of the elicitation interview lives in
  `.claude/skills/walkthrough/SKILL.md`, read whenever a walkthrough
  or an interview runs; `CLAUDE.md` carries the rule in short and
  the pointer, and the hook repeats the one-item rule at every
  prompt (SOL.0030). The skill is not a command. What `reject`,
  `park` and `obsolete` write is this skill's; what `accept` writes
  is the skill of the command that produced the list, `critique`,
  `challenge` or `check`.
  Realises: POS.0850, POS.0870. Choice: always-on is one sentence
  and a pointer, the detail a file read when its situation arises,
  against the whole method in `CLAUDE.md`; the first instance of the
  pattern of POS.2110. Where:
  `.claude/skills/walkthrough/SKILL.md`.
- **SOL.1060 The files read on demand.** `.claude/reference/` holds
  what Claude needs at a moment and not in every message: the table of
  commands (`commands.md`), the table of prefixes (`id-prefixes.md`),
  the layout of the engine's root (`repository-layout.md`) and of a
  project (`project-layout.md`), the table of document kinds
  (`document-kinds.md`), what holds only while the forge is developed
  (`development.md`) and the index of the scripts (`scripts.md`,
  SOL.1050). Each is named by one sentence of `CLAUDE.md` with the
  moment it is read at, but for the index of the scripts, which the
  per-prompt hook names. The path is written as text and never as an
  import, which would load the file with `CLAUDE.md`. A file moved
  there stands word for word as it stood, and whoever read it in
  `CLAUDE.md`, a check, the manual, a page of the documentation, is
  repointed in the same step. Realises: POS.2110. Choice: a file read
  on demand against a skill that is no command, whose description can
  fall out of the list where a sentence of `CLAUDE.md` cannot; against
  a rule loaded with a kind of file, not tried in an isolated agent or
  after a compaction; against an import, which saves no context. The
  cost: the file is read by Claude's own act. That it is reached for
  unasked was tried for the table of prefixes and for the layout of a
  project, in new sessions and by isolated agents; for the other files
  it is not tried (THR.1040 for `development.md`). Where:
  `.claude/reference/`, `CLAUDE.md`.
- **SOL.1070 The marks of the parts.** A part of `CLAUDE.md` is opened
  by a hidden comment, `<!-- part: AI engine -->`,
  `<!-- part: framework -->` or `<!-- part: development -->`, on a line
  of its own from the first column, above the text it opens and under
  the heading where it opens a section, and only where the part
  changes; a legend in a comment under the title says what the marks
  are. Claude Code strips a comment that opens at the first column
  before the file is loaded, so marks and legend cost no context. A
  mark stands under a heading and not above it because
  `scripts/docs_map.py` cuts a section from its heading to the next. An
  item of a list holds one part, since a mark cannot stand inside an
  item. The engine map keeps the part of every standing piece as its
  target layer, and an update of the map verifies that the mark in the
  file and the layer in the map say the same
  (`work/engine-map.spec.md`). Realises: POS.2120. Choice: marks in the
  one file against the file cut in two with an include, which loads
  with the file that includes it and saves nothing
  (`research/2026-11-14-anvil-carrying-layers/02-always-on.claude.md`);
  against an ID on every rule, put off until something needs to cite
  one rule alone. The cost: the stripping is the harness's behaviour
  and not the forge's; tried in a session without tools and in an
  isolated agent, not after a compaction and not late in a long
  session. Built 2026-12-05. Where: `CLAUDE.md`,
  `projects/forge/work/engine-map.spec.md`.

### The commands
- **SOL.0100 Commands are skills.** Every command lives as
  `.claude/skills/<name>/SKILL.md`. The state files of `/forge` and
  the genre files of `/recipe` are supporting files of their
  dispatcher (`.claude/skills/forge/states/<state>.md`,
  `.claude/skills/recipe/genres/<genre>.md`): read by path,
  registered as nothing, carrying a description and no registration
  field. The reviewers' contracts (SOL.0300) are skills of the same
  directory, not user-invocable. "Command" stays the word for what
  the user invokes by slash; "skill" names the file shape, commands
  and contracts alike. A skill shadows a command of the same name,
  so a migration is whole, never partial. Every `argument-hint` is
  quoted: a front-matter with CRLF line endings and an unquoted hint
  of two bracketed items fails to parse, and the harness then shows
  the body's first line as the description. No context gain: a
  command's body and a skill's alike load only when invoked, so
  what is always loaded (POS.2110) is untouched.
  Realises: POS.0580, POS.0770, POS.1070. Choice: skills
  against command files. Grounds, how Claude Code behaves, worked
  out by Claude: custom commands have been merged into skills, a
  command file and a skill of one name create the same `/name` and
  work the same way, existing command files keep working, skills are
  the recommended form, and a skill adds what this layer wants,
  supporting files without registration, `context: fork` with an
  agent type (set aside, SOL.0330) and named `arguments`. Decided
  2026-09-06. Where: `.claude/skills/`.
- **SOL.0110 The guard against starting a command unasked.** No
  command of the forge carries `disable-model-invocation`: every
  skill is model-invocable, and the commands POS.1090 names as
  guarded start only on the principal's word, invoked as skills
  through the harness's Skill tool, never replayed from their
  definition by hand. The descriptions of all commands stay in the
  always-on context.
  Realises: POS.1090. Choice: conduct and the git wall (SOL.0520)
  against the harness's field, which led to the commands being
  mimicked outside the skill. Decided
  2026-11-03. Where: `.claude/skills/<name>/SKILL.md`.
- **SOL.0120 The `/forge` dispatcher and the definitions.** A thin
  dispatcher plus one definition file per target state, each declaring
  its own inputs: a future layer is added by one file and the dispatcher
  stays untouched. Bare, the dispatcher reports the state map of a
  project, the staleness of renders among it; the map ends with the
  state against the origin (SOL.0780) and refuses a project of the shape
  before the migration (SOL.0800). The Terms section is in
  `templates/assignment.md`. When an artefact is complete is the Aim of
  its definition. When a challenge of the intent and of the solution
  design is offered is its definition's, under Instruments; the
  definitions of the brief and of the assignment name none. Realises:
  POS.0580, POS.1300, POS.1310, POS.1320, POS.1330, POS.1340, POS.1350,
  POS.1360, POS.1390, POS.1400, POS.1420, POS.0100, POS.0130, POS.0140,
  POS.0210, POS.0240, POS.0250, POS.0260, POS.0280, POS.0290, POS.0450.
  Choice: a dispatcher with state files against one command per verb;
  what else it was chosen against is not recorded. Whether `/forge` and
  `/recipe` are one dispatcher or two is open, THR.0460. Where:
  `.claude/skills/forge/SKILL.md`,
  `.claude/skills/forge/states/brief.md`,
  `.claude/skills/forge/states/intent.md`,
  `.claude/skills/forge/states/assignment.md`,
  `.claude/skills/forge/states/brd.md`,
  `.claude/skills/forge/states/user-stories.md`,
  `.claude/skills/forge/states/solution-design.md`,
  `templates/brief.md`, `templates/intent.md`, `templates/thread.md`,
  `templates/assignment.md`, `templates/brd.md`,
  `templates/user-stories.md`, `templates/solution-design.md`.
- **SOL.0130 The `/recipe` dispatcher and the genres.** The same shape
  as SOL.0120: a thin dispatcher plus one definition file per genre, the
  genre's skeleton in `templates/recipe-<genre>.md`. The genre
  `presentation` has its interview in
  `.claude/skills/recipe/genres/presentation.md` and its render is
  turned into a PowerPoint file by SOL.0430. The genres are the files of
  `.claude/skills/recipe/genres/`, one per genre, listed nowhere else
  (POS.1080, POS.1530), each invoked as `/recipe <genre>`. The genre
  `screenplay` has its interview in
  `.claude/skills/recipe/genres/screenplay.md` and its skeleton in
  `templates/recipe-screenplay.md`; its checklist asks, beyond the
  presentation's audience, purpose, inputs, dramaturgy, vocabulary and
  what must not appear: the sessions and the beats pinned by their
  times, what the viewer leaves with, what is shown in full, the rules
  of the quotes, the languages and the pace, the format (`video` or
  `html-player`) and, for `html-player`, whether the file goes out to
  the engine's `docs/videos/` by `output:` (POS.1540). Realises:
  POS.0770, POS.1000, POS.1530. Choice: no real alternative once
  SOL.0120 stood, Claude's judgement, the intent records none. Where:
  `.claude/skills/recipe/SKILL.md`, `.claude/skills/recipe/genres/`,
  `templates/recipe.md`, `templates/recipe-<genre>.md`.
- **SOL.0140 The manual.** `/man` reads the forge's own definitions
  and prints them; the alias `/manual` is a second skill whose whole
  body invokes the first, since a skill has no alias field. A
  question in free words is routed by the documentation's index,
  `docs/README.md`, where every page carries the one question it
  answers: the pages chosen are read in the run and the answer is
  composed from them in plain sentences, the paths named once at
  the end. The Articles section of the index is no page and nothing
  is chosen from it. With `--deep` before the question the answer
  takes a second part under a line of its own, how the thing works
  in general, read from `docs/articles/behind-the-forge.md` and from
  nowhere else: its headings first, then the part that answers,
  never the whole; a figure or a claim keeps the reservation the
  article gives it, its mark of evidence, the model and the date
  where the article names them, and the number of its reference with
  the line of the article's References; where the article has
  nothing on the question, the second part is one line saying so.
  Without the switch the answer closes with one line naming it, and
  so does the overview of the bare command. On a command or a method
  the switch changes nothing, and that is said. Realises: POS.1190,
  POS.1070, POS.1370. Choice: the index
  as the router rather than a search over the skills, since a page
  is written for the reader and carries its question, a skill is
  written for Claude; the pages read in the run rather than answered
  from the context, since an answer from memory is the risk
  THR.0680 named; no alternative for the alias; a switch rather than
  the second part at every question, at the price that a reader must
  know it, which the closing line pays, and rather than the model
  judging when the article meets the question; the article named by
  its path rather than found through the index, there being one. Of
  these the principal judged the switch; that the article is read on
  the switch alone, the closing line and what the switch does on a
  command are Claude's choices on a hand-over, not yet judged by the
  principal. Where:
  `.claude/skills/man/SKILL.md`, `.claude/skills/manual/SKILL.md`,
  `.claude/reference/commands.md`, `docs/README.md`,
  `docs/articles/behind-the-forge.md`.
- **SOL.0150 The first run.** `/setup` fills `CLAUDE.local.md` from its
  template and creates `.claude/settings.local.json` with the session
  model, and offers the forge's status line once (SOL.1030). It closes with the git identity: it asks for the hosts the user
  pushes to and a name and an e-mail for each, and offers to write them
  through `scripts/forge-config.py`: per host `--identity`, the two
  `includeIf` stanzas written by `git config --global` into the file git
  reads, each with `path = .gitconfig-<host>` relative to that file, the
  identity file beside it created with its `[user]` when missing; then
  `--guard`, the global `user.useConfigOnly = true`. An existing key is
  reported and left; a stanza or an identity file that differs is
  reported, and `--replace` offered apart. Where a global `user.name` or
  `user.email` survives, `/setup` says the guard only bites once it is
  removed and offers `--guard --unset-identity`, again only on the
  user's word. Declined, the commands are printed for the user to run by
  hand. The user's global git configuration is the one thing `/setup`
  changes outside the engine, and only through the script. It also
  registers the merge driver `ours` and the git settings it needs through the
  same script (SOL.0740), and writes `author: <handle>` into `CLAUDE.local.md`, the
  author of every record he decides (templates/history.md). On an
  instance made before the `Author` line existed `/setup` offers the
  lines the template has and the file lacks, written on the user's word,
  never touching what is there. Realises: POS.1050, POS.0950. Choice:
  through `git config --global` against a path named by the forge, which
  moves with HOME on a domain machine; against `GIT_CONFIG_GLOBAL` set by
  `/setup` (a change to the user's system) and the registration per
  repository (it reverses SOL.0740) (THR.0720). Built 2026-10-23.
  Where: `.claude/skills/setup/SKILL.md`,
  `scripts/forge-config.py`, `templates/CLAUDE.local.md`,
  `.claude/settings.local.json`, `scripts/forge-status.py`.
- **SOL.1030 The status line.** `scripts/forge-statusline.py` is run
  by Claude Code at every refresh with the session's JSON on stdin and
  prints the two lines its header names. The project and the thread
  come from the `/forge` and `/thread` commands the user typed, as the
  session's transcript holds them, read from where the last refresh
  stopped; the threads through `forge_docs.thread_files`, git through
  `forge_repos`; its caches lie in the system temp directory. `--on`
  and `--off` write the `statusLine` key of the engine's
  `.claude/settings.local.json`, or of the file `--settings` names,
  and leave every other key; a status line of the user's own is left
  and said, replaced with `--replace` only and said back. `/setup`
  offers `--on` once; a request in words runs the same command.
  Tests: `tests/test_forge_statusline.py`. Realises: POS.2090.
  Choice: the transcript read, against a hook writing the project per
  session (a second mechanism in the settings) and against a step in
  every command (the same step in many skills, the session's ID not
  known to Claude); the commands typed only, against the paths of the
  scripts Claude runs, for a first version (THR.0970). Built
  2026-11-29.
  Where: `scripts/forge-statusline.py`,
  `tests/test_forge_statusline.py`, `.claude/skills/setup/SKILL.md`,
  `.claude/settings.local.json`.
- **SOL.0160 A project is born or brought in.** `/new-project` scaffolds
  a project by its kind from `templates/`, asks for the founding brief
  and hands it to the procedure of `/forge brief`, which creates
  `00-brief.md`. `/import-project` calls `scripts/forge-clone.py`, which
  clones into `projects/<repository name>`; a nonconforming name is
  fixed by renaming the directory afterwards. `/spinoff` creates files
  only. None of them touches git beyond the clone. `/new-project`
  validates the slug, and creates the project file, `.gitattributes` and
  `threads/` (SOL.0670, SOL.0730, SOL.0720); `forge-clone` reads the
  project file for the kind and the language. Realises: POS.0110,
  POS.0610, POS.0940, POS.0960, POS.1060. Choice: no real alternative
  recorded. Where: `.claude/skills/new-project/SKILL.md`,
  `.claude/skills/import-project/SKILL.md`,
  `.claude/skills/spinoff/SKILL.md`, `scripts/forge-clone.py`,
  `templates/`.
- **SOL.0170 A new kind of artefact.** `/new-artefact <name>` is a
  skill written in the seven blocks of a definition and guarded like
  every command that writes (SOL.0110). It makes no file by a
  script. The pair starts from the skeleton
  `templates/artefact-definition.md` for the definition; a template
  has no skeleton, each differing whole. Beside the pair it touches
  the forge intent and this design through their own definitions,
  the row of a new prefix in `.claude/reference/id-prefixes.md`, the
  calibration
  of the critic's contract and, where one is decided, a persona file
  from `templates/challenger-definition.md`. The rosters need
  nothing: `/forge`, `/man` and the README read the definitions from
  disk.
  Realises: POS.1430, POS.0700. Choice: a command of its own against
  a state of `/forge`, which works an artefact of one project while
  this changes the engine; the cost is one more command and one more
  row of the Commands table. A skeleton of the definition against
  the definitions on disk as the only models: a skeleton carries no
  content to copy; the cost is one more file to change with
  POS.1310. Where: `.claude/skills/new-artefact/SKILL.md`,
  `templates/artefact-definition.md`.
- **SOL.1020 A new reviewer.** `/new-reviewer <kind> <name>` is a
  skill written in the seven blocks of a definition, as
  `/new-artefact` is (SOL.0170), and guarded like every command that
  writes (SOL.0110). It makes no file by a script. The kind is the
  word the files of a kind already carry, `critic`, `challenger` or
  `check`: the agent file is `.claude/agents/<kind>-<name>.md`, its
  skeleton `templates/<kind>-definition.md`, its contract the skill
  `<kind>-contract` (SOL.0300), so the command needs no table to
  turn one name into another. It reads every reviewer on disk, of
  all three kinds, since a Lens names its neighbours' concerns
  across the kinds. Beside the file it touches the forge intent and
  this design through their own definitions and, where the principal
  decides, the Lens of a neighbour, what a save or a release runs
  and offers, and the Instruments of the definition of the artefact
  the reviewer serves. The dispatchers of the three kinds and
  `/new-artefact` cite it where they spoke of adding a file by hand.
  The rosters need nothing: `/critique`, `/challenge`, `/check`,
  `/man` and the README read the agent files from disk, and no
  contract names a reviewer.
  Realises: POS.2080, POS.1120. Choice: one command with the kind as
  its argument against a command for each kind, which would say one
  procedure three times; the cost is a Map in which a kind leaves
  some areas empty. The kind named by the word of its files against
  `lens`, `persona` and `check`, the words of a member, which would
  need turning into the names of the files. The seven blocks against
  numbered steps, as for `/new-artefact`: a reviewer is found with
  the principal by questions; POS.1310 gives the blocks to the
  artefacts of the chain, and both commands borrow them. Where:
  `.claude/skills/new-reviewer/SKILL.md`,
  `templates/critic-definition.md`,
  `templates/challenger-definition.md`,
  `templates/check-definition.md`.
- **SOL.0180 Pull and end.** `/pull [slug]` is a skill guarded like
  every command that changes the disk (SOL.0110). It asks `forge-status
  --remote` for the state of its scope against the origin, says it in
  the words of POS.1490 and stops at the offer where a repository has
  unsaved changes or has diverged, at diverged naming the path: `/save`,
  whose rebase leaves a conflict standing for the step of a conflict
  (SOL.0840), or a branch where the work is to stay apart (the roles:
  POS.1690); clean and behind, it runs `forge-pull` (bare: the engine
  and every project with an origin; `forge`: the engine; a slug: that
  project). After a pull of the engine it reads the commit subjects the
  script printed, opens in `RELEASE-NOTES.md` the sections of the
  releases crossed and shows their Action required lines, then offers
  `/check light` and `/check project` on each project, and after a
  release that changes the shape of files says in Action required
  `/migrate <slug>` (SOL.0800); after a pull of a project it reports.
  `/end` is a skill Claude may start, a report (SOL.0110): it names what
  lives only in the conversation and offers the write, runs
  `forge-status` without the remote and offers `/save` where a
  repository has changes, names stale renders by the ledger's Renders
  table as a fact, and closes with one sentence on whether shutting the
  command line loses anything; it writes nothing. Realises: POS.1490,
  POS.1500, POS.0940, POS.1090. Choice: two small commands against
  widening `/save` and `/forge`: a pull runs the other way from a save,
  and the end of a session is another moment than the map; the cost is
  two rows of the Commands table. Decided 2026-10-11. Where:
  `.claude/skills/pull/SKILL.md`, `.claude/skills/end/SKILL.md`,
  `.claude/skills/forge/SKILL.md`.

- **SOL.0630 The history of an item.** `/history <ID> [slug]`
  (`.claude/skills/history/SKILL.md`) is a skill Claude may start, a
  report (SOL.0110): it runs `scripts/forge-history.py <ID> <slug>` and
  prints what the script printed, then adds at most three sentences of
  its own, marked as such: what the item says today, how it moved, what
  hangs on it. The script, read-only, gathers from `projects/<slug>` the
  item's wording today (the reader of a part shared with the
  documentation scripts, `docs_map.part_text`), the records of every
  history log whose subject names the ID, oldest first, the records of
  other items that mention it in their reason, Action or Was, the rows
  of the archives that mention it, and every other citation in the
  project as file and line; the pages, the map, the renders and the
  resources are left out as outputs and inputs. It accepts a short form
  of the ID (`pos580`), prints one timeline of archive rows, records and
  mentions with version and date, wrapped, a Was shortened to its first
  sentence unless `--full` is given. It reads IDs of four or five digits
  with a numeric sort (CLAUDE.md, ID scheme). Realises: POS.1510,
  POS.0310, POS.1090. Choice: a script with a thin skill against a skill
  alone: the gathering is deterministic and was done by hand before,
  differently every time; the cost is one more script. Decided
  2026-10-11. Where: `.claude/skills/history/SKILL.md`,
  `scripts/forge-history.py`, `scripts/docs_map.py`.
- **SOL.1000 An issue or a discussion taken up.** `/github [number]
  [slug]`, `.claude/skills/github/SKILL.md`: bare, what waits on
  GitHub as SOL.0910 prints it; with a number, the item read and, each
  on the principal's word, registered as a source through `/ingest`, a
  thread opened through `/thread`, a reply posted. Reading and posting
  are `scripts/forge-github.py`, on the origin of the engine or, with
  `--project`, of a project; it takes no address. `read <number>`
  asks for a discussion first and then for an issue and prints the
  item in the shape of a file of the bundle `sources/github-issues/`:
  a heading with the kind, the number and the title; Source, Author,
  Opened, a discussion's Category, the State at download with the
  count of the comments and the day; the text as written, the line
  breaks brought to one form; each comment under `## Comment by
  <login>, <day> <time> UTC`, a reply to it under `### Reply by`;
  `-o` writes a new file and refuses one that exists. The comments
  are read page by page; a comment with more replies than one request
  returns is refused, never a cut file. `reply <number> -F <file>`
  posts the text of the file as one comment under gh's login and
  prints its address; `--dry-run` prints the target, the login and
  the text and posts nothing; an answer without the address of a
  comment is said as not posted. It refuses an origin that is not on
  GitHub before gh is looked for, a number that is neither kind, a
  pull request among them, and whatever gh could not do, in gh's
  words. `forge_repos.github_origin` is the one reading of a GitHub
  address and `forge_repos.gh_graphql` the one request through gh,
  handed over as JSON on standard input; SOL.0910 uses both. Tested
  with GitHub stood in for by a function of the test and, for the
  foreign origin, on the fixture; the posting itself was run against
  the stand-in alone. Built 2026-11-26 before the positions
  (POS.1780). Realises: POS.2060, POS.1070, POS.1460. Choice: a
  script of two operations against raw `gh` composed anew each time,
  and against a permission rule for `gh`, which cannot tell a reading
  from a deletion; the price is one more script and `gh` needed for
  it. No address as an argument, so that nothing reaches a repository
  not cloned here. Closing left out, the price an issue closed by
  hand on GitHub. Where: `.claude/skills/github/SKILL.md`,
  `scripts/forge-github.py`, `scripts/forge_repos.py`,
  `tests/test_forge_github.py`, `.claude/reference/commands.md`.

### The documents of a project
- **SOL.0200 The history log.** A record is written as a list item, in
  the shape `templates/history.md` owns; its author is the third field.
  A line names several IDs only where the whole line holds for each of
  them, every ID in full and never a range; a line with `Was` names one.
  In `Was` the line breaks of the wrapping become spaces and paragraphs
  are divided by `<br>`. The document's front-matter carries version and
  status; `date` and `last_change` are computed from the records
  (SOL.0700). The way there, for a companion written before the log: its
  table stays untouched, the file moves as it stands to
  `<file>.history.archive.md`, immutable from that moment, and the log
  begins in a new `<file>.history.md` with the next version of the
  document. Nothing is converted: the rows are a record and stay in the
  words they were written in. The history of an item is a search of both
  files. A Version History table, in the body of a document or in its
  companion, is a `/check` finding settled by that move; that is how a
  project migrates (POS.0820), on the principal's word, project by
  project. Realises: POS.0310, POS.0120, POS.0820. Choice: a log beside
  the document against a table in its body; the research behind it is
  `projects/forge/research/2026-09-29-change-history-of-document-items.md`
  and `2026-09-29-change-record-file-format.md`. Where:
  `templates/history.md`, `.claude/agents/check-light.md`,
  `.claude/agents/check-history.md`.
- **SOL.0210 The ledger.** One Markdown file per project, `ledger.md`,
  made at read time by the ledger script and never in git (SOL.0680),
  its tables owned by `templates/ledger.md`. The kind of the project and
  its language are the project file's (SOL.0670). The Briefs table
  carries one row per brief with its mining state, read from the
  intent's history (SOL.0690); `/forge`, `/forge intent` and `/check`
  use it as their definitions say. The Dependencies table carries what
  the project relies on outside its repository; the `/forge` map shows
  them, the README carries a line of them and the ledger script finds
  them as citations (SOL.0690). The check `project` verifies that the
  ledger cites and does not copy. `/new-project`, the `/forge` map and
  `/check` treat each kind of project as their definitions say.
  Realises: POS.0160, POS.0920, POS.0960, POS.1020, POS.0330, POS.0440.
  Choice: Markdown tables; what they were chosen against and why is not
  recorded in the intent. The research of 2026-10-04 names the price,
  tables are a weak store for a script (THR.0530). Where:
  `templates/ledger.md`, `templates/recipe-readme.md`,
  `.claude/skills/ingest/SKILL.md`, `.claude/skills/ledger/SKILL.md`,
  `.claude/skills/forge/SKILL.md`,
  `.claude/skills/forge/states/intent.md`,
  `.claude/agents/check-project.md`.
- **SOL.0220 Sources and their conversion.** Bare, `/ingest` sweeps
  `sources/` and tells a changed file by its modification time against
  the Date of its index entry. It runs `scripts/doc2md.py` file by file
  on every binary the principal chooses to convert, in bundles as well
  as for isolated files; the output is `sources/<slug>.md`, the source
  itself. Given a web address, `doc2md.py` downloads that one page by
  Python's standard library into the engine's `tmp/` and converts it
  like a file; the skill then cuts the extract to the page's own
  content. Realises: POS.0180, POS.1040. Choice: one script for every
  conversion against ad-hoc parsing by the model; the download in the
  script against a download tool named in the skill, which could not
  be tested and would be one more thing to install. Where:
  `.claude/skills/ingest/SKILL.md`, `scripts/doc2md.py`,
  `templates/ledger.md`.
- **SOL.0230 The resource indexes.** `/ingest` and `/research` write the
  entries of `00-INDEX.md`, `/ingest` asking what a source is for before
  the entry is written, an entry carrying the source's date, origin and
  form (SOL.0690); `/new-project` scaffolds the indexes and the check
  `light` verifies index against directory. A bundle's `00-INDEX.md` is
  created by `/ingest` at registration when the bundle lacks one, and a
  supplied one is validated against the contents, origin dates best
  effort, never asked for; a growing bundle (POS.0180) takes a new file
  through `/ingest <file> [slug] --bundle <name>`: the bundle born as
  growing at its first file, its `00-INDEX.md` from the skeleton with
  the paragraph saying it grows, the file stored inside, its entry
  written in the bundle's index after the question of its role, the top
  entry's What kept true, the flag refused where the bundle arrived
  whole; in sweep mode a file inside a bundle without an entry is
  offered for registration there, never reported as a breach, and a new
  subdirectory is asked whether it grows at the question of its role.
  Realises: POS.0840. Choice: no real alternative recorded. Where:
  `templates/index.md`, `templates/index-bundle.md`,
  `.claude/skills/ingest/SKILL.md`, `.claude/skills/research/SKILL.md`,
  `.claude/skills/new-project/SKILL.md`,
  `.claude/agents/check-light.md`.
- **SOL.0640 The work product.** `/work <name> [slug]`
  (`.claude/skills/work/SKILL.md`) is the one door to a work product:
  bare, it lists the project's work products from the ledger; with a
  name, it works the specification `work/<name>.spec.md` with the
  principal, by elicitation or handed over, and makes the file
  `work/<name>.<ext>` from it in the same round on his word. The first
  specification is created from `templates/work.md` as v0.1, with its
  companion `work/<name>.spec.history.md` from `templates/history.md`
  and its row in the Work table, made by the ledger script from its
  first record; the specification's `## Making` section says how the
  file is made from it, and nothing of it is copied into the file. The
  Work table, made by the ledger script from the records of the
  specification's history (SOL.0680, SOL.0690), carries one row per work
  product: the file, the specification with its version, the inputs with
  their versions, when the file was made and its state: `current`, the
  making's record; `stale`, a write of the specification not followed by
  a making; `by hand`, a `changed` record `state: by hand` on the
  principal's word when he has worked the file and does not want it
  remade. The table of document kinds
  (`.claude/reference/document-kinds.md`) carries the kind, the
  layout of a project (`.claude/reference/project-layout.md`) carries
  `work/`; the command stands in the table of commands,
  `.claude/reference/commands.md`; the check
  `light` verifies the Work table against the directory as it does the
  other tables. Realises: POS.1520. Choice: one command for the
  specification and the file against two, as `/recipe` and `/render`
  are: the making is a step of the round and the specification is
  iterated with the principal, so a second command would only separate
  what one conversation does; the price is a skill that does two things.
  Where: `.claude/skills/work/SKILL.md`, `templates/work.md`,
  `templates/ledger.md`, `.claude/reference/document-kinds.md`,
  `.claude/reference/project-layout.md`,
  `.claude/agents/check-light.md`.
- **SOL.0670 The project file.** `project.md` in the project's root,
  header `project`, `kind`, `language`, written once at the creation
  from `templates/project.md` and never by a round; read in place of the
  ledger's header by `forge-clone`, `/import-project`, `/new-project`,
  `/forge`, `/recipe`, the ledger script and prime directive 6 of
  CLAUDE.md. A fixture project carries `fixture: true` (SOL.0830).
  Realises: POS.1590, POS.0060, POS.0960. Choice: a file of
  its own against the header of the ledger, which leaves git (SOL.0680);
  no other home was found. Built 2026-10-19 in the first release (the
  cutover plan, R1.03, R1.10). Where: `templates/project.md`,
  `CLAUDE.md` (prime directive 6),
  `.claude/reference/project-layout.md`,
  `scripts/forge-clone.py`, `.claude/skills/new-project/SKILL.md`,
  `.claude/skills/import-project/SKILL.md`,
  `.claude/skills/forge/SKILL.md`, `.claude/skills/recipe/SKILL.md`.
- **SOL.0680 The ledger made at read time.** `scripts/forge-ledger.py
  <slug>` builds `ledger.md` from the documents and writes it gitignored
  (`projects/<slug>/.gitignore`, the forge's own project's like any
  other's, POS.1980); the tables stay `templates/ledger.md`'s shape. The
  renders a recipe sends outside `renders/` by its `output:` are found
  through the recipes, a leading slash the engine root
  (templates/recipe.md), labelled `(engine root)`, and the documentation
  index through the root of the map's target (`docs_map.target_root`);
  no slug is special to the script, the repository a project's git is
  read from being its own or the engine's (SOL.0510). It reads only the
  files the recipes and the published companions name; the principal's
  own files beside them get no row (POS.1910). It reads twelve kinds:
  the project file, the artefacts' headers, the histories, the
  decisions, the index of the sources, the research notes, the reviews
  and the challenges, the
  provenance of the recipes and the renders, the published companions,
  the work specifications, the threads and `ledger.archive.md`, the
  archive read for every item without a record of the new shape, a newer
  record overriding. Waiting on principal by the rule of POS.1620, the
  open threads those something waits on first, then by priority, a
  thread's line its priority and what waits on it in brackets, its
  first sentence and its last dated paragraph; of the TBC, read in the
  shape of SOL.0980 wherever a document holds one, it takes the one
  written `owner: principal` or `the principal`, the one written
  `owner: unassigned` and the one whose brackets say `blocker: yes`,
  reading no other owner, the unowned and the blocking first, a
  question's line `no owner` and `blocks` in brackets and its first
  sentence. It
  reports a duplicate ID, a closed thread touched by a later commit
  (through `forge_repos`), and a THR cited in any file of the project
  with neither a thread file nor a `closed` record (POS.1640). An
  unparsable file is a finding, not a crash: the row drops aloud, the
  ledger's header carries a line "unparsed: <file>:<line>", the exit is
  zero and `check-light` reports it; the shape one release back is
  tolerated, which for the first release means: over a project of the
  old shape the Findings and Challenges tables, the mining and the work
  states are read from the hand-kept ledger's own tables as the archive.
  The script writes `ledger.md` only on a project of the current shape
  (the project file exists, templates/project.md) whose ledger is out of
  the index where the project is a repository of its own (the mark of
  SOL.0800, met by itself outside git); on a project of the old shape,
  under git or not, it says "shape before the migration, run `/migrate`"
  and does not write, since there `ledger.md` is the hand-kept ledger,
  the archive `/migrate` freezes (POS.1740); where its own repository
  tracks the ledger it refuses the same way, and a repository that is
  not the forge's is asked nothing (POS.0550); either refusal prints to
  stdout or to `--out <path>`, the dry run of a real project going to
  `tmp/` (CHL.0560). Over an old shape with no threads file, Waiting
  says the threads were not read rather than that nothing waits. Called
  by the `/forge` map, `/ledger`, `/end`, `check-light` and
  `check-project`; the readme recipe of a project reads the script's
  output where it read the ledger. Realises: POS.1600, POS.1610,
  POS.1620, POS.1630, POS.1640, POS.0160, POS.0330. Choice: a script
  against the model keeping the file, since the ledger is derived and
  every operation rewrote it; the price is the most complex script of
  the engine, reading dozens of reports at every map, under a second but
  known. Built 2026-10-19 in the first release (the cutover plan, R1.09,
  R1.16). Where: `scripts/forge-ledger.py`, `templates/ledger.md`,
  `templates/recipe-readme.md`, `CLAUDE.md` (Ledger),
  `.claude/reference/document-kinds.md`,
  `.claude/skills/ledger/SKILL.md`, `.claude/skills/forge/SKILL.md`,
  `.claude/skills/end/SKILL.md`, `.claude/agents/check-light.md`,
  `.claude/agents/check-project.md`, `.gitignore`.
- **SOL.0690 Where the state lives.** The records that replace the
  ledger's columns: the mining of a brief as a record in the intent's
  history with the brief's file as subject (`00-brief-<name>.md |
  changed | mined: <state>, <note>`), written by the intent's
  definition; the `closed` record of a finding or a challenge in the
  history of the artefact whose version settled it, or of the intent,
  written by the walkthrough's write and named by the three contracts; a
  verdict of the principal on a finding or a challenge in a fixed field
  of its decision, `- **Verdict:** <ID> rejected | parked until <what> |
  obsolete`, one line per ID and as many lines as a decision rules on, a
  partial verdict read as the verdict on the whole ID with the rest in a
  `changed` record of the history, which the script parses; a work
  product's state as records in its specification's history; a published
  file's provenance as `published/<recipe>.md`, written by `/publish`; a
  source's date, origin and form as fields of its index entry; a state
  record carrying the version without raising it. Realises: POS.1610,
  POS.1630. Choice: records in the existing histories and a field in the
  decisions against new kinds of record or a file per item: fewer
  conventions, the same information. Built 2026-10-19 in the first release (the cutover plan, R1.05, R1.17).
  Where: `templates/history.md`, `templates/index.md`,
  `templates/decisions.md`, `.claude/skills/forge/states/intent.md`,
  `.claude/skills/walkthrough/SKILL.md`,
  `.claude/skills/critic-contract/SKILL.md`,
  `.claude/skills/challenger-contract/SKILL.md`,
  `.claude/skills/check-contract/SKILL.md`,
  `.claude/skills/work/SKILL.md`, `.claude/skills/publish/SKILL.md`.
- **SOL.0700 The header without changing fields.** `date` and
  `last_change` leave the artefacts' and the work specifications'
  headers, `updated` and `last_change` the recipes', `updated` the
  indexes', `generated` and `previous` the map's; the templates lose the
  lines, the write step of every artefact stops writing them,
  `forge-history` and the ledger script compute the date and the last
  change from the records, the readme recipe reads them from the script,
  and the documentation run takes the previous map from git through
  `forge_repos` (`git show`). CLAUDE.md, Versioning & status, names the
  fields that stay. Realises: POS.1570. Choice: no real alternative once
  the fields are the certain conflict. Built 2026-10-19 in the first release (the cutover plan, R1.04, R1.11).
  Where: `CLAUDE.md` (Versioning & status), `templates/intent.md`,
  `templates/brief.md`, `templates/assignment.md`,
  `templates/solution-design.md`, `templates/recipe.md` and the genre
  skeletons, `templates/index.md`, `templates/index-bundle.md`,
  `templates/work.md`, `templates/docs-map.md`,
  `.claude/skills/forge/states/*.md`, `scripts/forge-history.py`,
  `scripts/docs_map.py`, `scripts/docs-state.py`,
  `templates/recipe-readme.md`.

- **SOL.0720 Threads as files.** `threads/THR.NNNN.md` from
  `templates/thread.md` (`id`, `concerns`, `origin`, `owner`,
  `priority`, `blocks`, `status`); `templates/threads.md` is dropped;
  the skill `/thread` (SOL.0960) creates and closes threads as files,
  the walkthrough's write and `/end`, which
  saves an unfinished conversation into its thread, with it; the ledger
  script makes the list; they merge as text and a thread is never in a
  record file (way 1); a closed thread is immutable and the ledger
  script reports a later touch. The THR row of the table of prefixes
  (`.claude/reference/id-prefixes.md`) names the directory. Realises:
  POS.1680, POS.0120, POS.0310. Choice: a
  file per thread against one file with blocks, so that no merge handles
  a block with an inner state; the cost is a directory of many small
  files. Built 2026-10-19 in the first release (the cutover plan, R1.06,
  R1.17, R1.23, R1.29). Where: `templates/thread.md`,
  `.claude/reference/id-prefixes.md`,
  `.claude/reference/project-layout.md`,
  `.claude/skills/thread/SKILL.md`,
  `.claude/skills/forge/states/intent.md`,
  `.claude/skills/walkthrough/SKILL.md`, `.claude/skills/end/SKILL.md`,
  `scripts/forge-ledger.py`, `scripts/forge-migrate.py`.
- **SOL.0950 Appending a record.** `scripts/forge-record.py` writes
  every record of a history and every decision, at the end of its file
  and nowhere else. `history <project> <document>` takes the versioned
  document by its path in the project and appends one line to its
  companion `<file>.history.md`, which must exist: the date today, the
  version the document's header carries now (raised in the header
  first), the author the `**Author:**` handle of the instance file,
  then the subject, the kind, the reason, `Action:` and `Was:` as given,
  in the shape of `templates/history.md`. `decision <project>` appends
  one DEC to `decisions.md`, its number ten above the highest there, the
  Decision and the Reason wrapped at 72 columns with continuation lines
  indented by two, one Verdict line per `--verdict`, the date today. It
  refuses, the file untouched: a missing project, document or
  companion; a kind outside the five; a record other than `created`
  without a reason; a line break in any field; ` | `, `Action: ` or
  `Was: ` in the subject, the kind, the reason or the action, `Was`
  coming last and free of the rule; an instance file without an author,
  naming `/setup`. It keeps the file's line endings and adds a missing
  last line break; it reads the last record back and refuses if it is
  not the one it wrote. `--instance` names the instance file, the
  default `CLAUDE.local.md` at the engine root, so that a test reads its
  own; `--dry-run` prints what would be written, the form the
  reflection before a write shows. One record per call. The handle is
  read by `forge_docs.instance_author`, which `forge-migrate` shares.
  Tested on a copy of the fixture (`tests/test_forge_record.py`).
  Realises: POS.0310, POS.0120, POS.1050. Choice: a script against
  conduct, since an editor that can place a line anywhere misplaced
  records often enough to be noticed; the editor not denied on these
  files for now, the script the rule, a hook a later step if conduct
  still fails; one record per call against a batch, the cost being many
  calls in a large round. Where: `scripts/forge-record.py`,
  `scripts/forge_docs.py`, `tests/test_forge_record.py`, `CLAUDE.md`
  (Versioning & status).
- **SOL.0960 The skill of threads.** `/thread [text | THR.NNNN]
  [slug]`, `.claude/skills/thread/SKILL.md`: bare, the open threads
  printed from the ledger; with a text, the birth, one draft of one or
  several threads with one verdict; with an ID, the thread taken up. The
  skill owns the rules of a thread, what it holds, its header, its
  birth, its upkeep, its life and its closing; the intent's definition
  and the light check cite it; the history template cites the intent's
  definition, which cites the skill.
  `forge_docs.thread_files` reads a thread without `priority` as medium
  and one without `owner` or `blocks` as empty; the light check takes
  the three fields as optional and finds a priority outside the three
  words and takes as `concerns` a state of the forge or a path that
  exists in the project. Realises: POS.0120, POS.1680, POS.1070. Choice:
  a skill of its
  own against the rules kept in the intent's definition, since a thread
  is born outside `/forge intent` too; a missing field read against a
  migration of every thread, so that nobody's project stops; the cost is
  a ledger that shows `[medium]` on threads nobody has sorted. Built
  2026-11-12. Where: `.claude/skills/thread/SKILL.md`,
  `templates/thread.md`, `templates/ledger.md`, `scripts/forge_docs.py`,
  `scripts/forge-ledger.py`, `scripts/forge-check.py`,
  `tests/test_forge_ledger.py`, `tests/test_forge_check_light.py`.

- **SOL.0850 The BRD.** The pair `states/brd.md` and
  `templates/brd.md` in the shape of SOL.0120, one more definition the
  dispatcher reads from disk; the persona
  `challenger-business-analyst` as SOL.0300 has a persona, reading the
  resource indexes first; the check `check-brd` as SOL.0330 has a
  check, verifying the mechanics of a BRD and, in a BRD from a source,
  that every rule cites the principal's side; a BRD from a file put in
  is a work product of SOL.0640, never `30-brd.md`; the resource
  indexes of SOL.0230 are an input of every BRD. The ledger reads a
  TBC of the principal in the BRD's shape (SOL.0210). Built
  2026-10-23 from the brief `brd` before the positions (POS.1780).
  Realises: POS.1800, POS.1810, POS.1820, POS.1830,
  POS.1840, POS.1850, POS.1360, POS.0700. Choice: no critic lens of
  the BRD's own against one, the fork's single critic doing three
  jobs; the cost is that a BRD's quality is read by two lenses that
  know it only through its definition. A persona and a check against
  the lenses alone: the persona finds the world outside the parent and
  the check the matrix, which no lens hunts;
  the cost is two more agent files. Where:
  `.claude/skills/forge/states/brd.md`, `templates/brd.md`,
  `.claude/agents/challenger-business-analyst.md`,
  `.claude/agents/check-brd.md`, `scripts/forge-ledger.py`,
  CLAUDE.md (ID scheme, Requirement style).

- **SOL.0920 The user stories.** The pair `states/user-stories.md` and
  `templates/user-stories.md` in the shape of SOL.0120, one more
  definition the dispatcher reads from disk; the check
  `check-user-stories` as SOL.0330 has a check, counting the coverage of
  the parent and verifying the shape and the parts of a story; the
  recipe genre `user-stories-export` with its skeleton
  `templates/recipe-user-stories-export.md`, which renders the stories
  as the instance's export, one heading per story with its parts on
  lines of their own and no line wrapped, leaves out every POS and
  prints a story's questions, items of SOL.0980 in the artefact, one to
  a line as `TBC.NNNN <question> → <owner>`, a blocking one ending in
  `(blocker)`; the clarity lens reads the stories with their Story
  style, a sentence of `critic-clarity.md`; stories from a file put in
  are a work product of SOL.0640, never `35-user-stories.md`. The
  prefix US widened the pattern of the scripts from three letters to
  two or three
  (`docs_map.py`, `forge-ledger.py`, `forge-check.py`, `forge_check.py`,
  `forge_docs.py`, `forge-history.py`). Built 2026-11-02 from the brief
  `user-stories` before the positions (POS.1780). Realises: POS.1990, POS.2000, POS.2010, POS.2020, POS.0220,
  POS.0230. Choice: a check and no persona of its own against a persona,
  since what a persona would hunt in stories the business-analyst
  persona hunts in the BRD above them; the cost is that the substance of
  a story is tried only by the principal's walk. The export as a render
  of its own genre against a format of the artefact itself, so that the
  artefact keeps its POS references and the instance's export changes
  without touching it; the cost is one more genre. Where:
  `.claude/skills/forge/states/user-stories.md`,
  `templates/user-stories.md`, `.claude/agents/check-user-stories.md`,
  `.claude/agents/critic-clarity.md`,
  `.claude/skills/recipe/genres/user-stories-export.md`,
  `templates/recipe-user-stories-export.md`, the scripts named above,
  CLAUDE.md (ID scheme).
- **SOL.1080 The SAD.** The pair `states/sad.md` and `templates/sad.md`
  in the shape of SOL.0120, one more definition the dispatcher reads
  from disk; its items BB and INT, the scripts' pattern of two or three
  letters taking them, the ledger's report of an ID defined twice
  widened to an item whose bold carries its name (check engine of
  2026-11-13); the recipe genre `sad-impact` with its skeleton
  `templates/recipe-sad-impact.md`, which renders every building block
  and interface with its category and effect and marks what is missing;
  the critic's contract calibrated so that an element cited from above
  is no defect. Built 2026-11-13 by `/new-artefact`, handed over, from
  the brief `sad` mined into the positions first; not yet tried on real
  work. Realises: POS.2140, POS.2150, POS.2160, POS.2170, POS.2180,
  POS.2190, POS.2200, POS.2210, POS.0230, POS.0770. Choice: the SAD as
  an artefact against a category on SOL with a render (POS.2140); the cost the pair,
  the genre and the passes of POS.2180. A persona of its own,
  `architecture-board`, the board that approves a SAD, since the
  architect persona challenges the choices a SAD only cites, and on the
  first SAD on real work nothing tried its inventory, its categories or
  the principles it answers to (POS.2190); no lens of its own, the
  essence lens hunting its drift; the check `check-sad`, decided on the first SAD on real
  work, where every mechanical slip of the draft was found by hand and
  the light check saw none (THR.1070). The impact as
  a genre against a recipe each project composes, so that the first view
  of every SAD keeps its guarantees; the cost is one more genre. Where:
  `.claude/skills/forge/states/sad.md`, `templates/sad.md`,
  `.claude/skills/recipe/genres/sad-impact.md`,
  `templates/recipe-sad-impact.md`, `.claude/agents/check-sad.md`,
  `.claude/agents/challenger-architecture-board.md`,
  `.claude/skills/critic-contract/SKILL.md`, `scripts/forge-ledger.py`,
  `tests/test_forge_ledger.py`, CLAUDE.md (ID scheme).

### The reviewers
- **SOL.0300 Contracts and agent files.** Each kind of reviewer owns one
  skill `.claude/skills/<kind>-contract/SKILL.md` (`critic-contract`,
  `challenger-contract`, `check-contract`; the suffix because `check/`
  is the command), named in the front-matter (`skills:`) of every lens,
  persona or check file of that kind, which then carries its front-
  matter and its Lens section and nothing else; Claude Code injects the
  whole skill at launch. A contract opens by citing `CLAUDE.md`,
  Isolated reviewers, which is the one owner of that division since
  POS.1070, for what the contract owns, what the lens file owns and the
  overlap rule, because the contract lands after the lens's own text and
  the agent must know which yields. The skill is `user-invocable:
  false`, out of the `/` menu, its description staying in the session's
  context (`disable-model-invocation` would also forbid the preload),
  with a description saying it is preloaded.
  `templates/critic-definition.md`, `templates/challenger-definition.md`
  and `templates/check-definition.md` are the skeletons of a lens file.
  The check `engine` verifies that every skill an agent names exists,
  since a missing one is skipped silently. Every agent declares `model:
  inherit`, but for the one SOL.0600 names. What a release offers of
  the reviewers is
  `.claude/skills/release/SKILL.md`. Regression, the FND sequence, the
  delta report, what is a finding of no lens and the critic's part in
  testability are the critic's contract's. The filing, the IDs and the
  ledger row are the command's, `/critique` and `/challenge` as `/check`
  (POS.1140); the agent returns its report with its findings unnumbered,
  so that reviewers of any kind run in parallel. The three contracts
  name the `closed` record a settled finding or challenge leaves in the
  artefact's history (SOL.0690). Realises: POS.1120, POS.0400, POS.0410,
  POS.0420, POS.0540, POS.0270. Choice: a preloaded skill against a copy
  of the shared text in every agent file. Facts of the mechanism, worked
  out by Claude: the skill arrives at the end of the first user message,
  after the task, not in the system prompt; a headless `--agent` run
  preloads nothing, so reviewers run as subagents only. Decided
  2026-09-06. Where: `.claude/skills/critic-contract/SKILL.md`,
  `.claude/skills/challenger-contract/SKILL.md`,
  `.claude/skills/check-contract/SKILL.md`,
  `.claude/agents/critic-clarity.md`,
  `.claude/agents/critic-essence.md`,
  `.claude/agents/challenger-cto.md`,
  `.claude/agents/challenger-architect.md`,
  `.claude/skills/critique/SKILL.md`,
  `.claude/skills/challenge/SKILL.md`,
  `.claude/skills/release/SKILL.md`, `templates/critic-definition.md`,
  `templates/challenger-definition.md`, `templates/check-definition.md`.
- **SOL.0330 The checks.** One contract skill `check-contract`; one
  agent per check, `check-<name>`, front-matter and Lens only, from
  `templates/check-definition.md`; a new check is one file. Composition:
  `/save` runs `light`; `/release` runs `light` and `project`, for the
  engine `engine` too, launched at once; anything else is the
  principal's word. The checks pass over what the forge does not own: a
  file in `renders/` or `published/` that no recipe names is the
  principal's own and never a finding (POS.1910). The engine is checked
  as `/check engine`, the forge project as `/check project forge`. The
  agent stays read-only and returns its report; the `/check` procedure
  files it word for word and gives the IDs. What each check verifies is
  its agent file's: the ledger's rules, the kinds and the optional logo
  in `check-project`; front-matter against the companion, what the
  ledger script reports, dependencies, indexes, the one form of a source
  and a line carrying two sentences in `check-light` (SOL.0680); a
  missing `.gitattributes` or project file in `check-project` (SOL.0730,
  SOL.0670); the shape of a file against the template it names, of
  what a save added in `check-light` and of the whole in
  `check-project` (SOL.0970); a document against its history in
  `check-history`.
  Realises: POS.1140, POS.0540, POS.0570, POS.1070, POS.1010, POS.1020,
  POS.1040, POS.1910. Choice: the session files the report, and not the
  agent, so that the IDs are given at one place and a check that every
  save runs has no right to write, since 2026-10-17 the rule of every
  reviewer (POS.1140, SOL.0300); whether a script takes the filing over
  is open, THR.0500. `context: fork` is set aside: the field fixes the
  agent type in a skill's front-matter, so it cannot serve a dispatcher
  that chooses an agent by argument; the isolation stays what
  `/critique` and `/challenge` do, the Agent tool with the target path
  and nothing else. Where: `.claude/skills/check/SKILL.md`,
  `.claude/skills/check-contract/SKILL.md`,
  `.claude/agents/check-*.md`, `templates/check-definition.md`.
- **SOL.0810 Unique names of reports.** The filing of `/critique`,
  `/challenge` and `/check` names every report
  `YYYY-MM-DD-<kind>-<name>-HHMM-<4 hex of a content hash>.md`; the
  names given before stay. The command writes the report under its date,
  kind and name into `reviews/` or `challenges/` and
  `scripts/forge-report.py <path>` completes the name in place, the
  local time to the minute and the first four hex characters of the
  SHA-256 of the file's bytes, and prints it; it refuses a name that
  carries the tail already and a target that exists, and touches nothing
  else, no helper directory, no git. Realises: POS.1720. Choice: time
  and hash on every report against a counter or a suffix on the second
  report only, since two branches both make a first report of the day;
  the hash by a script against a one-liner at every filing or a model's
  arithmetic, since what is deterministic is a script's (THR.0530); a
  draft renamed in place against a draft in `tmp/`, which only this
  machine has (the principal's word of 2026-10-18). Built 2026-10-18,
  the preparation of the cutover plan (R1.18). Where:
  `scripts/forge-report.py`, `.claude/skills/critique/SKILL.md`,
  `.claude/skills/challenge/SKILL.md`, `.claude/skills/check/SKILL.md`;
  the shape cited in CLAUDE.md and in the contracts.
- **SOL.0860 The research.** `/research` is the skill
  `.claude/skills/research/SKILL.md`, which owns the course (the
  questions before the plan, the draft, the second engine's review, the
  walkthrough of the plan, the dispatch, the check before filing, the
  synthesis, the index, the report) and the agent's brief, verbatim in
  every packet. The plan and the synthesis have the shape of
  `templates/research-plan.md`, a note that of `templates/research.md`,
  `In short` at its head, Unexpected, Not found, Opened and not used and
  the Search record among its sections. A deep research is a bundle
  `research/YYYY-MM-DD-<topic>/` with `00-plan.md` at its head and one
  note per card per engine, `<card>.<engine>.md`, one entry in
  `research/00-INDEX.md` for the bundle (SOL.0230); a quick research
  stays a single note. A session agent is one `general-purpose` subagent
  per card with web access, its prompt the packet's text and the path of
  its folder; its return is written to `tmp/research/<run>/hold/` and
  moves into the bundle only when the second engine's note of the card
  has returned or the card is closed single-engine. Realises: POS.0050,
  POS.1860, POS.1870, POS.1890, POS.1370, POS.0790. Choice: the plan as
  the unit of consent against the finished note as before, the
  principal's wish; one packet for both engines against a packet per
  engine, so that the answers compare; the hold folder and the order of
  filing against the place of the run, which locks nothing. Built
  2026-10-24. Where: `.claude/skills/research/SKILL.md`,
  `templates/research-plan.md`, `templates/research.md`,
  `templates/index.md`.
- **SOL.0870 The engine adapter.** `scripts/forge-engine.py` runs one
  packet on an engine of its table and brings the answer back as a note;
  what it does in full, the version floor, the profile, the fingerprint
  of the folder, the envelope and the flags `--allow-all`, `--sandbox`
  and `--no-profile`, is its header's. A headless run denies a tool
  call it cannot ask about and returns nothing, so every call is allowed
  and the engine's sandbox contains it. Antigravity (`agy`), of Gemini's
  family, is the first row; Codex, Claude Code and Copilot share the
  one-shot shape and are rows to add when wanted (research of
  2026-10-23). The profile is a copy of the
  user's settings file for the engine with `permissions` added: allow
  the web; deny the shell, every write and the reading of every entry of
  the engine root but `tmp/` and of the run's `hold/`, the paths
  computed from where the script lies; the engine started with HOME and
  USERPROFILE pointing at it. Verified 2026-10-24 that a deny rule holds
  under every tool allowed, the shell is refused, the web tools work and
  the login is found. Realises: POS.1880, POS.0800, POS.0790, POS.0950,
  POS.1070. Choice: a CLI against a library and an MCP server
  (REJ.0490), the one-shot shape being shared by four CLIs; a per-run
  profile against the place of the run alone, after the probe showed an
  engine reading CLAUDE.md four levels up without a question; the price
  is one settings shape to know per engine. An engine is a row of the
  table and a pair of functions in `COMMANDS`, one building its command
  and one reading its envelope; the settings path of the profile is
  written for the first engine and moves into its row when a second
  engine comes. Where: `scripts/forge-engine.py`.
- **SOL.0880 The citation check and the measure of independence.**
  `scripts/forge-cite.py` opens every URL of a note or a bundle once
  and classifies it ok, dead, unverifiable or mismatch (an arXiv
  title sharing too few words with the note's entry), writes the
  report to the run folder and exits 1 on anything dead or
  mismatched; `--independence <bundle>` counts, per card with notes
  from more than one engine, the URLs the notes share and the longer
  sentences they have in common, with a verdict, touching no network.
  Nothing is written into a note; what the check finds goes into the
  synthesis. Realises: POS.1890, POS.1870. Choice: resolving the URL
  against a count of agreeing sources (REJ.0460), the one mitigation
  with a measured effect; shared URLs and sentences as the measure of
  independence against trusting the place of the run; a 403 never a failure, since a site that blocks
  bots is the normal case. Built 2026-10-24. Where:
  `scripts/forge-cite.py`.

### Rendering and publishing
- **SOL.0400 Recipe and render.** A recipe is one file,
  `recipes/<recipe>.md`. `/render <recipe>` generates the output in an
  isolated subagent into `renders/<recipe>.md`, or the recipe's optional
  `output:` path, history in git. Every render opens with YAML front-
  matter provenance citing the recipe and every input with their
  versions; the ledger's Renders table mirrors it. The renders of a
  release are made only on main (POS.1690); a project's readme recipe
  reads the ledger script's output where it read the ledger (SOL.0680).
  A recipe may declare `languages:` (POS.1550): the subagent of
  `/render` writes the primary render and then, in the same run, each
  translation as a render of its own, `renders/<recipe>.<lang>.md`,
  scene for scene and line for line, its provenance naming the primary
  render it was made from; one Renders row per file, the format file
  following the name. A recipe without `languages:` renders as before.
  The `output:` path may lie outside the project, in the engine's
  `docs/videos/` (POS.1540); the project's ledger keeps the row, the
  engine none. Realises: POS.0710, POS.0930, POS.1550, POS.1540. Choice:
  visible YAML provenance against an invisible comment: provenance is
  control information, the audience rarely meets raw Markdown, and
  GitLab does not display front-matter. Where:
  `.claude/skills/render/SKILL.md`, `templates/recipe.md`.
- **SOL.0410 The engine's README.** Its recipe lives at
  `projects/forge/recipes/readme.md` with `output:` pointing at the
  repository root; the natural inputs are the intent and
  `CLAUDE.md`. The release notes are a render of
  `projects/forge/recipes/release-notes.md` in the same way.
  Realises: POS.0720, POS.0730, POS.1000, POS.0620, POS.0990.
  Choice: no real alternative, Claude's judgement, the intent
  records none: the README is a render like any other. Where:
  `projects/forge/recipes/readme.md`,
  `projects/forge/recipes/release-notes.md`,
  `templates/recipe-readme.md`, `templates/recipe-release-notes.md`.
- **SOL.0420 The two steps of an output.** `/render` makes its plain
  file through the script the format names. The two files never share a
  place, or the next render would overwrite the designed file with the
  plain one. The format and what each step needs stand in the recipe's
  `## Format` section, which is never copied into the render: the render
  carries content only, or the plain file would carry the instructions
  as text. A third format, the screenplay's `video` or `html-player`,
  has the plain file only (SOL.0650): `/publish` does nothing with it,
  and the Published table carries no row of it. `/publish` runs on main
  and refuses a repository behind or diverged (POS.1710). The ledger's
  Published table says what each published file was made from and its
  state: `current` set by `/publish`, `stale` by every `/render` of that
  recipe; a date could not tell, since a render may run twice a day.
  `CLAUDE.md` carries the principle of the two steps, which command
  makes which file and who may start each, and the conduct of each step
  is its skill's alone. Realises: POS.0590. Choice: two commands divided
  by cost; what they were chosen against is not recorded. Where:
  `.claude/skills/render/SKILL.md`, `.claude/skills/publish/SKILL.md`.
- **SOL.0940 A picture in the format its recipe names.** The format
  of a picture is the principal's choice, recipe by recipe: mermaid
  inside the Markdown render, or `png`. A recipe whose Format names
  `png` renders a picture: the renderer of `/render` draws it itself
  with Pillow, the library `scripts/md2video.py` already needs, its
  drawing code written into `tmp/` and left there, the recipe the one
  source of the picture. The picture lands beside the render as
  `renders/<recipe>.png`; the Markdown render carries the provenance
  and a link to the picture, nothing else, so that the ledger reads it
  as any render and GitHub shows the picture. The picture is drawn anew
  at every render, as a Markdown render is written anew; `/publish` has
  no part, there is no designed step. The width of the picture stands
  in the recipe's Format; the height follows the content. Further
  formats may be added beside these two. Realises: POS.0590. Choice: the renderer draws,
  against a description format of the engine's own drawn by a script
  and against SVG converted through resvg-py, each a format or a
  library more. Where: `.claude/skills/render/SKILL.md`,
  `templates/recipe.md`, `CLAUDE.md`.
- **SOL.0430 The PowerPoint conversion.** `scripts/md2pptx.py`
  makes a PowerPoint file from a Markdown deck render, by one of two
  engines. `--engine claude`, the default and the engine of
  `/publish`, makes the designed deck through headless Claude Code
  (`claude -p`) with Anthropic's official pptx skill. `/publish`
  names the recipe by path (`--recipe`) so that the model reads the
  Format section there. `--template <path>` names a `.potx` or
  `.pptx` file by path, typically a document of a library project,
  e.g. `projects/lib-<name>/sources/<name>.potx`; without the
  parameter Claude designs the visual style itself. There is no
  default template and no bare-name lookup. The headless run's model
  is chosen by `--model`, default opus; a presentation recipe may
  recommend one in its Format section. `--engine pandoc`, the engine
  of `/render`, makes a plain deck for reading, one slide per
  second-level heading. The generated file is tracked in git like
  any render output; where it lands is the script's help.
  Realises: POS.0590, POS.0710, POS.0970. Choice: a model and not a
  deterministic converter for the designed deck, because deck
  definitions are deliberately free-form and may themselves contain
  instructions for the model: slide content, speaker notes, diagrams
  to redraw as native shapes, visual directions; the cost is an
  expensive conversion, which is why it runs only at `/publish`
  (POS.0590). Present shape 2026-09-27. Where:
  `scripts/md2pptx.py`.
- **SOL.0440 The Word conversion.** `scripts/md2docx.py` makes a
  Word file from a Markdown render, by one of two engines. `--engine
  pandoc`, the default and the engine of `/render`, is a
  deterministic conversion: the plain file needs no model. Styles
  come from a reference document named by path (`--reference`, a
  `.docx` or a Word template `.dotx`/`.dotm`, typically a document
  of a library project); without it pandoc's built-in styles apply,
  no default reference and no bare-name lookup. The page is A4 by
  default. Mermaid diagrams land in the document as blocks of code
  (TBC.0010). `--engine claude`, the engine of `/publish`, makes the
  designed document through headless Claude Code and the official
  docx skill, the reference document as the template it starts from,
  the recipe named by path (`--recipe`), the model chosen by `--model`,
  default opus. The machine carries neither the library the docx
  skill expects nor the tools that show the model its pages
  (LibreOffice, Poppler), and the model is told to install nothing:
  it writes the document's XML directly and designs without seeing
  the result, enough for a page of text, untried for tables,
  pictures or a template. The engine runs under whatever
  configuration directory and login the calling shell has. The
  generated file is tracked in git like any render output; where it
  lands is the script's help.
  Realises: POS.0590, POS.0710, POS.0970. Choice: Word is the target
  and PDF is not: pandoc writes Word without a further engine, and a
  PDF is the recipient's one click from Word. Present shape
  2026-09-27. Where: `scripts/md2docx.py`.
- **SOL.0650 The screenplay conversion.** `scripts/md2video.py` makes
  the format file of a screenplay render by one of two formats, chosen
  by `--format video | html-player`. It reads the render (the
  front-matter for the language, the cards, the scenes with their
  captions and terminal blocks), computes the timeline — typing, the
  stand before Enter, the reveal of an answer, the hold for reading, the
  breath at a scene's end — from the pace given as `--pace
  <principal>,<claude>,<file-report>` words a second, defaults 4, 8, 16,
  and the labels of the captions by language. `video` paints every frame
  with Pillow as a simulated terminal (1280×890, a monospace font for
  the terminal, a sans font for the caption band, with fallbacks where
  the Windows fonts are missing) and pipes them into ffmpeg (H.264, 30
  fps); `html-player` writes the timeline as JSON of events wrapped in a
  script call, `forgeVideo({...})`, in `<name>.html-player.js`, so that
  the page plays it from disk as well as from Pages. The file lands
  beside the render with the render's basename unless `-o` names a
  path; where the path lies under the engine's `docs/videos/`, the
  script writes `docs/videos/index.html` anew from
  `templates/html-player.html` with the folder's files (SOL.0660). What
  it needs — Pillow, ffmpeg on PATH — `forge_tools.py`
  says, as it says for pandoc; the script installs nothing. The pace and
  the look come from the recipe's Format section as arguments; the
  render carries none of it (SOL.0420). Realises: POS.1530, POS.0590,
  POS.0830. Choice: one script with two formats against two scripts: the
  parsing and the pace are one mechanism, and the position says so.
  Pillow and ffmpeg against VHS, asciinema with agg, or a browser driven
  by Playwright: the research of 2026-10-14 (forge-rollout,
  `research/2026-10-14-terminal-video-from-screenplay.md`) found VHS
  broken on Windows, agg ending at GIF and the browser the most code; a
  painter in the language the scripts already are, with one encoder, was
  the least to install and runs on the three platforms. Where:
  `scripts/md2video.py`,
  `scripts/forge_tools.py`.
- **SOL.0450 The repository's CONTRIBUTING.** `CONTRIBUTING.md` in
  the repository root is a render of
  `projects/forge/recipes/contributing.md`, made on the principal's
  `/render contributing` and not by a release. GitHub links a file of
  that name from the Contributing tab, the sidebar and the pages
  where an issue or a pull request is created. Three channels are
  named in it: Discussions for feedback and ideas, Issues for a
  defect, the author's contacts on his GitHub profile for what is
  not public. Discussions are switched on in the repository's
  settings by the principal.
  Realises: POS.1440, POS.0710. Choice: a render against a file
  written by hand, so that the rule it tells cannot drift from the
  intent; the cost is that it is current only after a render. The
  root against `.github/`, where GitHub would look first: a visitor
  of the file listing sees it. Three channels against Issues alone:
  a discussion is a smaller step for one who only wants to say
  something; the cost is two places to watch. Where:
  `projects/forge/recipes/contributing.md`, `CONTRIBUTING.md`.
- **SOL.0460 The documentation.** `/document [slug]`
  (`.claude/skills/document/SKILL.md`) runs two agents and three
  scripts, asks nothing. The planner `docs-planner` (session model)
  reads the target on disk and writes the map `docs-map.md` beside the
  ledger of the owning project, kind `map`: a Paths section with three
  to five pages per reader in reading order, then one entry per page
  under its path, with title, one line for the index, kind, reader, what
  the page says, its exact inputs as files or as named parts of files (a
  section by its heading, an item by its ID, a block by its bold label),
  the pages it links to with a title and a sentence each, what it must
  not say, `made: mirrored | derived` with the evidence for a derived
  page, and the state new / regenerate / keep / remove. The writer
  `docs-writer` makes one page from its entry alone, handed to it as a
  task file in the engine's `tmp/` that it reads first and that carries
  the links of the page ready to copy, their paths computed by
  `docs-state.py`, in the fixed
  page shape of its definition with one outline per kind of page (a
  how-to, an add page, an artefact page, a concept page, a roster page)
  and the version the page was made for in its front-matter, on a faster
  model for a mirrored page and the session model for a derived one,
  chosen by the entry's `made`. The two agents share their conduct
  through the contract skill `docs-contract`, as the reviewers do, which
  owns beside the isolation the voice and the sentence of a page (one
  voice, one rule per sentence, no image in place of a mechanism, a
  literal copied as its owner has it) and what never reaches a page (a
  real project's content, an unrecorded reason, a date of history, the
  generator speaking of itself). The script `scripts/docs-index.py`
  derives the index `docs/README.md` from the map, the reader paths as
  links and one line per page, with the version of the owning project's
  intent; a run's state is computed by `scripts/docs-state.py` from the
  content hashes of each entry's inputs, a part hashed as that part, and
  of the generator (the writer's definition and the contract) with its
  whitespace normalised, so that a re-wrap regenerates nothing
  (2026-11-01), through
  the one reader `scripts/docs_map.py`; the pages are scanned by
  `scripts/docs-check.py` for broken links, long dashes in prose and
  instance facts before they are kept. Pages, kind `page`, live in
  `docs/` of the engine root or of the project, the map never there;
  `docs/videos/` of the engine is not the documentation's: the planner,
  the index, the state and the check read `docs/` without it (SOL.0660).
  The ledger's Renders table carries the index with the map as its
  input. The pinned facts the planner reads as an owner are the section
  "Pinned facts (not rendered)" of the project's readme recipe. What a
  run cannot place, the planner's Unowned and did-not-fit, a claim the
  map asked for and no input carried, a reason a page wants and no
  file records, the command files as the run's own report in
  `reviews/`, in the check contract's shape with FND numbers, read by
  the ledger as any check's report and settled by walkthrough.
  Realises: POS.1450, POS.1080, POS.0930. Choice: a command of its own
  against `/render`: a page has no recipe to iterate, the map is
  generated. The index named `README.md` against `index.md`: GitHub
  shows a directory's README as its front page. The map beside the
  ledger against `docs/`: a visitor of the documentation would not
  understand it. The pinned facts in the recipe against a file of their
  own: a file would need a kind of its own, and the recipe is read by
  both the README and the planner today; the cost is that a render's
  tool carries facts of the project. Inputs by a named part against
  hashing a file's body without its front-matter: the body changes at
  every round too, and a page citing one position would still be
  regenerated for every other; the cost is that a moved heading or a
  renumbered ID loses the part and regenerates the page, the safe side.
  The generator hashed with the inputs against a switch that forces a
  run: the state stays computed, never judged; the cost is that a change
  of the writer's definition or the contract regenerates every page. The
  outlines per kind and the one-line field of the index against trusting
  the writer's judgement: the writer's judgement does not converge
  (`projects/forge/sources/docs-audit-2026-10-11.md`). Built 2026-10-09
  whole: the skill, the three scripts and the two agents. The map's
  shape is the skeleton
  `templates/docs-map.md`. `/document` runs only on main and refuses a
  repository behind or diverged (POS.1690, POS.1710); `generated` and
  `previous` leave the map's header and the run takes the previous map
  from git (SOL.0700). The release offers the run (POS.1450). Where:
  `.claude/skills/document/SKILL.md`,
  `.claude/skills/docs-contract/SKILL.md`, `templates/docs-map.md`,
  `.claude/agents/docs-planner.md`, `.claude/agents/docs-writer.md`,
  `scripts/docs-state.py`, `scripts/docs-index.py`,
  `scripts/docs-check.py`, `scripts/docs_map.py`,
  `projects/forge/docs-map.md`, `docs/`.
- **SOL.0660 The player page and the public folder.** `docs/videos/` of
  the engine is the public folder of POS.1540: flat, the
  `html-player.js` files of the projects' screenplays sent there by
  their recipes' `output:`, and one page, `docs/videos/index.html`, that
  plays them. The page is a single file
  with no dependency beyond the browser: a sidebar listing the files in
  the order of their names, by the title of each file's title card; the
  player — the simulated terminal, the caption band, the cards; play and
  pause, speed, the scenes of a video as chapters, the language where a
  file has siblings in other languages, three font sizes remembered in
  the browser. The page is written anew from its skeleton,
  `templates/html-player.html`, by `md2video.py` whenever it writes into
  the folder (SOL.0650), the list of files embedded, since GitHub Pages
  cannot list a folder; what is edited is the skeleton, never the page,
  and no model touches either: the page is tracked in git as a render's
  plain file is. `docs/.nojekyll`, empty, makes Pages
  serve the folder as it lies. The documentation leaves the folder
  alone: `docs-planner`, `docs-index.py`, `docs-state.py` and
  `docs-check.py` read `docs/` without `docs/videos/`, and the index of
  the documentation does not list it. Video files (`.mp4`) are not
  written here: a video goes out as an asset of a release. Realises:
  POS.1540, POS.1530. Choice: a fixed page with the list embedded
  against a generated index file beside it, a course recipe with an
  outline, or folders as sections: the three were weighed on 2026-10-14
  and the principal chose the alphabet of file names for now, the rest
  THR.0660's; the cost is that the script touches a page of the engine.
  A single file against a page with scripts and styles beside it: one
  file is one thing to serve and to copy. Where:
  `templates/html-player.html`, `docs/videos/index.html`, `docs/.nojekyll`,
  `.claude/agents/docs-planner.md`, `scripts/docs-index.py`,
  `scripts/docs-state.py`, `scripts/docs-check.py`,
  `scripts/md2video.py`.
- **SOL.1040 The public folder of articles.** `docs/articles/` of the
  engine holds the files work specifications send there by the
  `output:` line of their `## Making`; `/work` copies the file there
  when it makes it, and the file is scanned for instance facts as a
  render is. `docs-index.py` adds a section Articles to the index:
  each file's title linked, and its first paragraph as its line. The
  planner, `docs-state.py` and `docs-check.py` read `docs/` without the
  folder. What `/man` reads of an article, and when, is SOL.0140's.
  Realises: POS.1540, POS.1190. Choice: the article
  as it lies against a generated page of it, since a page would retell
  it; the folder beside `docs/videos/` against the same folder, since
  the player page lists every file of its own. Where:
  `docs/articles/`, `.claude/skills/work/SKILL.md`,
  `.claude/skills/man/SKILL.md`, `.claude/skills/document/SKILL.md`,
  `.claude/agents/docs-planner.md`, `scripts/docs-index.py`,
  `scripts/docs-check.py`.

### Persistence
- **SOL.0500 The repositories.** The engine is one git repository,
  `forge-of-thought`, full name Forge of Thought in documents; its
  public home is a pinned fact of the readme recipe, the one place the
  README and the documentation read it from (SOL.0460). The engine is
  what a user clones: the universal core in the root (`CLAUDE.md` for
  the agent, `README.md` for humans, `templates/`, `scripts/`,
  `.claude/`, `docs/`, `tests/`, `tmp/` and the root files) and no
  project. Among the root files stand two that are no render and derive
  from nothing in the chain, `SECURITY.md` and `CODE_OF_CONDUCT.md`,
  kept by hand on the principal's word, no companion, no row, no check
  (POS.1920). The forge's own project, `projects/forge`, is a repository
  of its own beside it, public under the same account and named `forge`
  (SOL.0930). The engine is a clone; the projects are nested git
  repositories in a gitignored `projects/*`, the directory's own
  `README.md` the one file re-included, so that a clone has the
  directory and a line on what belongs in it (the pattern is
  `projects/*`, not `projects/`, or the re-include fails silently); the
  engine's `.gitignore` carries no line of any project, the ledger of
  each being its own `.gitignore`'s (SOL.0680). A per-project
  `CLAUDE.md` is polish only where genuinely needed. How the scripts
  recognise a project is in `scripts/forge_repos.py`, which the git
  scripts share. Realises: POS.0760, POS.0940, POS.0990, POS.1920,
  POS.1980. Choice: nested repositories under a gitignored directory
  against submodules, subtree, worktrees, a template repository and a
  plugin as the only shape (REJ.0150). Decided 2026-08-29. Where:
  `.gitignore`, `projects/`, `LICENSE`, `scripts/forge_repos.py`.
- **SOL.0510 The git scripts.** The scripts that serve the engine and
  every project that is a repository of its own: git names its directory
  as the top, one `rev-parse --show-toplevel` in `forge_repos`, resolved
  paths compared, a worktree and a linked directory alike, never a
  `.git` looked for (`own_repo`); a directory the engine's own
  repository tracks is the engine's (`inside_engine`: git's top above
  it the engine root and files of it in the engine's index), the
  forge's own project before its cut and nothing after it. Anything
  else is a project outside git: the scripts skip or refuse it as
  today and run no git on it, whatever repository may lie above it.
  docs-state reads the repository the same way. In the git scripts
  the word `forge` names the whole (`forge_repos.forge_repos`,
  POS.1980): the engine, and the forge's own project beside it where
  it is a repository of its own, labelled `forge (engine)` and `forge
  (project)`; `forge-save forge` is two commits with one message
  (SOL.0990), a tag on both under one name, so that one release is one
  tag in both repositories; `forge-branch forge` switches both
  together, every repository
  checked for unsaved changes before any is switched; `forge-status
  forge` shows both, and the bare sweep names the project once, as
  the project, a directory the engine tracks passed over in silence.
  Each script is described by its own help
  header: `forge-save.py`, which also pushes a clean repository that is
  ahead, a branch without an upstream counted against the remote's
  branch (SOL.0780), leaves a conflicting rebase standing for the step
  of a conflict and refuses a standing rebase or merge before it stages
  (SOL.0840); `forge-pull.py`; `forge-status.py`, which also reports a
  missing registration (SOL.0740), a rebase or merge in progress
  (SOL.0840) and, with `--remote`, what waits on GitHub (SOL.0910);
  `forge-clone.py`, which brings an existing project in;
  `forge-branch.py`, which creates a branch or switches to one, `main`
  included, with the slug alone reports the branch and lists the
  branches (TBC.0100); `forge-ledger.py` (SOL.0680); and
  `forge-migrate.py` (SOL.0800). `forge-status --remote` fetches the
  origin of each repository, which changes nothing in the working tree,
  and reports the branch against it: up to date, behind, ahead or
  diverged, with the counts; without the flag it touches no network. On
  a branch other than main it also reports the branch against the
  origin's main, ahead and behind with the counts, which is what a merge
  into main will meet; the merge itself stays git's. The
  state against the origin is one function of `forge_repos.py`, which
  status and pull share. `forge-pull` prints where it moved from and to
  and the subjects of the commits between, so that the releases crossed
  can be read off. Not built (THR.0900): the function checks its fetch
  and says a state only of an origin it reached. Where git could not
  reach the origin it returns `unreachable` with the first line of git's
  error; where the origin was reached and has no such branch,
  `no upstream`; the two are told apart by asking the origin for the
  branch, one failing with no connection and the other with no such ref.
  `forge-status --remote` prints `unreachable` as any other state and
  goes on. `forge-pull` looks before it pulls, says `unreachable` for a
  repository it could not reach, goes on with the others and ends with
  an error after the last, and says diverged only of histories that
  diverged. `forge-migrate --apply` refuses on it and the dry run says
  it would (SOL.0800). `/release` and `/document` refuse on it and
  `/publish` goes on only on the principal's word, each reading the line
  of `forge-status` (SOL.0530, SOL.0460, SOL.0420). Tested on the
  fixture with an origin on a path that does not exist and with a branch
  the origin does not have. Realises: POS.0550, POS.1060, POS.1110,
  POS.0940, POS.1490. Choice: scripts as the only door to a write
  against git typed by the model; of what is not built, `forge-status`
  ending green on `unreachable`, a state reported being no failure of
  the report, against the non-zero exit the issue proposed, and the two
  states told apart by asking the origin against reading the text of
  git's error, which changes with git's language and version, both the
  judgement Claude's. Where: `scripts/forge-*.py`,
  `scripts/forge_repos.py`, `scripts/docs-state.py`,
  `.claude/skills/import-project/SKILL.md`.
- **SOL.0520 The wall.** Protection relies on Claude Code's permission
  system, not an OS-level sandbox: commands and file operations run
  under permission prompts and allowlists, shared deny rules in
  `.claude/settings.json` block sensitive paths (`~/.ssh`, `~/.aws`),
  and web access is approved per domain on first use. The line between
  reading git and writing it is a `PreToolUse` hook of the forge's own,
  `scripts/hook-git.py`, registered in the same file on the Bash tool
  and started in exec form like the per-prompt hook (SOL.0030): it
  splits the command at the shell's separators, cuts out heredoc bodies
  as text, finds every call of git past its global options and answers
  allow for a reading verb with reading flags, ask for the commands that
  finish the step of a conflict (SOL.0840: `add` without `--force` and
  the interactive flags, `rebase --continue` and `--abort`, `merge
  --continue` and `--abort`, `merge <branch>` with one name and no flag,
  `checkout --ours` or `--theirs` on a file), deny for everything else
  with the script to use instead, and nothing for a command that is not
  git; over a whole command deny outranks ask and ask outranks allow,
  `$(` marks a substitution whose git is denied whatever it is, and the
  shell's redirections are stripped before a verb is judged. Denied are
  the writing verbs, a verb it does not know, an alias among them, a
  reading verb with a writing flag (`branch -d`, `tag v1`, `config` with
  a value, `log --output`, `fetch --prune`), a global option that
  changes how git runs (`-c`, `--git-dir`, `--work-tree`, `--exec-path`;
  `-C` and `--no-pager` pass), git behind a wrapper that runs what it is
  given (`sh -c`, `eval`, `xargs`, `env`, `timeout`, `find -exec`, an
  interpreter with `-c` or `-e`) and git inside a command substitution;
  the word git as an argument of any other program, a commit message for
  `forge-save.py` among them, is text and left to the harness (the
  refusal of 2026-09-26, THR.0400). The ask holds in the automatic
  permission mode (tried 2026-10-21, THR.0400; seen 2026-10-23 at
  R6.01). Its cases are `tests/test_hook_git.py` (SOL.0900), run by
  `/test` and in CI at every push; `--judge` prints the verdict of one
  command. The PowerShell tool stays closed to git whole,
  `PowerShell(git *)` under `permissions.deny`, so that there is one
  parser and one door. In the same file `attribution.commit` is empty
  and `attribution.sessionUrl` is false, so Claude Code adds and
  proposes no `Co-Authored-By` or `Claude-Session` trailer. Realises:
  POS.0550, POS.1200, POS.1090, POS.1930. Choice: the permission system
  against an OS-level sandbox, dropped: it is unavailable on Windows,
  where enforcing it meant no shell at all; the hook against the deny
  rule `Bash(git *)` and against deny rules
  on the writing verbs: a prefix rule matches the text usually typed and
  `git -C . push` passes it, a deny rule cannot be carved by an allow
  rule and is not overridden by a hook, and two walls with one hole read
  worse than one; the cost is a parser of the shell that is a heuristic,
  so what it cannot read it denies. Where: `.claude/settings.json`,
  `scripts/hook-git.py`.
- **SOL.0530 Save and release.** `/release` runs its checks (SOL.0330),
  settles their findings, renders the README and the release notes
  unconditionally, with no staleness test, and ends by running `/save`
  with the release message and tag: not a second procedure. After its
  push a save says how what GitHub ran on the commit ended, and a
  release does not start from a failing head but on the principal's
  word (SOL.1010, POS.2070). The order
  inside every release, by hand or with `--auto`, is the tests of the
  engine, checks, documentation, README and release notes, state render,
  save: the README reads the documentation's index, so the documentation
  comes first. It never
  regenerates the documentation: it reports the age of the index against
  the intent's version and offers `/document` (POS.1450), the detail the
  release skill's. The release writes
  `renders/state.md` from the ledger script (POS.1650), its
  release-notes recipe tolerates a version without content changes
  (POS.1630), and its walkthrough walks the parts of this design marked
  "Not built" for the release made, by its number or deferred and then
  built in it, and turns them over to built, so that the mark does not
  outlive the building (TBC.0020). `/save` saves even when the light
  check cannot build the ledger, and says so, since the save is what
  does not lose work; a rebase that conflicts is left standing by
  `forge-save` for the step of a conflict, and a standing rebase or
  merge is refused before anything is staged (SOL.0840); `/release` refuses a repository that is behind or
  diverged, as do `/document` (SOL.0460) and `/publish` (SOL.0420),
  since `merge=ours` turns round in the rebase of the save (POS.1710).
  The renders come after the check and its walkthrough, not before: a
  render made from the settled sources is current by construction,
  whereas one made before it goes stale whenever a finding bumps the
  intent. The script pushes a tag with the commit and keeps it without
  an origin. `forge-save` checks that git resolves an identity for the
  repository and, where it resolves none, reports it with the command to
  set one and commits nothing until it is. A bare `/save` saves every
  repository with changes; with two windows open the slug narrows it to
  the one the window works in (POS.1700). Realises: POS.1100, POS.0570,
  POS.0730, POS.0810, POS.1070, POS.1710, POS.1650, POS.1700. Choice: two commands against one,
  alternatives REJ.0160 and REJ.0170; the cost is a README stale between
  releases, visibly. Where: `.claude/skills/save/SKILL.md`,
  `.claude/skills/release/SKILL.md`, `scripts/forge-save.py`.
- **SOL.0990 The commit message.** A message is a subject, a blank
  line and a body. The subject is one clause in the imperative,
  opening in lower case and without a full stop, of at most about 72
  characters, where the lists of commits cut it (`git log --oneline`
  in a terminal, GitHub's lists): `write an open question one way
  across the chain`. The body is sentences wrapped at about 72 columns
  like the forge's prose (CLAUDE.md, Document kinds), a paragraph for
  each thing it says: what changed and why, with the items and their
  versions; what was built and what the tests said; where the matter
  came from, a source, a thread or a check. A commit whose subject
  says all has no body. The subject of a release opens with `release
  <intent version>:` and goes on with what the release brings, its
  body the rounds since the last release; a library's carries no
  version. With `forge` one message serves both commits. The shape is
  the save skill's, step 2, which the release skill cites;
  `forge-save.py` reads the message from a file through `-F`, the way
  a message with a body reaches it in one short command, or takes it
  through `-m`, and after the commit prints the subject alone; the
  message it makes from the files when it is given none has the same
  shape, `save N file(s)` and the files in the body, one to a line.
  Realises: POS.2050, POS.1100, POS.1980. Choice: a short subject
  with a body against the one line that held the round; a length the
  tools set against the 50 characters of the convention, which the
  forge's own names outgrow; a file for a message with a body against
  `-m` alone, which needs a construction of the shell around it that
  Claude Code stops at for consent at every save. Not taken: a
  type and a scope (REJ.0570), a check (REJ.0580). Decided 2026-11-24
  (discussion 15). Where: `.claude/skills/save/SKILL.md`,
  `.claude/skills/release/SKILL.md`, `scripts/forge-save.py`,
  `tests/test_git_scripts.py`.
- **SOL.0550 The commit identity.** No roster file and no local
  `git config user.*` at a project's creation or import. The
  identity is resolved per git host by the user's own `includeIf`
  stanzas, which `/setup` offers to write
  (SOL.0150), with the one global guard `user.useConfigOnly = true`
  and no global `user.name`/`user.email`; a surviving global
  identity defeats the guard, and `/setup` says so. Where one host
  serves two roles the user sets a local `git config user.*` of his
  own, which git lets win over the include; `forge-status` reports a
  repository-local identity as a fact, never as a defect (THR.0720).
  Realises: POS.0950, POS.1050. Choice: git's per-host includes
  against an identity kept by the forge; the cost is the two-roles
  case POS.0950 accepts. Reversed 2026-09-16: the identity had been
  a property of the project, set locally in every repository and
  proposed by the command layer from a roster in
  `identities.local.md`, and the per-host include had been rejected
  because a host is only a correlate of the identity and fails where
  one host serves two roles. Where: `.claude/skills/setup/SKILL.md`,
  `scripts/forge-status.py` (the local identity); outside the engine,
  the user's global git configuration file, named by
  `scripts/forge-status.py`.
- **SOL.0730 The ways and the attributes.** `templates/gitattributes`,
  copied by `/new-project` into a project's `.gitattributes`:
  `text=auto`; `merge=ours` on `renders/**`, `/README.md`,
  `/RELEASE-NOTES.md`, `/CONTRIBUTING.md`, `docs/**`, `published/*.md`;
  `binary` on `published/*.pptx` and `published/*.docx`; the record
  files carry no attribute and merge as text (POS.1560). The three root
  files are anchored with the leading slash: a bare name matches at
  every depth and, with `core.ignorecase`, the default on Windows and
  macOS, in every case, so `recipes/readme.md` was taken as ours without
  a conflict at the merge of pull request #8 (2026-11-08); a test in
  `tests/test_git_scripts.py` holds the line. The engine's own
  `.gitattributes` is a list of its own: `merge=ours` on `README.md`,
  `RELEASE-NOTES.md`, `CONTRIBUTING.md` and `docs/**` at the root
  (CHL.0350); the lines on `projects/forge/renders/**` and its published
  files left it at the cut of POS.1980; the forge's own project carries
  `templates/gitattributes` like every project (SOL.0930). Every project
  carries `.gitignore` from `templates/gitignore`, created by
  `/new-project` beside `.gitattributes`: the ledger, the lock files
  Office leaves beside an open document and the noise of the operating
  systems, macOS, Linux and Windows, its rules selected from
  gitignore.io; the engine's own `.gitignore` carries the same block
  and, for `scripts/` and `tests/`, the caches of Python's tools.
  `check-project` reports a project without the file, with the fix.
  CLAUDE.md, Persistence, carries the ways and the promise. Realises:
  POS.1560, POS.1690, POS.1750. Choice: the attributes per project
  against a global configuration alone, since the attributes travel with
  the repository and the registration (SOL.0740) does not. Built
  2026-10-19 in the first release (the cutover plan, R1.07, R1.02).
  Where: `templates/gitattributes`, `templates/gitignore`,
  `.gitattributes`, `.gitignore`,
  `CLAUDE.md` (Persistence), `.claude/skills/new-project/SKILL.md`,
  `.claude/agents/check-project.md`.
- **SOL.0740 The registration on the machine.** `/setup` registers
  through `scripts/forge-config.py --register` in the global git
  configuration, once per machine and once in each place where git
  reads another global file, on the user's word,
  `merge.ours.driver true`, `rebase.backend merge` (the apply backend
  ignores drivers), `merge.renormalize true` (files committed with CRLF
  before normalisation would conflict whole), sets `rerere.enabled true`
  as a convenience, since a replay never repeats the automerge it keys
  on (CHL.0340), and offers `merge.conflictStyle zdiff3`. `forge-status`
  reports a missing registration, since an unregistered clone silently
  falls back to a conflict on the derived files. Realises: POS.1690,
  POS.1740 (the registration is the machine's, not the project's).
  Choice: one registration per machine against a registration per
  repository, which the migration must not touch. Built 2026-10-18, the
  preparation of the cutover plan. Where: `.claude/skills/setup/SKILL.md`,
  `scripts/forge-config.py`, `CLAUDE.md` (Persistence),
  `scripts/forge-status.py`,
  `scripts/forge_repos.py`.

- **SOL.0780 The path through git.** The map ends with the state against
  the origin and its offer (built, `/forge` step 3); the reflection
  before a write reads that state from the last `forge-status --remote`
  and says "behind: pull first" as a recommendation; the write step
  never fetches; `forge-save` pushes a clean repository that is ahead, a
  branch without an upstream counted against `origin/<branch>` after a
  fetch or pushed as new, rebases only where `forge_repos.remote_state`
  says diverged after its fetch, a branch merely ahead, a merge commit
  among its commits, pushed as it stands (POS.1690, THR.0820), and
  leaves a conflicting rebase standing with the files and the step
  printed (SOL.0840). Realises: POS.1710, POS.1490, POS.1690. Choice:
  the state read once at the map and the reflection against a fetch at
  the write, so that the network never fails a round; the rebase on a
  diverged branch alone against a rebase before every push, since a
  rebase drops a merge commit and replays what it brought in, which a
  contributor's branch meets. The roles: a contributor's branch and
  `/save`, the integrator's merge and `/save` on main (POS.1770,
  SOL.0840). Present shape 2026-11-08. Where:
  `.claude/skills/forge/SKILL.md`,
  `.claude/skills/walkthrough/SKILL.md`, `scripts/forge-save.py`,
  `scripts/forge_repos.py`, `tests/test_git_scripts.py`.
- **SOL.0800 The migration.** `scripts/forge-migrate.py <slug> [--apply
  | --undo]`, door `/migrate [slug]`: a dry run by default; the shape as
  marks (the project file exists, no `date` in the headers, `threads/`
  exists, `.gitattributes` exists, the ledger out of the index); the
  steps in the order of one run: A (the header fields), B0 (the project
  file from the ledger's header), B (the mining and the work state as
  records, the index fields, the published companions, the Findings and
  Challenges tables frozen into `ledger.archive.md`, the ledger out of
  the index by `git rm --cached` through `forge_repos` and into
  `.gitignore`, a Waiting line without an ID printed), C1 (`threads.md`,
  in flow-ba `10-intent.threads.md`, cut by `- **THR.NNNN**` into files,
  `origin` guessed and printed), D (the attributes), then `/check light`
  and `/check project`; for a library A, B0, B and D; each step verifies
  itself; `--undo` restores every changed tracked file from the index
  through `forge_repos`, since the script stages nothing, and the
  created files and the removals from the index from its own manifest;
  `git clean` is never run; refuses an unclean repository, one behind
  its origin or not on main,
  where the project is a repository of its own; a project outside git
  (SOL.0510) gets none of these: the dry run and `--apply` say that the
  forge runs no git here and that the way back is the user's backup,
  taken before `--apply`; `--undo` refuses there; step B takes the
  ledger out of an index only where the forge's repository has one; a
  run that stops midway is finished by running it again, the marks being
  the memory; commits nothing. `--apply` and `--undo` are tested on the
  fixture (SOL.0830), the migration outside git on the fixture without a
  repository; a real project gets the dry run in place and then its one
  `--apply`, never a clone (DEC.0240). Claude within `/migrate` judges
  the origins of the threads from the script's print. `/pull` of the
  engine says in Action required: `forge-pull` of the engine, `/setup`
  for the registrations, then every project the clone keeps: one already
  migrated elsewhere pulled by `/pull`, one not yet migrated run through
  `/migrate` on that one clone and saved; whose machine or instance the
  clone is makes no difference, every user of the engine migrates his
  own projects (CHL.0540); the map, `check-project` and every writing
  skill say "shape before the migration, run `/migrate`" on a project of
  the old shape and do not write. The tag before a migration is taken
  per project immediately before its `/migrate` and the engine's before
  its own; the way back from a tag is the principal's hand through git,
  a reset and a forced push or a revert, on a protected main a
  maintainer's, and always the engine and every project together, since
  the engine refuses the old shape once released (CHL.0420). Realises:
  POS.1740, POS.0940, POS.0820. Choice: one script and one command against the hand
  migration of POS.0940, since every clone must come out the same; marks
  against an engine version in the project, which POS.0940 refuses.
  Built 2026-10-19 in the first release (the cutover plan, R1.13, R1.19,
  R1.23). Where: `scripts/forge-migrate.py`,
  `.claude/skills/migrate/SKILL.md`, `.claude/skills/pull/SKILL.md`,
  `.claude/skills/forge/SKILL.md`, `.claude/agents/check-project.md`,
  `templates/ledger.md` (the archive's shape),
  `.claude/reference/commands.md`, `CLAUDE.md` (Persistence).
- **SOL.0830 The fixture.** `tests/fixture`: a synthetic thought
  project of the current shape, written by hand on 2026-11-07, with a
  made-up subject and one of each kind of document the scripts read:
  `project.md` with `fixture: true`, the attributes and the ignore
  file from the templates, a brief and an intent with their history
  companions, the intent at 0.2 with one `Was`, a thread open and one
  closed, `decisions.md` with one verdict, a critique with two
  findings (one resolved by a record, one rejected by the verdict), a
  challenge with one open challenge, a source with its index, an
  empty research index, `recipes/readme.md` with its companion and
  `README.md` as its render with provenance; its files carry the line
  that names their template (SOL.0970). No `ledger.md`: a test makes
  it.
  Its README says that it is a test fixture and what it is for. A
  test never touches it: the `project` fixture of `tests/conftest.py`
  copies it into pytest's temporary directory and `repo` makes the
  copy a repository on `main` with a local identity, one commit and a
  bare `origin.git` beside it; `other_clone` a second clone as another
  person's. The scripts reach the copy by its path (POS.1950). The
  suite does not test the migration: a fixture of the current shape
  gives it nothing to migrate. Realises:
  POS.1940, POS.1590, POS.1750. Choice: synthetic against a copy of a real
  project (REJ.0530, DEC.0410); in the engine's tree against
  `projects/` (gitignored) and against a bare remote in `tmp/` (per
  machine); the cost is a fixture kept by hand to the templates,
  which the light check's test on it enforces. Where: `tests/fixture/`,
  `tests/conftest.py`, `templates/project.md` (the flag).

- **SOL.0840 The step of a conflict.** `forge-save` leaves a conflicting
  rebase standing: the commit is made, the script prints the files in
  conflict (`git diff --name-only --diff-filter=U`) and the step that
  follows, and it refuses a repository with a rebase or a merge already
  standing before it stages anything (`forge_repos.in_progress`, read
  from git's own marks, `rebase-merge`, `rebase-apply`, `MERGE_HEAD`;
  `forge_repos.conflicted`), so that conflict markers are never
  committed; `forge-status` says "rebase in progress, N file(s) in
  conflict". The step itself is the walkthrough
  (`.claude/skills/walkthrough/SKILL.md`): Claude reads both sides
  through the reading git the hook allows, one conflict one question,
  the principal's verdict, Claude writing the chosen wording into the
  file and a `changed` record into the history of the artefact, for a
  record file both tails kept; the commands that finish it run on the
  hook's ask (SOL.0520); `forge-save` then pushes the clean repository
  that is ahead, a branch without an upstream counted against
  `origin/<branch>` after a fetch or pushed as new. A version given
  twice is found by git itself: both sides appended their records to the
  end of the document's history, which conflicts as text whenever both
  raised it, while the header's `version:` line conflicts only where the
  two numbers differ and merges silently where they are the same. A
  version given twice and an ID taken twice are settled as POS.1790
  says, the ledger
  script reporting the ID alone (SOL.0680). Realises: POS.1710, POS.1750,
  POS.1790, POS.1560, POS.1770. Choice: the help in `/save` and the
  hook's ask against `/merge` with a script of its own and the worktree
  (REJ.0350, REJ.0360); against `forge-save --continue` alone, since the
  ask also serves a merge the integrator makes by hand; against git
  opened to Claude whole, which would leave the commit message, the
  rebase before the push and the check before a save to text; no driver
  and no `merge=union` for the record files (REJ.0340, REJ.0280). Built
  2026-10-23 (the cutover plan, R6.01 to R6.03). Where: `scripts/forge-save.py`,
  `scripts/forge_repos.py`, `scripts/forge-status.py`,
  `scripts/hook-git.py`, `.claude/skills/walkthrough/SKILL.md`,
  `.claude/skills/save/SKILL.md`.

## Across the parts
- **SOL.0600 One model.** The reviewer agents declare `model:
  inherit` explicitly, but for `check-light`, which names `opus`
  (POS.0930). The session model is chosen in
  `.claude/settings.local.json`, gitignored, which `/setup` creates.
  A command's `effort:` remains the lever for routine turns should
  one ever need it. The headless conversions behind `/publish`,
  `scripts/md2pptx.py` and `scripts/md2docx.py` with `--engine
  claude`, carry the default of their own in `--model`. The model a
  recipe may recommend in its Format section is the headless
  conversion's. A second engine beside the session model is reached
  through the adapter (SOL.0870) and named by its row, never by a
  model; `--model` passes a word to it where the principal asks for
  one and records it in the note.
  Realises: POS.0930, POS.0530, POS.1050, POS.1880. Choice: an explicit
  `inherit` against per-agent pins, which age. Where:
  `.claude/agents/`, `.claude/settings.local.json`.
- **SOL.0610 One owner for every shape.** Where a shape had no owner
  it has a skeleton: the bundle catalogue
  (`templates/index-bundle.md`), the library reduction of the ledger
  (`templates/ledger.md`'s header), the state vocabularies of
  findings and challenges and the reading of an older state word
  (`templates/ledger.md`'s Findings and Challenges comments), the
  reading of an older recipe's `## Build instructions` as Format
  (`templates/recipe.md`'s Format comment).
  Realises: POS.1070. Choice: a skeleton against a second
  description. Where: `templates/`,
  `.claude/agents/check-single-source-of-truth.md`.
- **SOL.0970 A file names its template.** Every file made from a
  template carries one line, `<!-- Shape: templates/<name>.md -->`,
  where the template has it, and nothing else of the template's
  comments: whatever makes the file deletes them and keeps the line.
  The checks read a file against the template it names at two depths.
  `check-light`, at every save, reads what the save added: the
  headers, the newest records of a history and of `decisions.md`.
  `check-project`, at a release and on the principal's word, reads
  every such file whole, the artefacts of the chain included: the
  header, the fixed parts and fields in their order, the words the
  template gives. `check-brd` and `check-user-stories` keep the links
  to the parent and the style of the items and leave the shape to it.
  A file made before this is known by its name and may keep the
  comment it was born with; no check compares a comment with its
  template. `scripts/forge-migrate.py --comments`, a step of its own
  run through `/migrate` on the owner's word and never a condition of
  a write, replaces the comment by the line in every file that is not
  immutable: a closed thread, an archive, a research and a source keep
  what they have. The rule for whatever makes a file stands once, in
  CLAUDE.md, Templates. Realises: POS.2030,
  POS.1070, POS.1140. Choice: a line against the copied comment, whose
  every change of wording was a finding in every project; against a
  version of the template in the file, which nothing would read;
  against a reminder at the write by a hook, not built until the line
  is seen not to hold. Where: `templates/`, `CLAUDE.md` (Templates),
  `.claude/skills/forge/SKILL.md`, `.claude/skills/recipe/SKILL.md`,
  `.claude/skills/work/SKILL.md`, `.claude/skills/migrate/SKILL.md`,
  `.claude/skills/check-contract/SKILL.md`,
  `.claude/agents/check-light.md`, `.claude/agents/check-project.md`,
  `.claude/agents/check-brd.md`,
  `.claude/agents/check-user-stories.md`, `scripts/forge-check.py`,
  `scripts/forge_check.py`, `scripts/forge_docs.py`,
  `scripts/forge-migrate.py`, `tests/fixture/`,
  `tests/test_forge_migrate_comments.py`.
- **SOL.0980 The item of an open question.** A TBC is one list item
  wherever it stands, `- **TBC.NNNN** (owner: <who>) <the question>`,
  its number the project's next free one. In the layers whose
  definition says what an open question can keep the document from, the
  brackets carry the mark after the owner,
  `(owner: <who>; blocker: yes | no)`: the BRD, where it keeps from
  estimation, the solution design, from realisation, and the user
  stories, from delivery, each said in its definition's Aim; the
  templates of the assignment and of the work specification carry the
  owner alone. A story's questions stand under its label
  `**Questions:**` as such items. What would close a question follows
  its text as `Closed by: <what>.` in the solution design and the work
  specification. The ledger reads the owner and the mark from the
  brackets and nothing else of the item (SOL.0680); `check-brd` and
  `check-user-stories` verify that every TBC of their document has
  both. `scripts/forge-migrate.py --blocker`, a step of its own as
  `--comments` is (SOL.0970), run through `/migrate` on the owner's word
  and never a condition of a write, brings a document written before to
  the mark: `blocks estimation: X` in the brackets becomes `blocker: X`,
  and `Blocks realisation: X.` at the end of an item moves into the
  brackets; an item where text follows the old mark is printed and left
  to the hand; immutable files are not read. The ledger script reads the
  two old wordings as the mark for one release (POS.1600). Realises:
  POS.2040, POS.2010, POS.1620, POS.1740. Choice: one word in the
  brackets against a wording per layer, which the ledger's rule, its
  skeleton and its script each had to name and every new layer would
  have extended; the cost is that a question's line in the ledger says
  that it blocks and no longer what. The brackets against the item's
  text, where the solution design had it: the script reads the owner
  there already. A step of the migration against the tolerance of the
  script alone, after which a blocking question written the old way
  would leave Waiting on principal in silence. Not taken: every field in
  every layer (REJ.0560). Decided 2026-11-24 (discussion 17). Where:
  `templates/brd.md`, `templates/solution-design.md`,
  `templates/user-stories.md`, `templates/recipe-user-stories-export.md`,
  `templates/ledger.md`, `.claude/skills/forge/states/brd.md`,
  `.claude/skills/forge/states/solution-design.md`,
  `.claude/skills/forge/states/user-stories.md`,
  `.claude/skills/migrate/SKILL.md`, `.claude/agents/check-brd.md`,
  `.claude/agents/check-user-stories.md`,
  `.claude/reference/id-prefixes.md`, `.claude/reference/commands.md`,
  `scripts/forge-ledger.py`, `scripts/forge-migrate.py`,
  `tests/test_forge_ledger.py`, `tests/test_forge_migrate_blocker.py`.
- **SOL.0620 The scripts and their platform.** The scripts are Python
  3.8 or newer, run as `python scripts/<name>.py`, and use nothing
  Windows-only: paths through `pathlib`, processes through `subprocess`
  with argument lists and never a shell, external tools (`git`,
  `markitdown`, `pandoc`, `claude`) resolved from PATH, colour only on a
  terminal, usage examples in the help free of Windows-specific paths.
  Each script carries its help in its module docstring, its header, and
  the header of a command has one shape. It opens `<name>.py - <what it
  is for>`, the first sentence naming the jobs the script does and not
  its way, since that sentence is the script's row in the index
  (SOL.1050); then `SYNOPSIS`, with every option the parser takes,
  `WHAT IT DOES`, opening with a line `Writes:` that says what the
  script writes or `nothing`, so that reading is told from writing
  before a script is run, `WHAT IT NEEDS`, and `EXAMPLES` last, any
  further section between them; an example names no project of an
  instance, and a header carries neither the way it came to be nor a
  state that goes stale. The parser of a command is made by
  `forge_tools.parser`, so that `--help` prints the header. The shape
  is read by `scripts/forge-scripts.py`, which names every header out
  of it, and held by a test over the engine's own `scripts/`
  (`tests/test_forge_scripts.py`); whether a first sentence names every
  job of its script and whether a `Writes:` line is true no program can
  say, and that stays with the reader. The header of a module is free.
  What several scripts share lives in
  one module beside them, imported by path: `forge_repos.py` (the engine
  root, the git check, the list of repositories a bare or a slug form
  visits, running git) for the five git scripts, `forge_tools.py` (the
  parser, for every command that takes arguments; a tool on PATH,
  resolving paths, the headless Claude Code run, for the three
  conversions), `docs_map.py` (the reader of the documentation map)
  for the three documentation scripts, `forge_docs.py` (the
  front-matter, the records, the ledger tables, the index entries and
  the threads as the scripts read them) for forge-ledger, forge-migrate
  and forge-history, `forge_check.py` (a finding and its report, the
  keys and comments a template owns) for forge-check; `forge_repos.py`
  is shared by the scripts of the brief `collaboration` too (SOL.0510).
  The two hooks are Python scripts too, started by `python` from
  `.claude/settings.json`. Realises: POS.0830. Choice:
  Python against PowerShell 7, the principal's decision of 2026-10-02 on
  the feedback of the forge's users; `python` as the one command name
  against `python3`, since Windows has only the first and a Unix system
  gives it by an alias or a package, and the hook can name one. Options
  in the Python spelling (`--tag`, `--engine`, `--recipe`,
  `--reference`, `--template`, `--page-size`, `-o`) against the
  PowerShell ones, since argparse is the convention of the language.
  The header as the one place a script is described against a
  description beside it, which goes stale; the line `Writes:` against
  a header read whole to learn whether a script changes anything; the
  shape held by a program and a test against a writing rule, since the
  headers had drifted apart by 2026-12-04 (THR.0990).
  Portability is verified by the suite in CI on Linux and Windows
  (SOL.0900, POS.1960); the conversions are tested for their failure
  without the tool alone, the per-prompt hook not at all. A script
  takes a project by its slug or by the path of its directory,
  `forge_repos.project_path` the one resolver, `is_path` the rule (a
  separator or an absolute path), `project_label` how a report names
  the target, `project_file` the name (POS.1950). Where:
  `scripts/`.
- **SOL.1050 The way to a script.** `.claude/reference/scripts.md` is
  the index of the scripts: one row per command, its name and the first
  sentence of its header (SOL.0620), then the modules the commands
  share, by name alone. `python scripts/forge-scripts.py --write` makes
  the page from the headers and nobody edits it; it is written again in
  the round that adds a script or changes a first sentence, and a test
  of the engine fails where the page and the headers differ
  (`tests/test_forge_scripts.py`). Run bare, the same script prints the
  listing and names the headers out of shape below it; with a name it
  prints the whole header of one script without running it, a hook's
  too, which takes no `--help`. It reads the text of the scripts and
  runs none. Claude comes to the page by the per-prompt hook, whose
  line on the forge's scripts tells him to read it where it is not in
  the conversation yet, before anything else is done (SOL.0030);
  `CLAUDE.md` carries nothing of it, and the layout of the engine's
  root (`.claude/reference/repository-layout.md`) names the page and
  no longer lists the scripts. An isolated agent is not reached by the
  hook; the reviewers and the documentation agents have no tool that
  runs a script. Realises: POS.2100, POS.1070. Choice: a page made from
  the headers against the list kept by hand in the layout, which could
  not serve as an index and went stale. A page the hook points at
  against the listing imported into `CLAUDE.md`, which every session
  and every reviewer's run would carry (POS.2110); against a hook at
  the start of a session that prints it, a program run at every start,
  its output capped by the harness and summarised away at a compaction;
  against a sentence in `CLAUDE.md` alone, the same pointer said once;
  and against a local MCP server with the scripts as tools, by Claude's
  estimate the strongest for finding and by far the largest build, the
  next step if this one fails
  (`research/2026-12-04-a-listing-of-scripts-standing-in-the-context-of-claude-code.md`).
  The page read as a file against the listing printed by a program,
  which was run when asked for and never to find a script. The hook's
  words "read it now, before you do anything else" against "before you
  do a job by hand", which left to the reader whether a job is one. The
  cost: a hook is context and not enforcement, the page is read by
  Claude's own act, and whether it is acted on late in a long
  conversation is seen only in use. Built 2026-12-04 (THR.0990). Where:
  `scripts/forge-scripts.py`, `.claude/reference/scripts.md`,
  `scripts/hook-walkthrough.py`, `tests/test_forge_scripts.py`,
  `.claude/reference/repository-layout.md`.
- **SOL.0890 The working folder.** `tmp/` at the engine root, in git
  with `tmp/README.md` and `tmp/.gitignore` (everything but the two
  ignored), its subfolders made by the scripts and commands that need
  them: `tmp/research/<run>/` with a folder per packet, the hold, the
  cite reports, the profile `.home/` and the envelopes; the
  documentation's tasks; a dry ledger; a check's report before it is
  filed; a migration's manifest. Realises: POS.1900. Choice: one
  folder in the engine against the system's temporary directory or
  the session's scratchpad, so that a run is traceable on the machine
  and a profile's deny rules have one path to name; the price is a
  folder to empty by hand. Where: `tmp/README.md`, `tmp/.gitignore`.

- **SOL.0900 The tests.** `tests/` at the engine root, run by pytest
  from there (`pytest.ini`: `testpaths = tests`, `pythonpath =
  scripts`, so the shared modules import by name); `/test` the one
  door (`.claude/skills/test/SKILL.md`), `python -m pytest` with the
  arguments passed through. `tests/conftest.py` holds what the tests
  share: `load_script` (a script with a hyphen in its name loaded as a
  module without running its main), `run_script` (a script run as the
  forge runs it, `python scripts/<name>.py …` from the engine root,
  with an environment), `project` (a copy of the fixture, SOL.0830),
  `git_env` (an empty global configuration and no system one, no
  terminal prompt), `repo` and `other_clone` (the copy as a repository
  with a bare origin, and a second clone), `engine_repo` and `cut` (a
  throwaway engine as a repository with a bare origin, the forge's
  own project inside it as the engine tracked it before the cut, and
  the cut of POS.1980 run on it, the scripts pointed at it through
  `forge_repos.ENGINE_ROOT`). The tests, one file per
  concern: `test_hook_git.py`, the 171 built-in cases of the git hook
  with their verdict, moved out of the hook; `test_forge_docs.py` and
  `test_forge_check.py`, the reading cores; `test_docs_map.py`, the
  reader of the documentation map; `test_forge_repos.py`, the
  resolver and the project's name; `test_forge_ledger.py`, the ledger
  on the fixture, every table, the states from records and verdicts,
  Waiting on principal, the write without `--out`; `test_git_scripts.py`,
  status, save, branch and pull on the throwaway repository, the step
  of a conflict standing and finished, a standing rebase refused, the
  derived file taken as ours with the registration and in conflict
  without it, a merge by hand pushed as it stands, the integrator's
  and the contributor's (THR.0820); `test_forge_whole.py`, the word
  `forge` before the cut and after it: what it names, the save of two
  commits with the tag on the engine alone, the status of both, the
  branch switched together or not at all, the root render found
  through the recipe (SOL.0510, SOL.0680); `test_forge_check_light.py`, the
  fixture conforming and
  two planted defects found; `test_conversions.py`, md2pptx, md2docx
  and doc2md failing on an empty PATH naming their tool. CI is
  `.github/workflows/tests.yml`: at every push and pull request,
  Linux and Windows, Python 3.8 and the newest stable, `3.x`, resolved
  by `setup-python` at each run; the images are `ubuntu-latest` and
  `windows-latest`, but for Python 3.8 on Linux, which runs on
  `ubuntu-24.04`, the last image `setup-python` has a 3.8 for, `pip install
  pytest`, `python -m pytest`; the run's token has `contents: read`
  and nothing more. `/release` of the engine runs
  `/test` as its step 1a; `/save` never. Realises: POS.1930, POS.1950,
  POS.1960, POS.1100. Choice: pytest against unittest, the convention
  of the language and the one install; the scripts run as
  subprocesses against importing their main, so that what is tested
  is the command as the forge calls it; a copy of the fixture per
  test against one shared repository, correctness bought with some
  thirty seconds of a full run. Not tested, by the brief: what pandoc,
  markitdown and the model return, the skills, the agents, the text of
  CLAUDE.md, md2video's run. Where: `tests/`, `pytest.ini`,
  `.github/workflows/tests.yml`, `.claude/skills/test/SKILL.md`.
- **SOL.0910 What waits on GitHub.** `forge-status --remote` tries, for
  each repository with an origin, to read what lies there outside git:
  the open pull requests (number, title, author, date, files changed,
  the state of what ran on it, SOL.1010),
  the open issues (number, title, author, date) and the open
  discussions nobody of the repository has answered (number, title,
  author, date),
  through `gh` resolved from PATH like every external tool, in one
  GraphQL query. What it reads it prints as a `github:` line under the
  `remote:` line, the counts and one line per item, the pull requests
  first, then the issues, then the discussions. The counts of the pull
  requests and of the issues are GitHub's own; the newest twenty of
  each are listed, and a line after them says how many older ones are
  not. The discussions are the fifty last updated, each read to its
  first fifty comments and their first fifty replies: a last line says
  how many discussions were not read, and an unanswered discussion
  with more comments than were read says so on its line. Reading them
  page by page was left out, the price a request more at every map.
  Whatever keeps it from reading, no
  `gh`, an origin that is not
  GitHub, no login, no network, is one line saying that it could not
  read and why, in gh's own words where it has them, and the script
  goes on: nothing is blocked and no case has a version of its own.
  The reading is one function of `forge_repos.py`, `github_waiting`,
  beside the state against the origin; the address and the request
  through gh are the two functions it shares with `forge-github`
  (SOL.1000); without `--remote` nothing is asked. The `/forge`
  map (step 5) and `/pull` (step 1) say the line beside the state of
  the branch. Tested on the fixture, whose origin is a local bare
  repository that no gh can read: the could-not-read line, the script
  green, on a machine with gh or without one; and with GitHub stood in
  for by a function of the test: the lines of the three kinds, the
  pull requests and the issues beyond the twenty counted and said, a
  closed discussion left out, and what of the discussions was not
  read said. Realises: POS.1970.
  Choice: `gh` rather than the REST API by `urllib`, because the login
  and the token are gh's and the forge keeps no credential (POS.0950).
  Where: `scripts/forge-status.py`, `scripts/forge_repos.py`,
  `tests/test_git_scripts.py`, `tests/test_forge_repos.py`,
  `.claude/skills/forge/SKILL.md`, `.claude/skills/pull/SKILL.md`.
- **SOL.1010 What GitHub ran on a commit, read.** One function of
  `forge_repos.py`, `github_ci(path, sha)`, asks GitHub in one GraphQL
  request for everything it ran on the commit, what GitHub calls the
  checks of the commit: the jobs of the workflows and the statuses of
  other services. It gives a word, passing, failing, running, none or
  unread, and the lines to print: the word with the commit and the
  count of jobs, and under it every failed job with its workflow, the
  step it stopped at and what says why. What says why is what GitHub
  noted at the job where that is more than the exit code of a command;
  else the part of the job's log that says it, pytest's short summary
  down to the sum of the run or the lines GitHub marks as errors, the
  log read through `gh_rest`, the one reading of GitHub's REST API,
  beside `gh_graphql` (SOL.1000); else the note of the exit code. A
  job cancelled, skipped or neutral is no failure. `forge-status
  --remote` prints the lines as `ci:` under `github:` for the commit
  the origin's branch stands at after its fetch, and nothing where the
  `github:` line already said it could not read; an open pull
  request's line of SOL.0910 ends with the state of its last commit,
  read in the same request as the map. `scripts/forge-ci.py` is the
  reading after a push: for one repository or for all, the commit the
  upstream of the checked-out branch stands at as git last saw it, no
  fetch; with `--wait` it reads again every quarter of a minute until
  no job runs, a repository that carries workflows and shows no job
  yet waited for as well, for the two minutes GitHub may take to start
  one; after `--limit` minutes, twenty where not given, it says that
  jobs still run and ends. It ends green whatever the jobs did, a
  state said being no failure of the report. `/save` runs it with
  `--wait` in the background after its push and relays what it
  printed (step 5); `/release` reads the `ci:` line of its first step
  and does not start from a failing head but on the principal's word,
  `--auto` stopping there, and its save waits as every save does.
  Tested with GitHub stood in for by a function of the test: the
  words with their lines, GitHub's note before the log, the summary of
  pytest from a log, a status of another service, the waiting, its
  start and its limit with the test's own clock; and on the fixture,
  whose origin no gh reads. Tried on the engine on 2026-11-26: failing
  at `ef7aa36`, one of seven jobs, with GitHub's note. The reading of
  a job's log ran against the stand-in alone, no test being red in CI
  that day. Realises: POS.2070, POS.1070. Choice: everything GitHub ran
  on the commit rather than the runs of one workflow, so that a
  deployment and a status of another service are read by the same
  request; GitHub's note before the log, so that a second request is
  made only where the note says nothing; the waiting in a script of
  its own rather than in `forge-save`, whose work ends when the commit
  is safe on the origin; the name `forge-ci` rather than GitHub's word
  checks, which the forge has for its own (`forge-check.py`,
  `/check`). Where: `scripts/forge_repos.py`, `scripts/forge-ci.py`,
  `scripts/forge-status.py`, `tests/test_forge_repos.py`,
  `tests/test_forge_ci.py`, `tests/test_git_scripts.py`,
  `.claude/skills/save/SKILL.md`, `.claude/skills/release/SKILL.md`.
- **SOL.0930 The forge's own project beside the engine.** `projects/forge`
  is a git repository of its own, public under the engine's
  account and named `forge`, so that `/import-project` brings it into
  `projects/forge` without a rename; it starts clean with one commit
  naming the engine commit it was cut from, the history before it the
  engine's. A user clones the engine alone and nothing he runs reads the
  project; whoever develops the engine, the author on any machine and a
  contributor, clones the project beside it, since `/check engine`,
  `/document`, `/release forge`, `/new-artefact` and the renders of the
  README, the release notes and CONTRIBUTING read it, and the paths
  `projects/forge/...` the documentation cites are the paths of that
  clone. What stays special is in the recipes: the project's root
  renders land in the engine root by their `output:` with the leading
  slash (templates/recipe.md), so a release of the engine is two
  commits, the project's documents and the engine's derived files, which
  `forge-save forge` makes as one word (SOL.0510); the ledger reads
  where a root render lies from the recipe (SOL.0680). The README says
  where the project lives and that a user never needs it, CONTRIBUTING
  that a contributor clones it beside the engine and that a change of
  behaviour is two pull requests, one per repository, each naming the
  other, merged both or neither in one sitting, the project first and
  the engine second and no release between them, since git merges no two
  repositories as one and the release is where the engine and the intent
  are read together. The project's own README on GitHub is the render of
  `recipes/readme-project.md`, a recipe of the readme genre named apart
  because `recipes/readme.md` of this project renders the engine's
  README; it says that a user needs the engine, what this repository is,
  who clones it and how, and that Discussions, Issues, CONTRIBUTING and
  SECURITY are the engine's. The project carries a copy of the engine's
  `LICENSE`, CC BY 4.0. Realises: POS.1980, POS.0940. Choice: a
  repository of its own against a filtered branch of the engine for
  users (the research of 2026-10-10), possible once the ledger was made
  at read time and the user's path read nothing of the project;
  `inside_engine` against a flag day in the scripts, so that one code
  serves before the cut and after it. Where: `scripts/forge_repos.py`,
  `scripts/forge-save.py`, `scripts/forge-branch.py`,
  `scripts/forge-status.py`, `scripts/forge-ledger.py`,
  `scripts/forge-migrate.py`, `scripts/docs-state.py`,
  `tests/conftest.py`, `tests/test_forge_whole.py`, `CLAUDE.md`
  (Repository layout, Persistence, The system's own project),
  `.claude/reference/development.md`,
  `.claude/skills/release/SKILL.md`, `.claude/skills/save/SKILL.md`,
  `.claude/skills/pull/SKILL.md`, `.claude/skills/migrate/SKILL.md`,
  `projects/forge/recipes/readme.md`,
  `projects/forge/recipes/contributing.md`,
  `projects/forge/recipes/readme-project.md`, `projects/forge/LICENSE`,
  `.gitignore`, `.gitattributes`.

## Open
- **TBC.0010** (owner: principal; blocker: no) Mermaid diagrams in a
  Word file: rendering them to pictures needs `mermaid-cli`, a further
  dependency not decided on (THR.0370; Waiting on principal in the
  ledger). Closed by: the principal's decision on the dependency.
- **TBC.0020** (owner: principal; blocker: no) Which check keeps this
  design true against what realises it; POS.1420 wants one and none
  exists. With it, how a layer is told to have fallen behind the intent
  it was brought to, since an artefact names no version of the intent
  (THR.0520, closed 2026-10-22). Closed by: the principal's decision on
  the check.
- **TBC.0030** (owner: principal; blocker: no) The reviewers on a
  different model family (POS.0800) are not built: the link exists
  (SOL.0870) and the research runs on it; `/challenge` and `/critique`
  on it, the consultation and the spool have no part here (THR.0740).
  Closed by: their design when the principal takes them up.

- **TBC.0100** (owner: Claude; blocker: no) `forge-branch` creates a
  local branch from the current state even when the origin has a branch
  of that name; it should track `origin/<branch>` where it exists (found
  at R6.03, 2026-10-23, the second clone of the fixture opening on
  `master`). Nothing waits on it: `forge-pull` brings the branch to the
  origin's and `forge-save` sets the upstream at the push. Closed by:
  the script changed and tried on the fixture.