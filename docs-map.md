---
target: engine
owner: projects/forge
---

# Documentation map — engine

## Paths
- user: docs/start/what-it-is.md, docs/start/install.md, docs/start/setup.md, docs/start/first-result.md, docs/use/forge-the-intent.md
- extender: docs/extend/what-it-is-made-of.md, docs/extend/how-a-change-is-made.md, docs/about/how-the-rules-are-held.md, docs/about/the-tests.md, docs/extend/change-a-documentation-page.md
- evaluator: docs/about/what-it-is-and-is-not.md, docs/about/how-a-thought-travels.md, docs/about/elicitation.md, docs/about/isolated-reviewers.md, docs/about/the-documentation.md

## start

### docs/start/what-it-is.md
- title: What Forge of Thought is
- line: What is this thing, in one paragraph, before you install anything?
- kind: explanation
- reader: user, evaluator
- says: One paragraph in plain words: Forge of Thought is a workshop in which a thought is tempered into a chain of versioned documents under review by agents that never saw the conversation; it runs in Claude Code, Anthropic's agent for the command line, whose slash commands, skills, agents and hooks are the forge's mechanisms; Claude is introduced at its first use in the owners' words, an AI working here as that agent; the person who uses it is the principal, whose thinking is forged and who decides everything, while Claude proposes and keeps order. One person starts from a rough brief, works it into an intent by interview, takes the layers the project needs, has the thinking attacked by blind reviewers and gets outputs for every audience generated from the documents. One closing sentence says what it technically is: a git repository of slash commands, isolated agents, templates, scripts and conventions, bound to no domain. One sentence then points at the course page of the teaching videos (the address the pinned facts give): the videos of the course, each a real session of the forge cut to a few minutes, made from screenplay renders and played on a page in the browser, the place to see the forge at work before reading on.
- inputs:
  CLAUDE.md#What this workspace is
  CLAUDE.md#Roles
  projects/forge/10-intent.md#Essence
  projects/forge/10-intent.md#POS.0780
  projects/forge/10-intent.md#POS.0600
  projects/forge/recipes/readme.md#Pinned facts (not rendered)
  projects/forge/recipes/readme.md#Instructions
  .claude/reference/repository-layout.md
- links:
  `docs/start/install.md`: what must be on the machine and how it gets there.
  `docs/about/what-it-is-and-is-not.md`: the longer explanation of what the forge is, is not, and why.
  `docs/about/the-screenplay-and-its-player.md`: what the teaching videos are made of and where they are played.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no commands, no file names, no conventions, no history of the project, no name of a person, no instance fact, no version number; no address but the course page's and none of the other pinned facts; no list of the videos and no count of them; nothing of the readme recipe's Instructions beyond the interview, the outputs for every audience and what the videos are; no reason why the forge runs in Claude Code, which no input records.
- made: derived
- evidence: CLAUDE.md, What this workspace is, gives the identity sentence, that the forge runs in Claude Code, Anthropic's agent for the command line, and that the slash commands, the skills, the agents and the hooks are its mechanisms; Roles the two roles; the Essence the reviewers blind to the conversation, named there as AI reviewers, and the unconstrained subject matter; POS.0780 where a run ends and that the mechanics are domain-agnostic; POS.0600 the name; the pinned facts the course page, that a player page plays one file per video made from a screenplay render, and what each video shows; the recipe's Instructions the elicitation interview that forges the intent, the outputs generated for every audience, and that every video is a real session cut to a few minutes. The technical sentence is composed from CLAUDE.md, What this workspace is (the mechanisms of Claude Code the forge is told through) and the layout of the engine's root (the core file, the skills and agents, the templates, the scripts, the engine's own git), with the Essence's domain sentence.
- state: regenerate

### docs/start/install.md
- title: Install what the forge needs
- line: What must be on your machine, and in what order, before the forge runs?
- kind: how-to
- reader: user
- says: Steps in the order a newcomer needs them, each with what you see when it worked: git, version 2.36 or newer where `/setup` is to write the identity per host; Python 3.8 or newer on PATH as a real executable named `python` (the scripts and the two hooks are Python and the hooks are started without a shell; the package or symlink the pinned facts name for Linux and macOS); Claude Code with a paid subscription, installed by the lines the pinned facts give, signed in on first run; clone the engine from its public home (never copy it: the scripts refuse an engine that is not a repository); always start `claude` from the engine root. One sentence that the engine is all a user clones: the forge's own project, `projects/forge`, is a repository of its own, needed by no user and cloned beside the engine only by whoever develops it (the how is the page on making a change, linked). One line on platforms, as the owners say it: the scripts are written to run unchanged on Linux and macOS; the engine's tests run in CI on Linux and Windows at every push, the git scripts, the ledger, the light check and the git hook's judgement among them; the conversions are tested only for their failure without the tool, the per-prompt hook is a writing rule until a run says otherwise, and nothing has run on macOS, where the whole set is the writing rule alone. The optional tools last, each resolved from PATH and installed by no script: markitdown through pip for `/ingest`'s conversions; pandoc for the plain Word and PowerPoint files of `/render`; Pillow and ffmpeg for the video format of a screenplay (the player format needs nothing beyond Python); the document-skills plugin for `/publish` unless Claude Code already brings the docx and pptx skills; the command-line tool of a second engine for a research on two model families (today `agy`, the row `antigravity`, at version 1.1.1 or newer): the forge asks only that it is on PATH and signed in once, how it is installed and signed in being the tool's own documentation's, the forge carrying no key or account; GitHub's command-line tool `gh`, on PATH and logged in, for the lines of the state map that say what waits on GitHub outside git and how what GitHub ran ended, for the reading of that result after a push, and for `/github`, which reads an issue or a discussion and posts a reply; without it the lines say that they could not read and why, and everything else works; pytest, `python -m pip install pytest`, the one thing a contributor installs beyond `python` to run the engine's tests, which a user never runs. Closes by pointing at the first setup. One worked example: the sequence as typed, with placeholders.
- inputs:
  projects/forge/recipes/readme.md#Pinned facts (not rendered)
  CLAUDE.md#Portability
  CLAUDE.md#The system's own project
  projects/forge/10-intent.md#POS.0830
  projects/forge/10-intent.md#POS.1880
  projects/forge/10-intent.md#POS.1930
  projects/forge/10-intent.md#POS.1980
  .claude/settings.json
  scripts/hook-walkthrough.py
  scripts/hook-git.py
  scripts/forge-config.py
  scripts/forge_repos.py
  scripts/forge-status.py
  scripts/forge-ci.py
  scripts/forge-github.py
  scripts/doc2md.py
  scripts/forge_tools.py
  scripts/md2video.py
  scripts/forge-engine.py
  .claude/skills/test/SKILL.md
  .claude/skills/ingest/SKILL.md
  .claude/skills/forge/SKILL.md
- links:
  `docs/start/what-it-is.md`: what you are installing, in one paragraph.
  `docs/start/setup.md`: the first run, `/setup`.
  `docs/use/research-a-topic.md`: the research that uses a second engine.
  `docs/use/run-the-tests.md`: the tests a contributor runs with `/test`.
  `docs/extend/how-a-change-is-made.md`: how whoever develops the engine clones the forge's own project beside it and sends a change.
  `docs/reference/scripts.md`: every script with what it needs and its options.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no account, no author line, no e-mail; no address other than those the pinned facts give: the engine's public home, the course page and the install lines of Claude Code, which carry the tool's own addresses and may stand; no address of the forge's own project's repository; nothing of the readme recipe beyond its pinned facts; no platform-specific path; no claim of a run on macOS and none on Linux beyond what CLAUDE.md, Portability, and POS.0830 say; no issue, pull request or user the intent cites for the run on Linux; nothing on the identity per host or the registration of the merge driver beyond the git version they need (the setup page's); no mention of PowerShell; nothing of the script bodies below their headers; no install line for the second engine's tool, which is its own documentation's; no vendor or model family named for the second engine beyond `antigravity` and `agy`; no date or probe from the engine script's header; no count of tests; no discussion or pull request of the forge project; nothing of the cut of the forge's own project as a story.
- made: derived
- evidence: the pinned facts own the prerequisites, the `python` remedies, the Claude Code install lines, "clone, not copy", "start from the engine root", the script prerequisites and the addresses; CLAUDE.md, Portability, gives Python 3.8 or newer, the tools resolved from PATH, the tests in CI at every push and what of the rest is a writing rule; CLAUDE.md, The system's own project, and POS.1980 that the forge's own project is a repository of its own beside the engine, cloned by whoever develops the engine and needed by no user; POS.0830 the portability rule with the reason, the run in CI on Linux and Windows with what it covers and that nothing has run on macOS; POS.1880 that the installation and the login of an engine's tool are the tool's own documentation's and the forge asks only that it is on PATH; the `/test` skill that pytest is the one thing a contributor installs, by `python -m pip install pytest`, and POS.1930 that a user never runs the tests and installs nothing for them; `.claude/settings.json` starts both hooks through `python`, and the two hook headers say what each needs; `forge-config.py`'s header that the identity stanzas need git 2.36 or newer; `forge_repos.py` refuses an engine that is not a clone; the headers of `forge-status.py`, `forge-ci.py` and `forge-github.py` what each needs `gh` for and what is said without it; the `/forge` skill that the state map relays those lines; the `/ingest` skill that its conversions run through `doc2md.py`; `doc2md.py` gives the pip line; `forge_tools.py` owns what pandoc and the claude engine need; `md2video.py`'s header what the video and the player formats need; `forge-engine.py`'s header that the engine's tool is found on PATH, the version floor of the one row, and that the login is the user's, made once outside the forge. The order is the writer's, by when each piece is first needed.
- state: regenerate

### docs/start/setup.md
- title: Set up the forge
- line: What does `/setup` ask and write on the first run after cloning?
- kind: how-to
- reader: user
- says: The first run, before any other work: `/setup`. What you see, step by step: `CLAUDE.local.md` created from its template by a short interview, one question at a time, the conversation language first, then who the principal is by role, then the principal's short handle, which stands as the author of every history record he decides; the file is gitignored and never committed, and on an instance that already has it `/setup` only offers the lines it lacks. Then the git identity, which is git's: `python scripts/forge-config.py` first shows what the global git configuration holds; you name the hosts you push to with a name and an e-mail for each, or leave it for later; on your word one call per host, `python scripts/forge-config.py --identity <host> <name> <email>`, writes the per-host stanzas and the identity file beside the global file, and a stanza or identity file that differs is reported and left unless you accept `--replace`; then the global guard, `--guard`, and where a global name or e-mail survives, `--guard --unset-identity`, since the guard only bites once that identity is gone. Where git reads another global file in another place (a network home at work, a local profile at home), `/setup` runs once in each. Then, once per machine and once in each such place, on your word, the registration of the merge driver `ours` and the git settings it needs, `python scripts/forge-config.py --register`, with `--zdiff3` offered apart; they hold for every repository on the machine, and renormalize only evens line endings at a merge. Declined, the commands are printed for you to run by hand; nothing already set is overwritten; `python scripts/forge-status.py` reports the registration afterwards. The identity is verified by git at the first `/import-project`. Then `.claude/settings.local.json`, created with the session model set to Fable, the strongest model, on which the whole forge including the blind reviewers runs, or the strongest model the account lists, changeable with `/model` or by editing the file. Then the forge's status line offered once, optional, switched on by your word through `python scripts/forge-statusline.py --on`, a status line of your own replaced only with `--on --replace` offered apart (one sentence, link). It ends by pointing at `/new-project` or `/import-project`. One sentence says that the course page of the teaching videos (the pinned address) shows the forge at work, one job per video, before you start a project of your own. One worked example with placeholder values. Prerequisite: the install page.
- inputs:
  .claude/skills/setup/SKILL.md
  templates/CLAUDE.local.md
  scripts/forge-config.py
  scripts/forge-status.py
  projects/forge/recipes/readme.md#Pinned facts (not rendered)
- links:
  `docs/start/install.md`: what must be on the machine first.
  `docs/start/first-result.md`: from a new project to a saved intent in one sitting.
  `docs/use/switch-on-the-status-line.md`: what the status line shows and how it is switched on and off.
  `docs/about/persistence-in-git.md`: why the identity is git's, why the scripts are the only door and what the merge driver `ours` is for.
  `docs/reference/configuration.md`: the instance files and settings, field by field.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no example host, name, handle or e-mail that could be real (the script's example name and address become `<name>` and `<email>`); no instance value; no path of a machine's global git configuration file; nothing of the skill copied as an instruction to Claude; no address but the course page's and none of the other pinned facts; no merge driver of the forge's own for record files, which the forge does not have; nothing of the status script's lines on GitHub, which are the state map's; no contents of the status line beyond the one sentence.
- made: mirrored
- state: regenerate

### docs/start/first-result.md
- title: Get a first result
- line: How do you go from nothing to a saved intent in one sitting?
- kind: how-to
- reader: user
- says: One sitting, every act outside Claude a step of its own: `/new-project my-idea` scaffolds the files; when asked, paste a brief (a five-line sample brief, generic and invented, is given on the page) and say it is finished, so it is approved; `/forge intent` mines the brief into the first intent through an interview, one question per message, written once at the round's end on the word `write`; in your own terminal at the engine root, `git -C projects/my-idea init -b main`, the one-off act Claude is not allowed to run, a remote optional; `/save`, which runs the light check and commits and pushes, and which names its cause when it commits nothing. One line that "not under git" until then is a fact, not an error. The other door: `/import-project <git-url>` then `/forge <project-slug>`. One sentence points at the course page of the teaching videos (the pinned address), where this sitting is shown on real work. Prerequisite: setup.
- inputs:
  projects/forge/recipes/readme.md#Instructions
  projects/forge/recipes/readme.md#Pinned facts (not rendered)
  .claude/skills/new-project/SKILL.md
  .claude/skills/forge/states/brief.md#Course
  .claude/skills/forge/states/intent.md#Course
  .claude/skills/walkthrough/SKILL.md#The elicitation interview
  .claude/skills/walkthrough/SKILL.md#From verdicts to the write
  .claude/skills/save/SKILL.md
  .claude/skills/import-project/SKILL.md
- links:
  `docs/start/setup.md`: the first run that comes before.
  `docs/use/start-a-project.md`: the full job of starting a project.
  `docs/use/bring-in-an-existing-project.md`: a project you already have, cloned into `projects/`.
  `docs/use/forge-the-intent.md`: the full job of iterating the intent.
  `docs/use/save-your-work.md`: what a save does and asks.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no explanation of what a brief or an intent is beyond one clause each; no instance slug (use `my-idea`); no theory of elicitation; no address but the course page's; nothing of the readme recipe but its Quickstart instruction (Section 5), its sentence that every video is a real session of the forge, and the pinned course address; no author line; nothing of the forge's own project beyond that a user never needs to open it; no address of the forge's own project's repository.
- made: derived
- evidence: the sequence and the git step are the readme recipe's Quickstart instruction, which also says that Claude writes nothing into git itself; what each step does for the person is read from the skills and the two Courses; one question per message is the walkthrough skill's section on the elicitation interview and the word `write` its section on the write; "not under git" as a property and not a defect is the new-project skill's; the course page is the pinned facts', and that the videos are real sessions the recipe's instruction for its section on the videos. The sample brief is invented by the writer as a generic shape.
- state: regenerate

## use

### docs/use/start-a-project.md
- title: Start a project
- line: How do you scaffold a thought project or a library with `/new-project`?
- kind: how-to
- reader: user
- says: `/new-project <slug>`: a thought project (the chain) or a library (`lib-` prefix, material only); the kind and the language of the chain artefacts are asked where your words leave them open and written once into the project file `project.md`. What the command creates for each kind, files only, never git: for every project the project file, `.gitattributes` from its template and `.gitignore` from its template, which keeps the ledger, the lock files of an open Office document and the files an operating system leaves in a folder out of git; for a thought project beside them `sources/`, `reviews/`, `challenges/`, `research/` and `threads/`, the two resource indexes, `decisions.md` and the readme and release-notes recipes with their history companions; for a library only the indexes and the readme recipe. The founding brief is asked for at once and handed to the brief procedure; the intent and lower layers are born at their first `/forge <state>`; the ledger is made once by its script; `logo.png` is optional. The one-off act that is yours: `git -C projects/<slug> init -b main`, then a remote if wanted. One worked example with `<slug>`.
- inputs:
  .claude/skills/new-project/SKILL.md
  templates/project.md
  templates/gitignore
- links:
  `docs/use/write-a-brief.md`: composing the founding brief.
  `docs/use/share-material-through-a-library.md`: what a library is for.
  `docs/about/projects-and-the-engine.md`: why a project is a repository of its own and what its project file declares.
  `docs/about/languages.md`: why a project declares one output language.
  `docs/reference/repository-layout.md`: every file of a thought project and of a library.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no instance slug; nothing of the brief procedure; no git beyond the one act the skill names; no file of ID reservations, which the command does not create.
- made: mirrored
- state: regenerate

### docs/use/bring-in-an-existing-project.md
- title: Bring in an existing project
- line: How do you clone a project you already have into `projects/` with `/import-project`?
- kind: how-to
- reader: user
- says: `/import-project <git-url>` clones the repository through the clone script into `projects/<repository name>`, never overwriting, and relays the script's facts: the last commit, the origin, the identity git resolves (none means the save script will commit nothing; the script names the way out, `/setup` or `python scripts/forge-config.py --identity <host> <name> <email>`), and the project file with its kind and language, or, where the project has no project file, that it is of the shape before the migration and the one remedy is `/migrate`; a project with neither a project file nor a ledger was not made by the forge, a fact, not a defect. Nothing is written into the project. Work starts by selecting it, `/forge <slug>`. A project already on this machine, in a repository of its own, in another's or in none, is not cloned: you copy or link it into `projects/<slug>` by hand, and the forge knows it from `/forge <slug>` on. One sentence that the forge's own project is brought in the same way by whoever develops the engine, its repository named `forge` so that it lands in `projects/forge` without a rename, and that a user never needs it. The script's messages under "If something goes wrong". One worked example with `<git-url>`.
- inputs:
  .claude/skills/import-project/SKILL.md
  scripts/forge-clone.py
  templates/project.md
  projects/forge/10-intent.md#POS.1980
- links:
  `docs/use/see-where-a-project-stands.md`: the `/forge` map that follows.
  `docs/use/migrate-a-project.md`: what to do with a project of the shape before the migration.
  `docs/use/upgrade-the-engine.md`: what to check when a project was written to older conventions.
  `docs/about/projects-and-the-engine.md`: why every project, the forge's own among them, is a repository of its own.
  `docs/start/setup.md`: the identity step, when git resolves no identity for the clone.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no URL with a real host (`<git-url>`; the script's `example.com` may stand); no address of the forge's own project's repository; no identity example beyond the placeholders `<host>`, `<name>` and `<email>`; nothing of the fixture flag the script prints; nothing of the cut of the forge's own project as a story.
- made: mirrored
- state: regenerate

### docs/use/see-where-a-project-stands.md
- title: See where a project stands
- line: What does the bare `/forge` map tell you about a project, and what does `/ledger` tell you?
- kind: how-to
- reader: user
- says: Bare `/forge [slug]` first makes the project's ledger with its script, then reports the state map: the kind and the language from the project file, and whether the project is under git, as the status script reports it and as a fact; a library stops after its material and the git line; the artefacts with versions and status, the briefs with their mining state; which target states can be worked from here; stale renders and stale published files; the libraries it needs and whether each is cloned alongside; what waits on the principal: of the open threads, those something waits on and the high ones named in words with the ID following in brackets as an address, the rest as a count by priority, the full list being `/thread`'s; of whatever else waits, the few live matters in words and the rest as a count; a recommended next step and, where more than one matter waits, the offer of a walkthrough. The last word is the state of the engine and of the project against the origin (up to date, behind, ahead, diverged, no upstream, unreachable with git's own reason, no origin) with that state's one offer, and, from the same run of the status script, what waits on GitHub outside git (the open pull requests, the open issues and the discussions nobody of the repository has answered, one line each) and how what GitHub ran on the origin's head ended, or the one line saying it could not read them and why (no `gh`, an origin that is not GitHub, no login, no network); the offer is to look at it before anything is written into the project, an issue or a discussion through `/github <number>`, a failing run through a round that fixes it, and the map runs none of it. For the forge's own project the status script shows two repositories, the engine and the project beside it, since `forge` names the whole in the commands of git. A project of the shape before the migration is said so and nothing more. `/ledger [slug]` makes the ledger and gives the same report from it, for one project or all; the lines the ledger script could not parse and its Reports section are read aloud, and fixing them is the light check's. One worked example of a map, generic: the matters waiting on the principal shown as sentences in words, the place of the ID left as the bracket a reader would see and never a number, since no ID of any project may stand on a page.
- inputs:
  .claude/skills/forge/SKILL.md
  .claude/skills/ledger/SKILL.md
  scripts/forge-status.py
  templates/project.md
  templates/ledger.md#Reports
- links:
  `docs/about/the-ledger.md`: what the ledger is made from and why nobody writes it.
  `docs/use/set-a-matter-aside.md`: the full list of the open threads, and how a thread is born and taken up.
  `docs/use/pull-from-the-remote.md`: the offer the map makes when a repository is behind.
  `docs/use/take-up-what-a-visitor-wrote.md`: `/github`, which takes up an issue or a discussion the map lists.
  `docs/about/what-the-forge-reads-on-github.md`: why the map says what waits on GitHub and how what it ran ended.
  `docs/use/migrate-a-project.md`: what to do when the map says a project is of the old shape.
  `docs/use/walk-through-a-list.md`: how the matters waiting on the principal are worked.
  `docs/about/projects-and-the-engine.md`: why `forge` names the engine and the forge's own project beside it.
  `docs/reference/ledger.md`: the ledger's tables and state words.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no description of `/forge <state>`; no staleness definition beyond a pointer; no content of a real project; no ID of the chain, not even a placeholder one, in the example; no worktree or branch suffix of a slug, which is not built; no pull request, discussion or number of the forge project; no slug from the status script's examples.
- made: mirrored
- state: regenerate

### docs/use/write-a-brief.md
- title: Write a brief
- line: How do you compose or finish a brief with `/forge brief`?
- kind: how-to
- reader: user
- says: `/forge brief [name] [slug]` composes or finishes `00-brief.md`, or `00-brief-<name>.md` for a later whole. The three ways the text arrives and what happens with each: pasted whole, begun outside, born in the forge from a rough idea with Claude active at the opening, research and ingest proposed and run on your word. What you can ask for: a structure given to the text without a word changed; `??` for Claude's opinion. Free form, no IDs, approved only on your explicit word, mined by `/forge intent` when you say so; how far each brief is mined is shown in the ledger's Briefs table. One worked example of the exchange, generic.
- inputs:
  .claude/skills/forge/states/brief.md
  templates/brief.md
- links:
  `docs/about/the-brief.md`: what a brief is and why it is rough on purpose.
  `docs/use/research-a-topic.md`: the research step the brief's finding uses.
  `docs/use/register-a-source.md`: the ingest step the brief's finding uses.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no restatement of the Map's areas; nothing of the Partner block as instruction to Claude; no language rule beyond "kept in the language it is written in".
- made: mirrored
- state: keep

### docs/use/forge-the-intent.md
- title: Forge the intent
- line: How do you iterate the intent with `/forge intent`, round by round?
- kind: how-to
- reader: user
- says: `/forge intent [slug]` iterates `10-intent.md`: the briefs mined whole by whole, briefs offered before threads; or a round from an open thread, a new word of yours or what the recipients sent back. One theme at a time, the reality check last; answers carried in the conversation and written once per round on `write`, Claude reflecting the round back first; resolved threads move into positions or rejections and are closed. The open threads are files in `threads/`, one per thread, read with the intent; each says in its header what it concerns, where it came from, whose it is, when it is taken up and whether it is open; an unfinished conversation is saved into its thread before the session ends, and how a thread is born, kept and closed is the thread command's (one sentence, link). The round ends by naming what changed and what stays open, naming the layers that can follow or offering the approval. `/challenge <persona> intent` is offered as the independent reality check. One worked example of a round, generic.
- inputs:
  .claude/skills/forge/states/intent.md
  templates/intent.md
  templates/thread.md
- links:
  `docs/about/the-intent.md`: what the intent holds and why it is rewritten for coherence.
  `docs/use/set-a-matter-aside.md`: how a thread is born, taken up and closed with `/thread`.
  `docs/about/working-methods.md`: the named ways the conversation runs.
  `docs/use/challenge-the-thinking.md`: running the independent reality check.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no ID scheme; no restatement of the Map; no Partner text as instruction to Claude; no position or thread of the forge project; no renumbering of a thread at a merge, which is not built; nothing of the rules of a thread beyond the one sentence and the link.
- made: mirrored
- state: keep

### docs/use/set-a-matter-aside.md
- title: Set a matter aside as a thread
- line: How do you set a matter of a project aside with `/thread`, see what is open and take a thread up again?
- kind: how-to
- reader: user
- says: `/thread [text | THR.NNNN] [slug]` works the threads of a project, each one matter set aside to be taken up later: a task, a question, a decision to make, an idea; the forge does not ask which. Bare, the ledger is remade and the open threads are printed from it in the ledger's order; nothing is written. With a text, the birth: Claude first looks whether the project already has an open thread on the matter and, where it has, proposes a continuation of that one; otherwise it drafts the thread whole from what you said and shows it once: the matter, what is known of it, what will close it, what it concerns, where it came from, its priority and what waits on it. What you said is taken as said; what you did not say Claude proposes, the priority and what waits on it among it, marked as its proposal; it asks a question only where the matter itself is unclear, never on the form. The draft closes with the verdict line, and `accept` writes the thread as shown, a file of its own in `threads/` under the next free number; an input that holds several matters is shown as several threads in the one draft. A thread is born on your command only: from your own word, from a document you name, or from Claude's synthesis when you ask for it; one from an issue or a discussion of the project's GitHub repository is opened after that is registered as a source, its origin the path of the file (one sentence, link); Claude may say that a matter deserves a thread and drafts one when you say so. With an ID, the thread taken up: Claude reads it and says where the matter stands and what is open now; the work then runs as the matter needs, and where it changes an artefact, a recipe or a work product, through that document's own command; at its end, on your word, what was reached is saved into the thread as one dated paragraph, or the thread is closed, what was decided written where it belongs first, so that nothing decided stays in the closed thread alone. Closing is a last dated paragraph saying how the matter ended and where what was decided now stands; the closed file is never changed again, and what returns is a new thread citing the old one. Claude keeps the form of a thread by itself and asks nothing about it; when it sees that a thread is settled, that what waited on it is done or that its priority no longer fits, it says so once and proposes the change: it never closes a thread, changes its priority or sorts the threads on its own judgement. A thread without a priority is read as medium and one without an owner as owner not said. One worked example: a birth from one sentence with the draft and the verdict line, and a thread taken up, generic, the ID shown as `<ID>`.
- inputs:
  .claude/skills/thread/SKILL.md
  templates/thread.md
  templates/ledger.md#Waiting on principal
- links:
  `docs/about/threads.md`: what a thread is, what it holds and does not, and why threads are files of their own.
  `docs/use/see-where-a-project-stands.md`: the `/forge` map, which names the threads something waits on and the high ones and counts the rest.
  `docs/use/forge-the-intent.md`: the round of the intent a thread is often taken up in.
  `docs/use/take-up-what-a-visitor-wrote.md`: how an issue or a discussion is registered before a thread is opened from it.
  `docs/use/walk-through-a-list.md`: the verdict line the draft of a thread closes with.
  `docs/reference/ledger.md`: the Waiting list the open threads are printed from, and its order.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no thread of any real project and no number of one: the synopsis carries `THR.NNNN` as the table of commands has it, and the example shows `<ID>`; no record line copied from the history template beyond naming that the birth and the closing are recorded; no rule on how a project's threads are sorted, which the skill leaves to the principal's word; nothing of the skill copied as an instruction to Claude; no renumbering at an ID clash beyond a pointer.
- made: mirrored
- state: keep

### docs/use/distil-an-assignment.md
- title: Distil an assignment
- line: How do you derive the assignment from the intent with `/forge assignment`?
- kind: how-to
- reader: user
- says: `/forge assignment [slug]` derives `20-assignment.md` from the intent in a joint pass of three phases: questions up front, one per message; the recast with a provenance map; the walkthrough by group, one verdict per group. A substance change goes to the intent first; a wording fix is made directly. After the pass `/critique essence` is offered, then the approval. Items in the Requirement style. One worked example of a group's walkthrough item, generic.
- inputs:
  .claude/skills/forge/states/assignment.md
  templates/assignment.md
- links:
  `docs/about/the-assignment.md`: what makes an assignment complete.
  `docs/reference/requirement-style.md`: the rule set of the items.
  `docs/use/critique-the-documents.md`: running the essence lens.
  `docs/use/spin-off-a-group.md`: a requirement group that becomes a project of its own.
  `docs/use/write-a-brd.md`: the business requirements that may be broken out of the assignment next.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no restatement of the Requirement style rules; no ID numbering rules; no item of a real project.
- made: mirrored
- state: keep

### docs/use/write-a-brd.md
- title: Write a BRD
- line: How do you break an assignment, an intent or a document someone gave you into business requirements with `/forge brd`?
- kind: how-to
- reader: user
- says: `/forge brd [slug]` iterates `30-brd.md`, the business requirements. When asking for it you name its parent: the assignment (read with the intent and the threads), or the intent where the project has no assignment. A file someone else gave you (a transcript, an offer, a document) is registered first with `/ingest` and yields a draft that is always a work product in `work/`, never `30-brd.md`; to have it in the chain, an intent is first handed over from the same file. Around the parent the forge reads the decisions, the ledger, the resource indexes of the project and of every library it depends on, and the instance's roster of areas: a library document of the instance, cited by path, that names the areas of the enterprise a BRD must consider and which of them are mandatory; a project with no enterprise around it has no roster, writes `Roster: none` and walks the area against nothing. The ways in, and what you see in each: found together, questions up front one per message on the stakeholders, the scope of the document and the phasing, then the whole draft with its provenance map, then a walkthrough by group with the touched areas of the enterprise one per item; on your word drafted automatically, Claude asking nothing and returning the draft with the provenance map, what he assumed and the list of what must be supplied from outside, in two parts, what the forge already holds by path and what must be fetched, an open question with no owner marked `owner: unassigned` until you name a role, every open question saying by `blocker: yes` or `blocker: no` whether it blocks estimation; a parent that moved, and the pass runs on what changed; a wording fix, made directly. Where a draft of the first two ways lands, in the chain or as a quick look in `work/`, is your word when you ask. The round ends by naming what changed, what stays open and what must come from outside, and offers the approval; the stakeholders' sign-off is your organisation's act, recorded outside the forge or as a decision where you want it kept. The reviewers offered for it: `/critique essence` and `/critique clarity`, `/challenge business-analyst`, `/check brd`. One worked example with `<slug>`, generic.
- inputs:
  .claude/skills/forge/states/brd.md
  templates/brd.md
- links:
  `docs/about/the-brd.md`: what a BRD is, what it holds and why the forge names what it cannot know.
  `docs/use/work-a-work-product.md`: the work product a BRD from someone else's file becomes.
  `docs/use/register-a-source.md`: registering the file put in.
  `docs/use/share-material-through-a-library.md`: the library a roster of areas is kept in and cited from.
  `docs/use/write-user-stories.md`: the stories that may be broken out of a BRD next.
  `docs/about/open-questions.md`: how an open question is written and what its mark of blocking is for.
  `docs/use/challenge-the-thinking.md`: running the business-analyst persona.
  `docs/use/check-conformance.md`: running the `brd` check.
  `docs/reference/requirement-style.md`: the rule set of a BRD's items.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no library path, company, group standard or fork of an instance; no item of a real project; no trial, transcript or vendor; nothing of the Partner block as an instruction to Claude; no restatement of the Map's areas or of the Requirement style; no thread number.
- made: mirrored
- state: keep

### docs/use/write-user-stories.md
- title: Write user stories
- line: How do you break a BRD, or a small change of the intent, into user stories with `/forge user-stories`, and hand the stakeholders their export?
- kind: how-to
- reader: user
- says: `/forge user-stories [slug]` iterates `35-user-stories.md`. When asking for it you name its parent: the BRD, read with the layers above it, or the intent where the change is small, the ask precise and without further impact and you say so; whether the ask suffices is your word, and Claude may say why he thinks it does not. A requirements document of someone else, registered first with `/ingest`, yields stories that are a work product in `work/`, never `35-user-stories.md`. What you see, step by step, in the default way, handing over: Claude walks the Map alone and returns first the cut, the name of every story with a short description of what it covers and the items of the parent no story serves, named by what they say, for your word; only on the cut agreed he drafts the whole stories, asks nothing and returns the draft; the stories are then walked story by story, one per message with the verdict line; a story whose parent does not suffice turns the walk into an interview on that story, one question at a time; a question of a story is a TBC item inside it, with its owner and its mark, `blocker: yes` where it blocks the delivery and `blocker: no` where it does not; a parent that moved runs the pass on what changed; a wording fix is made directly. Nothing is derived from the draft before you have judged it. The round ends by naming what changed and what stays open and offers the approval; the stakeholders' approval of the whole is your organisation's act, recorded in the decisions where you want it kept. The reviewers offered: `/check user-stories` for the mechanics, `/critique clarity` with the Story style, `/critique essence` for drift from the parent. The export the stakeholders receive is a render and never the artefact: `/recipe user-stories-export` composes its recipe through a short interview (the input, the section heading and the purpose line), `/render user-stories-export` writes `renders/user-stories-export.md`, one heading per story with its parts on lines of their own, no table, no line wrapped, each question on one line with its ID, its owner and `(blocker)` at the end where it blocks, every reference to a POS left out since the stakeholders never see the intent, ready to be pasted into a wiki or a tracker. One worked example with `<slug>`, generic: the cut, one story walked, the export of that story.
- inputs:
  .claude/skills/forge/states/user-stories.md
  templates/user-stories.md
  .claude/skills/recipe/genres/user-stories-export.md
  templates/recipe-user-stories-export.md
  CLAUDE.md#Working methods
- links:
  `docs/about/the-user-stories.md`: what the stories are, what a story holds and why the export leaves the intent out.
  `docs/use/write-a-brd.md`: the usual parent of the stories.
  `docs/use/work-a-work-product.md`: the work product stories from someone else's document become.
  `docs/use/walk-through-a-list.md`: the walk of the draft, one story per message.
  `docs/about/open-questions.md`: how an open question is written and what its mark of blocking is for.
  `docs/about/working-methods.md`: handing over, the way of composing in which Claude works an artefact alone and returns a proposal for the principal's judgement.
  `docs/use/compose-a-recipe.md`: the genre interview every recipe runs through.
  `docs/use/render-an-output.md`: the render that makes the export.
  `docs/use/check-conformance.md`: running the `user-stories` check.
  `docs/reference/requirement-style.md`: the Story style of a story's parts.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no restatement of the Story style or of the Map's areas; no story of a real project; no product name of a wiki or a tracker; no source file of the forge project named; nothing of the Partner block as an instruction to Claude; no thread number; nothing of the Working methods beyond the sentence of Handing over that nothing is derived from a proposal before the principal's judgement.
- made: mirrored
- state: keep

### docs/use/design-the-solution.md
- title: Design the solution
- line: How do you iterate the solution design with `/forge solution-design`?
- kind: how-to
- reader: user
- says: `/forge solution-design [slug]` iterates `40-solution-design.md` from the lowest layer above it, the intent alone, the assignment, the BRD or the user stories. Whether one is worth writing is yours to say; the ways in: no design yet, a layer above that moved, the thing changed below, a wording fix. Every pass makes the coverage map. An open question carries its owner, the mark whether it blocks realisation and what would close it (one clause, link). What cannot be realised goes back to the intent as a thread. `/challenge <persona> solution-design` is offered once the design stands; the persona `architect` exists for it. One worked example, generic.
- inputs:
  .claude/skills/forge/states/solution-design.md
  templates/solution-design.md
  .claude/agents/challenger-architect.md
- links:
  `docs/about/the-solution-design.md`: what a solution design holds.
  `docs/about/open-questions.md`: how an open question is written and what its mark of blocking is for.
  `docs/use/challenge-the-thinking.md`: the challenge of the design.
  `docs/reference/challenger-personas.md`: the personas of today, the architect among them.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no shape of a SOL item beyond one sentence; no item of the forge's own design; nothing of the persona's Lens beyond that it reviews a solution design.
- made: mirrored
- state: keep

### docs/use/work-a-work-product.md
- title: Work a work product
- line: How do you make an output of the project with work of its own, a model, an analysis, a worked task, with `/work`?
- kind: how-to
- reader: user
- says: `/work [name] [slug]`: bare, the roster of the project's work products from the ledger's Work table, made by its script, each with its file, its specification and version, its inputs, when it was made and its state (`current`, `stale`, `by hand`); with a name, the specification `work/<name>.spec.md` is born on your word from its template with its history companion, worked with you (handed over, or found together by interview), reflected back and written once per round; the file `work/<name>.<ext>` is made from it on your word, as its `## Making` section says, and the making is recorded in the specification's history, from which the Work table reads `current`. A file you have worked by hand and do not want remade is `by hand` on your word; Claude never remakes it on its own; a change of the way or the why made in it is carried into the specification in the same round. Where `## Making` names a line `output: docs/articles/<name>.<ext>`, the file is also copied as it lies into the engine's public folder of articles, the copy scanned for instance facts (`python scripts/docs-check.py --file <copy>`), a hit said aloud for you to judge, the documentation's index renewed so that it lists the article, and you read the file before the engine is saved (the why: one clause, link). A conclusion that is to hold goes into the intent first. One worked example with `<name>`.
- inputs:
  .claude/skills/work/SKILL.md
  templates/work.md
  templates/ledger.md#Work
- links:
  `docs/about/the-work-product.md`: what a work product is and why it is neither an artefact nor a render.
  `docs/about/the-public-folders.md`: the engine's folder of articles and why a project's file is made public there.
  `docs/use/forge-the-intent.md`: where a conclusion that is to hold goes.
  `docs/reference/ledger.md`: the Work table and its state words.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no work product of a real project; no ID numbering rules beyond naming ASM and TBC; nothing of the skill as an instruction to Claude; no record line copied from the history template.
- made: mirrored
- state: keep

### docs/use/register-a-source.md
- title: Register a source
- line: How do you store, register and catalogue a file, a web page or pasted text with `/ingest`?
- kind: how-to
- reader: user
- says: `/ingest [file | address] [slug] [--bundle name]`: with a file, that document; with text pasted into the conversation, the text as `sources/<slug>.md`; with a web address (`http://` or `https://`), the one page behind it, your command being your word for its download, no link on it followed: `scripts/doc2md.py` downloads it into the engine's working folder and converts it, the extract is the source with no question of conversion, and it is cut without a question to the page's own content (what the site puts around it goes, the content stays word for word with its title, date and author), the reply saying what was cut, its date the page's own where it says one; with `--bundle <name>`, the file into a bundle of one origin that keeps arriving, born at its first file, each file immutable from its own registration; bare, a sweep for unregistered files and a report of files changed since registration. Personal matter stops the command before storing. Every binary gets one question, convert to Markdown? Yes: `scripts/doc2md.py` makes the extract, which is then the source; no: the binary is the source as a functional thing. A related set that arrives whole is a bundle with its own index. Before the index entry is written Claude asks what the source is for; the answer is its Role, or Claude infers it on your word and marks it so. The entry carries the source's date, best effort and never asked, and its form. A document of another project, a library's among them, is cited by path in an entry and not copied; the ledger finds the citation by itself. Registration is not intake. The reply is two lines at most. One worked example, generic.
- inputs:
  .claude/skills/ingest/SKILL.md
  scripts/doc2md.py
  templates/index.md
  templates/index-bundle.md
- links:
  `docs/about/sources-and-research.md`: why sources are immutable and why registration is not intake.
  `docs/use/share-material-through-a-library.md`: citing a library's document.
  `docs/reference/scripts.md`: `doc2md.py`, its formats, the web address and what it needs.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no example file with a real name; no real web address (`<address>` in the example); no ledger column detail; nothing of the skill as an instruction to Claude; no example of a real bundle (issues, minutes of a named body).
- made: mirrored
- state: regenerate

### docs/use/research-a-topic.md
- title: Research a topic
- line: How do you get a planned, checked and indexed research with `/research`, quick or deep, on one model family or two?
- kind: how-to
- reader: user
- says: `/research [--quick | --deep [--engine <name>]] <topic> [slug]`. Two depths: `--deep` is a plan of several cards and a bundle `research/YYYY-MM-DD-<topic>/` with the plan and the synthesis at its head and one note per card per engine; `--deep --engine antigravity` adds a second engine of another model family, which reads the draft plan and answers every card on the same packet; `--quick` is one card answered on the session model alone and filed as one note. Without the word Claude proposes the depth with its reason, and you decide. What happens, step by step: Claude asks what the research serves and what you already know or want left out, one question per message, and names the notes and sources it will build on; it drafts the plan (purpose, perspectives, assumptions with a premortem, what is left out, the cards, each one question with why it matters, what would answer it, where to look, a disconfirming query and a stop rule); with a second engine, its additions to the plan are shown beside the draft and marked as the engine's; a walkthrough of the plan, perspectives first, then the cards, `(m)odify` the normal verdict on a card; nothing is searched and nothing written until you confirm, and on your word the bundle is born with its plan; Claude tells you the models and the number of runs before it dispatches; each card is searched apart from the conversation; every note is checked against its shape, scanned for instance facts and has every URL it cites opened by `python scripts/forge-cite.py <note>` before it is filed, a note with a dead or mismatched citation sent back once; with two engines, how independent the two notes of each card are is measured by `python scripts/forge-cite.py --independence <bundle>`; the synthesis follows, with Claude's own view last and apart; a second round only for gaps the notes name, on your word, no third; one index entry for the bundle, the ledger remade. A quick research shows its one card with the verdict line before anything is searched. An engine named but unusable (not on PATH, not signed in, quota spent) is said in one sentence with the script's reason and the research goes on without it. What you see at the end: a report leading with what the research says and where the engines differ; a change to an artefact proposed through `/forge <state>`, never made silently. The run folder `tmp/research/<run>/` stays for inspection and is no source of truth. One worked example, generic.
- inputs:
  .claude/skills/research/SKILL.md
  templates/research-plan.md
  templates/research.md
  templates/index.md
  scripts/forge-engine.py
  scripts/forge-cite.py
- links:
  `docs/about/the-research.md`: why a research is planned before it is searched and how what it found is kept honest.
  `docs/about/another-model-family.md`: what the second engine is, how it is reached and how its independence is measured.
  `docs/reference/research-bundle.md`: the shape of a note, a bundle and its plan.
  `docs/about/sources-and-research.md`: what research is for and why it is immutable.
  `docs/start/install.md`: what a second engine needs on the machine.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no agent's brief copied; no subagent, agent type or model named; no profile, envelope or hold folder internals beyond one clause; no topic, bundle or note of the forge project; no date, probe or trial from the headers; no script flags beyond the two forms of `forge-cite.py` named; no vendor or model family named beyond the engine `antigravity`.
- made: mirrored
- state: regenerate

### docs/use/compose-a-recipe.md
- title: Compose a recipe
- line: How do you compose or iterate a render recipe by genre with `/recipe`?
- kind: how-to
- reader: user
- says: `/recipe [genre | recipe] [slug]`: bare, the roster of genres with the project's existing recipes; with a genre, a guided composition through its checklist, closing with the language question (one language, or several where the genre allows a primary and its translations; the project's language is proposed from its project file and never assumed), the recipe composed from the genre's skeleton; with the name of an existing recipe, an iteration. A recipe outside any genre is composed from the base skeleton. Versioned 0.x with its history companion, an integer only where you name one; `/render <recipe>` offered next. The five genres of today in one line each: presentation, readme, release-notes, screenplay, user-stories-export. One worked example, generic.
- inputs:
  .claude/skills/recipe/SKILL.md
  .claude/skills/recipe/genres/presentation.md
  .claude/skills/recipe/genres/readme.md
  .claude/skills/recipe/genres/release-notes.md
  .claude/skills/recipe/genres/screenplay.md
  .claude/skills/recipe/genres/user-stories-export.md
  templates/recipe.md
  CLAUDE.md#Versioning & status
- links:
  `docs/about/renders-and-recipes.md`: why the recipe is iterated and the render never edited.
  `docs/reference/recipe-genres.md`: each genre's checklist in full.
  `docs/use/render-an-output.md`: generating the render.
  `docs/use/make-a-video-from-a-recipe.md`: the screenplay genre from recipe to played video.
  `docs/use/write-user-stories.md`: the stories the export genre renders.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no checklist reproduced; no Format section detail beyond its existence; not the parenthesis of the release-notes genre that the forge's own recipe reads the intent alone; nothing of Versioning & status beyond the sentence on a recipe's version; no product name of a wiki or a tracker; no source file of the forge project named.
- made: mirrored
- state: regenerate

### docs/use/render-an-output.md
- title: Render an output
- line: How do you regenerate a render, and its plain file, with `/render`?
- kind: how-to
- reader: user
- says: `/render <recipe> [slug]` regenerates a render from its recipe: the inputs read from disk (the ledger made first by its script where the recipe reads it), the Markdown generated in isolation from the recipe and its inputs alone, written to `renders/<recipe>.md` or the recipe's `output:` path, opening with provenance front-matter; where the recipe declares `languages:`, the primary render first and then one translation per language as a file of its own, `renders/<recipe>.<lang>.md`, scene for scene, nothing re-cut. Back in the session the file is scanned mechanically for instance facts (`python scripts/docs-check.py --file <render>`) and a hit is said aloud for you to judge; then the provenance is verified, and the ledger's Renders table reads it, nobody writing a row. Where the recipe has a `## Format` section the plain `.docx` or `.pptx` is made beside the render through pandoc, or for a screenplay the video or the player file through `scripts/md2video.py`, at the render or at the recipe's `output:`; a missing tool is said aloud and the render stands. Where the Format names `png`, the picture is drawn in the render's own run and written to `renders/<recipe>.png`, the Markdown render then carrying the provenance and a link to the picture and nothing else; nothing is converted afterwards. Where a published file of the recipe exists, you are told it is now older than its render. Regenerated only on this command or by `/release`. The render and its plain file are never edited by hand; a file you make yourself from them and keep in `renders/` under a name of its own (an edited copy, a PDF saved by hand) is yours, kept in git and left alone by the forge (one sentence, link). One worked example, generic.
- inputs:
  .claude/skills/render/SKILL.md
  scripts/docs-check.py
  projects/forge/10-intent.md#POS.1910
- links:
  `docs/reference/render-provenance.md`: the front-matter block and the one definition of stale.
  `docs/use/publish-a-designed-file.md`: the designed file, made through a model.
  `docs/use/make-a-video-from-a-recipe.md`: the screenplay's formats in full.
  `docs/about/renders-and-recipes.md`: why a render is generated and never a source of truth, and what becomes of the principal's own files beside it.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no subagent prompt text; no provenance block (reference); no script options beyond `--file`; no render of the forge project named; no version on a branch in a provenance, which is not built; no reasons for the principal's own files beyond the link; nothing on how the picture is drawn beyond that the render's own run draws it; no picture of the forge project named.
- made: mirrored
- state: regenerate

### docs/use/make-a-video-from-a-recipe.md
- title: Make a teaching video from a recipe
- line: How do you turn real sessions into a screenplay and into a video or a player file with `/recipe screenplay` and `/render`?
- kind: how-to
- reader: user
- says: The job from end to end: register the session records as sources (`/ingest`) and write the brief of the videos; `/recipe screenplay` composes the recipe through its checklist (audience, the one message, the beats pinned by time of day, the quotes, the length, the title card, what must not appear, the languages with the primary first, the pace and the look, the format `video` or `html-player`, and for the player format whether the file goes out to the engine's `docs/videos/` by `output:`, its section of the course and its name); `/render <recipe>` writes the screenplay, one render per language, and makes the format file through `python scripts/md2video.py` with the pace, the date and, for the player, the section and the name the Format section names: an MP4 beside the render, or a `<recipe>.<lang>.html-player.js` beside the render or in `docs/videos/`, where the script renews the player page's list of files. A file sent to `docs/videos/` is read by you before the engine is saved; a video kept for the company names no `output:`. `/publish` has no part. What you see at each step; the script's messages under "If something goes wrong". One worked example with `<recipe>` and placeholder languages.
- inputs:
  .claude/skills/recipe/genres/screenplay.md
  templates/recipe-screenplay.md
  .claude/skills/render/SKILL.md
  scripts/md2video.py
  projects/forge/10-intent.md#POS.1540
- links:
  `docs/about/the-screenplay-and-its-player.md`: what a screenplay is and why one script makes both formats.
  `docs/about/the-public-folders.md`: why the engine hosts what a project shows in public.
  `docs/use/compose-a-recipe.md`: the genre interview every recipe runs through.
  `docs/use/render-an-output.md`: the render and its plain file.
  `docs/use/register-a-source.md`: registering the session records.
  `docs/reference/scripts.md`: `md2video.py`, its options and what it needs.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no recipe, render or video of a real project; no course address (the start pages carry it); no name of a person; no reasons beyond one sentence each; no project slug from the script's examples (use `<slug>`); no section name of the forge's own course.
- made: derived
- evidence: the genre file gives the checklist and the product; the skeleton the recipe's shape, the Format section and where the player file lands; the render skill steps 3, 4 and 7 the languages, the `output:` into `docs/videos/`, the section and the name for the player and the run of the script; the script's header its synopsis, the two formats, where the output lands, the renewal of the player page and what it needs; POS.1540 that the file is read by the principal before the engine is saved and that a company video stays in `renders/`. The page joins them into one job in the order the person does it.
- state: regenerate

### docs/use/publish-a-designed-file.md
- title: Publish a designed file
- line: How do you make the designed Word or PowerPoint file with `/publish`?
- kind: how-to
- reader: user
- says: `/publish <recipe> [slug]` makes the designed `.pptx` or `.docx` from the render as it lies on disk, through a model and its document skills, into `published/`: started by you only, never by another command or on Claude's own judgement; on `main` only, and refused for a repository behind or diverged from its origin (the pull page says how to bring it current, link); where the origin could not be reached Claude says so with git's reason and goes on only on your word; minutes long, said in one line before it runs. It never renders: a stale render is named first and the word is yours. A recipe without a `## Format` section ends at the Markdown; a screenplay has no published file. After the run a companion `published/<recipe>.md` records what the file was made from; the ledger's Published table reads it and shows the file `current`, or `stale` once its render is newer. A failed run writes no companion. The designed file is never edited by hand: what you want to change you copy first under a name of your own, and that copy, or a PDF you save from Word or PowerPoint, is yours, kept in `published/` with no companion and no check (one sentence, link). One worked example, generic.
- inputs:
  .claude/skills/publish/SKILL.md
  templates/ledger.md#Published
  projects/forge/10-intent.md#POS.0590
  projects/forge/10-intent.md#POS.1910
- links:
  `docs/use/render-an-output.md`: the Markdown and the plain file that come first.
  `docs/use/pull-from-the-remote.md`: the pull that brings a repository behind its origin current.
  `docs/reference/render-provenance.md`: the published companion and the definition of a stale render.
  `docs/reference/scripts.md`: `md2pptx.py` and `md2docx.py`, the `claude` engine and what it needs.
  `docs/about/renders-and-recipes.md`: why the forge's files are never edited by hand and what the principal's own files beside them are.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no model name as a recommendation; no script options beyond `--engine claude`; no reasons for the principal's own files beyond the link; no claim on the cost of a run beyond that it takes minutes.
- made: mirrored
- state: keep

### docs/use/generate-the-documentation.md
- title: Generate the documentation
- line: How does `/document` make the pages and the index, and what do you get at the end?
- kind: how-to
- reader: user, extender
- says: `/document [slug]` generates the documentation in one run that asks nothing: bare, the engine's into `docs/` with the map beside the ledger of `projects/forge`, the forge's own project, which must therefore be cloned beside the engine, as it is on the machine of whoever develops the engine and on no user's; with a slug, that project's into `projects/<slug>/docs/`, the map beside the project's ledger, the planner reading the project's briefs, intent, threads, the layers below the intent, its ledger, the indexes of `sources/` and `research/`, its recipes and whatever its documents point to on disk, and nothing a project would set for itself; the pages are written in the project's language, as its artefacts are. It runs on `main` only and refuses a repository behind or diverged from its origin, or one whose origin could not be reached. The steps in the person's terms: the previous map is taken from git into the engine's working folder `tmp/`; a planner reads the target on disk and writes the map, its task naming the open findings of the last documentation report that concern the map; a script computes every page's state from the content of its inputs and of the rule the pages are made by (new, regenerate, keep, remove) and writes one task per page; pages that lost their entry are deleted; Claude says how many pages it is about to make and on which models before it launches the writers; one writer per page makes it from its entry and inputs alone; a script derives the index; a script checks every page, a failing page regenerated once and one that fails twice left out. `docs/videos/` and `docs/articles/` of the engine are not the documentation's and are left alone, the index listing the articles. What you get at the end: the counts, the check's result, the ledger remade so that its Renders table carries the index, and what the run could not place filed as a report of the run in `reviews/` under the name of a check, one finding per matter: a fact no file owns, a matter the map and an owner disagree on, a claim the map asked for and no input carried, every place where a writer wanted a reason and none is recorded; its findings are settled by walkthrough as a check's are, a mend landing in the file that owns the matter and never on a page, and a run that leaves nothing files nothing. A release never runs it on its own judgement: by hand it reports the index's age against the intent's version and offers the command; with `--auto` it asks once before anything runs, the default yes. One worked example of the closing report, generic.
- inputs:
  .claude/skills/document/SKILL.md
  .claude/agents/docs-planner.md#What you read
  .claude/skills/docs-contract/SKILL.md#What must never reach a page or the map
  .claude/skills/release/SKILL.md
  scripts/docs-state.py
  scripts/docs-index.py
  scripts/docs-check.py
  projects/forge/10-intent.md#REJ.0500
  projects/forge/10-intent.md#POS.1980
- links:
  `docs/about/the-documentation.md`: what the documentation is, for whom, and why it is generated.
  `docs/extend/change-a-documentation-page.md`: how a page is changed through its owners.
  `docs/use/check-conformance.md`: how a report's findings are settled by walkthrough.
  `docs/use/release-a-version.md`: the release that reports the documentation's age and offers the run.
  `docs/about/the-public-folders.md`: the two folders under `docs/` the run leaves alone.
  `docs/about/projects-and-the-engine.md`: why the forge's own project is a repository of its own that whoever develops the engine clones beside it.
  `docs/reference/scripts.md`: the three documentation scripts with their options.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no agent prompt or task text; no model name; no field of the map; no page count or date of a run; no finding of the forge project; nothing of the check script's `--file` mode; nothing of the release skill beyond what it does with the documentation; nothing of the contract beyond the language of the pages; nothing of REJ.0500 beyond what a project's planner reads, not the help command it rejects; nothing of POS.1980 beyond that the forge's own project is cloned beside the engine by whoever develops it; no address of its repository; no thread number.
- made: mirrored
- state: regenerate

### docs/use/critique-the-documents.md
- title: Critique the documents
- line: How do you run a critic lens on document quality with `/critique`?
- kind: how-to
- reader: user
- says: `/critique [lens] [artefact|path] [slug]`: bare, the roster of lenses with a recommended fit; with a lens, the ledger is made first, then one isolated agent reads the project's documents and judges document quality through that lens, never substance. The optional target narrows the run to one artefact, named as `/forge` names it, or to any file of the project by its path, read with the chain around it. The report comes back with its findings unnumbered; Claude gives each new finding its FND and files the report in `reviews/` under a dated name that a script completes. What you see: the delta summary and the offer of a walkthrough; `accept` means an iteration of the artefact through `/forge`. No lens runs at a save, and what a release offers is said on the release's page (one clause, link); every run is your word. One worked example, generic.
- inputs:
  .claude/skills/critique/SKILL.md
  .claude/skills/critic-contract/SKILL.md#Output
- links:
  `docs/reference/critic-lenses.md`: the lenses of today.
  `docs/use/walk-through-a-list.md`: settling the findings one by one.
  `docs/use/release-a-version.md`: the release, which offers the lens `essence` once.
  `docs/about/the-critic.md`: what the critic judges and why it is blind.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no report shape; no severity or category vocabulary beyond naming that they exist; no finding of the forge project; no naming script options; no part of the report's name beyond that it is dated and completed by a script.
- made: mirrored
- state: keep

### docs/use/challenge-the-thinking.md
- title: Challenge the thinking
- line: How do you have a persona attack the substance with `/challenge`?
- kind: how-to
- reader: user
- says: `/challenge [persona] [artefact|path] [slug]`: bare, the roster of personas with a recommended fit; with a persona, the ledger is made first, then one isolated agent attacks the substance of the target, an artefact or any file of the project by its path, or the whole chain, never document quality, and returns a report with three to seven challenges ordered by severity, what is strong and the questions it cannot answer. Claude gives each challenge its CHL and files the report in `challenges/` under a dated name that a script completes. Best run before the next layer is first derived. What you see: the overall read, each challenge compressed, Claude's own disagreement marked as its own, the offer of a walkthrough; `accept` means the challenge is mended through `/forge`. A rejected challenge is a healthy outcome. One worked example, generic.
- inputs:
  .claude/skills/challenge/SKILL.md
  .claude/skills/challenger-contract/SKILL.md#Output
- links:
  `docs/reference/challenger-personas.md`: the personas of today.
  `docs/use/walk-through-a-list.md`: settling the challenges one by one.
  `docs/about/the-challenger.md`: what the challenger judges and why it may be wrong.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no report shape; no persona text; no challenge of the forge project.
- made: mirrored
- state: keep

### docs/use/check-conformance.md
- title: Check conformance
- line: How do you run a check against the conventions with `/check`?
- kind: how-to
- reader: user
- says: `/check [check] [slug]`: bare, the roster of checks; with a check, the target's ledger is made first, then one read-only isolated agent verifies mechanical conformance of a project (`/check light forge` for the engine's own project) or of the engine (`/check engine`, which reads the forge intent and so needs the forge's own project cloned beside the engine, as it is for whoever develops the engine) and returns its report. Claude files it in `reviews/` under a unique dated name only when it has findings, gives each new finding its FND, presents the ranked findings, offers every "immediate fix" at once and a walkthrough of the rest. Several checks on one target may run at once. A check runs on the model its file names. Nothing blocks. Which checks a save and a release run is theirs. One worked example, generic.
- inputs:
  .claude/skills/check/SKILL.md
  .claude/skills/check-contract/SKILL.md#Output
  .claude/agents/check-engine.md
  projects/forge/10-intent.md#POS.1980
- links:
  `docs/reference/checks.md`: the checks of today.
  `docs/use/walk-through-a-list.md`: settling the findings.
  `docs/use/upgrade-the-engine.md`: the checks after an upgrade.
  `docs/about/projects-and-the-engine.md`: why the forge's own project is a repository of its own beside the engine.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no report shape; no Lens text beyond what the engine check reads; no finding of the forge project; nothing of POS.1980 beyond that the forge's own project is cloned beside the engine by whoever develops it; no address of its repository.
- made: mirrored
- state: regenerate

### docs/use/walk-through-a-list.md
- title: Walk through a list
- line: How is a list of findings, challenges or threads worked one item at a time?
- kind: how-to
- reader: user
- says: How any list that needs your decision is worked: one item per message, in order of weight; what an item carries; the proposition closing with `(a)ccept / (m)odify / (q)uestion / (r)eject / (p)ark`, answered with a single letter or the word; `question` asks about the open item and changes nothing, Claude answers and closes the item again; `obsolete` as a further verdict. The verdicts are carried and written once at the round's end on `write`, Claude reflecting the whole round back first; `accept` writes what the producing command says and a closing record; `reject`, `park` and `obsolete` each write a decision with your reason and its verdict line, and a rejected item is not raised again; the ledger is made afresh after the write. The elicitation interview runs the same way. The same line closes every question of Claude's that asks you to decide, in a walkthrough or outside it (a step that needs your consent, a choice between options, an either/or, whether to write): it is one proposition with Claude's recommendation as what `accept` means, and a yes that carries a question is `question`; only a question for information Claude lacks ends with the question alone. One worked example of one item, generic.
- inputs:
  .claude/skills/walkthrough/SKILL.md
  CLAUDE.md#Working methods
- links:
  `docs/reference/verdict-words.md`: the words and letters, exactly.
  `docs/about/working-methods.md`: why the one-item rule exists and how a hook holds it.
  `docs/use/settle-a-conflict.md`: the conflict of a save, laid out one conflict per message in the same way.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no hook text; nothing addressed to Claude; no record or decision line copied from a template; nothing of the Working methods beyond the Walkthrough, the Elicitation interview and the verdict line of Step by step.
- made: mirrored
- state: keep

### docs/use/save-your-work.md
- title: Save your work
- line: What does `/save` check, ask and commit, and what does it say after the push?
- kind: how-to
- reader: user
- says: `/save [slug] [-m "message"] [-F file] [--tag name] [--quick]`: the scope from the status script, each repository with the branch it is on; the `light` check on every repository in scope, settled through `/check`, a save never waiting on a finding you have not asked to fix, and going on, said aloud, where the ledger script cannot read a file; `--quick` leaves the check out and nothing else; a commit message, a subject and a body, drafted in English from the round's history records and confirmed by you word for word (what each part holds: link), one per repository where more than one has changes, or your own through `-m`, or `-F <file>` for one with a body; a tag only on your word, any name git accepts; then the save script, which commits and pushes on whatever branch is checked out, no render. Where the remote's branch has moved on as well, the histories diverged, the script integrates the remote changes first by rebasing your commits onto them; a branch that is merely ahead, a merge you made by hand among its commits, is pushed as it stands, so that the merge keeps its merge commit. It pushes a clean repository that is ahead of its origin, a branch with no upstream yet included; a rebase that conflicts is left standing, the commit made and nothing lost, the files in conflict and the step that follows printed, and the session goes on with the step of a conflict and saves again (one sentence, link); a repository with a rebase or a merge already in progress is refused before anything is staged, and the refusal names the step; without an origin the commit stays local; where git resolves no identity it commits nothing. A bare save commits every repository with changes, so with two windows open the slug narrows it to the one you work in. `/save forge` saves the whole: the engine and, where it is cloned beside it, the forge's own project, each its own commit with one message for both, a tag going on both under one name. After a push Claude says how what GitHub ran on the pushed commit ended, waiting for it in the background through `python scripts/forge-ci.py <slug> --wait`: passing in one line, a failed job with its workflow, its step and what says why, nothing fixed unasked, the fix offered as a round of its own; a repository nothing ran on, or one that could not be read, is said so. A save never runs the engine's tests. One worked example, generic, the message with its subject and body among it.
- inputs:
  .claude/skills/save/SKILL.md
  scripts/forge-save.py
  scripts/forge-status.py
  scripts/forge-ci.py
  projects/forge/40-solution-design.md#SOL.0530
  .claude/skills/test/SKILL.md
- links:
  `docs/about/the-commit-message.md`: what the subject and the body of a commit hold, and why.
  `docs/about/what-the-forge-reads-on-github.md`: why the result of what GitHub ran is read after every push.
  `docs/use/release-a-version.md`: the other door, from `main`, with the renders.
  `docs/use/settle-a-conflict.md`: what to do when the save stops on a conflict.
  `docs/use/end-a-session.md`: the end of a session, which names what is unsaved.
  `docs/about/persistence-in-git.md`: why there are two doors and two speeds.
  `docs/about/working-together.md`: why a merge made by hand is pushed as it stands.
  `docs/about/projects-and-the-engine.md`: why `forge` names the engine and the forge's own project beside it.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no git command typed by you (the finishing commands of a conflict are the conflict page's); no example message from the forge project; no slug from the script's examples (use `<slug>`; `forge` may stand); no tag name from the script's examples; no pull request or contributor the script's comments cite; nothing of the tests beyond that a save never runs them.
- made: mirrored
- state: regenerate

### docs/use/settle-a-conflict.md
- title: Settle a conflict
- line: What do you do when `/save` stops on a conflict with the remote, or a merge leaves one?
- kind: how-to
- reader: user
- says: When to use it: a save whose rebase of your commits onto the remote conflicts, or a merge of a branch that git leaves in conflict; the merge itself is git's, made by hand on your own clone outside the forge's scripts, or by a merge request where it needs no hand. What you see first: the save script has made the commit, left the rebase standing, and printed the files in conflict and the step that follows; `python scripts/forge-status.py` says a rebase or a merge is in progress and how many files are in conflict; a further save is refused before anything is staged until the step is finished, so that conflict markers are never committed. The step, as a walkthrough: Claude reads both sides and puts one conflict per message in front of you with its proposition, and you give the verdict; at the round's end Claude writes the chosen wording into the file, and for an artefact a `changed` record into its history as for any change; a conflict in a history, in `decisions.md` or in an index is two tails appended after one last line and is settled by keeping both. The commands that finish the step, `git add <file>` and `git rebase --continue` (`git rebase --abort` to give it up; `git merge --continue` or `--abort` after a merge; `git merge <branch>` with one name for a merge Claude is asked to start), are put to you by the hook and run on your yes. Then `/save` again, which pushes the clean repository that is ahead. Where both sides raised one document to the same version, git merges the header's `version:` line silently when both wrote the same number and shows the clash at the end of the history, where both sides appended records, and the merged document takes the next number with one `changed` record naming the merge, the records of both sides keeping their numbers; an item number taken twice is renumbered as the stable IDs page says (one sentence, link). One worked example: a generic conflict in one artefact and in one history.
- inputs:
  CLAUDE.md#Persistence (git)
  scripts/forge-save.py
  scripts/forge-status.py
  scripts/hook-git.py
  .claude/skills/walkthrough/SKILL.md
  projects/forge/40-solution-design.md#SOL.0840
  projects/forge/10-intent.md#POS.1710
  projects/forge/10-intent.md#POS.1750
  projects/forge/10-intent.md#POS.1790
- links:
  `docs/use/save-your-work.md`: the save that stops on the conflict and the save that follows it.
  `docs/use/walk-through-a-list.md`: the one-item-per-message shape the step runs in.
  `docs/about/working-together.md`: what the forge promises two people on one project and how each kind of file merges.
  `docs/about/stable-ids.md`: how an item number taken twice is settled.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no git command beyond the finishing commands the hook asks for and the step the save script prints; no `/merge` command and no merge driver of the forge's own, which the forge does not have; no test, plan, fixture or brief of the forge project; no slug from the scripts' examples (use `<slug>`); no date; no claim that the ledger reports a version given twice; no pull request or contributor the script's comments cite; nothing of POS.1750 beyond which files merge as two tails kept both, that a conflict in an artefact is settled by a person with Claude's help and that a merge request without conflict is merged on the server; nothing of POS.1710 beyond the step of a conflict.
- made: derived
- evidence: CLAUDE.md, Persistence gives the conflict left standing, the merge as git's made by the integrator on his own clone outside the forge's scripts, the step with Claude laying both sides out and the principal deciding, the finishing commands on the hook's ask and the record files merged as text with two tails kept; POS.1750 names the files that merge so, a history, `decisions.md` and an index, and that a merge request without conflict is merged on the server; POS.1710 the `changed` record as for any change; the save script's header what is printed, the refusal of a standing rebase or merge and the push of a clean repository that is ahead; the status script what it says of a rebase in progress; the hook's header which commands are asked, `merge <branch>` with one name among them; the walkthrough skill the shape of the step; SOL.0840 the `changed` record into the artefact's history, the step as a walkthrough and how git itself shows a version given twice, the two history tails in conflict and the version line merging silently where the numbers are the same; POS.1790 how a version given twice is settled, the merged document taking the next number with one record naming the merge. The page joins them into one job in the order the person meets it.
- state: regenerate

### docs/use/release-a-version.md
- title: Release a version
- line: What does `/release` run, render and tag, in what order, and what does `--auto` decide on its own?
- kind: how-to
- reader: user
- says: `/release [slug] [-m "message"] [--tag name] [--auto]` releases one repository from `main` only, refusing another branch with the way back, a repository behind or diverged from its origin with the offer of `/pull`, and one whose origin could not be reached; a failing run of GitHub's on the origin's head stops the release, which goes on only on your word, and a running one is waited for; without a slug it asks which repository, a release being one repository and never a sweep; `forge` means the whole, the engine and the forge's own project cloned beside it, saved as two commits. The order of every release: for the engine the tests first, through `/test`, before any check or agent runs, a red test stopping the release with the failures as `/test` reports them, and pytest missing said so and passed only on your word, a project's release running no tests; then the checks (`light` and `project` for a project; `engine` on the engine root and `light` and `project` on the forge's own project for the engine) settled by walkthrough, a finding you have not settled when you order the release to go on parked by that word; `critique essence` offered once; the age of the documentation reported against the intent's version and `/document` offered, run on your word before the renders so that the README reads the current index; the README and the release notes regenerated through `/render` with a summary of what materially changed, other renders never regenerated here; then the state render, the ledger written as the tracked file `renders/state.md`; then `/save --quick`, without a second light check, with a message whose subject is `release <intent version>: <what the release brings>` and whose body the rounds since the last release (a library's carries no version) and, at an integer version, the tag `v<major>` on your word, Claude first naming what the forge's own intent asks a major to pass. With `--auto` the release runs through and stops only at a serious thing: it asks once, before anything runs, whether the documentation runs, the default yes; it stops at a failing head, at a red test and at a missing pytest alike; the checks and every run of agents run without asking, the model and the size said as information; a finding whose fix lies in the operating layer or in bookkeeping and changes no position and no rule's meaning is fixed and recorded by Claude, while a finding of severity high, one that would change a position or a rule's meaning, or one the report calls a decision stops the release; `critique essence` is neither offered nor run; the one stop at the renders is a hit of the instance-fact scan the released version did not already carry; before the save it stops once with one proposition carrying what it fixed on its own, what materially changed in the regenerated files and the drafted message, and the push waits for your word; the tag of a major is never taken by `--auto`, the release stopping before it and asking. The check is advisory. One worked example, generic.
- inputs:
  .claude/skills/release/SKILL.md
- links:
  `docs/use/save-your-work.md`: the save the release ends with.
  `docs/use/run-the-tests.md`: the tests a release of the engine runs first.
  `docs/about/the-commit-message.md`: what the subject and the body of a commit hold, and why a release's subject has its fixed opening.
  `docs/about/what-the-forge-reads-on-github.md`: why a release does not start from a failing head.
  `docs/use/check-conformance.md`: the checks and how their findings are settled.
  `docs/about/renders-and-recipes.md`: why the README and the release notes are renders.
  `docs/use/generate-the-documentation.md`: the command the release offers and, with `--auto`, asks about once.
  `docs/about/versioning-and-history.md`: what a major approves.
  `docs/about/persistence-in-git.md`: why there are two doors and two speeds, and why a release is made on `main` only.
  `docs/about/projects-and-the-engine.md`: why a release of the engine lands in two commits.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no version number of the forge; no description of what a major must pass beyond the pointer; no claim that the release regenerates the documentation on its own judgement; no sample release or date; no brief or challenge of the forge project named.
- made: mirrored
- state: regenerate

### docs/use/pull-from-the-remote.md
- title: Pull from the remote
- line: How does `/pull` look at the remote, and what does it pull and refuse?
- kind: how-to
- reader: user
- says: `/pull [slug]` (bare: the engine and every project with an origin; `forge`: the engine and the forge's own project cloned beside it; a slug: that project). First the state of each repository against its origin as a fact (up to date, behind, ahead, diverged, no upstream, unreachable, no origin, not under git), and beside it what waits on GitHub outside git, the open pull requests, the open issues and the unanswered discussions, and how what GitHub ran on the origin's head ended, or the one line saying it could not read them and why, nothing of it pulled, merged, answered or fixed, an issue or a discussion being taken up by `/github <number>`; a repository whose origin could not be reached is said with git's reason and left, the others going on, and its offer is to mend git's way to the origin and look again; a repository with unsaved changes or a diverged history stops with its one offer, nothing pulled: `/save` first, or a merge by hand, or `/save`, which rebases your commits onto the remote. For what is clean and behind the pull script fast-forwards and reports where each repository moved from and to and the commits between. After a pull of the engine the Action required lines of the releases crossed are shown and the two checks offered per project; where an Action required line names a migration, `/migrate <slug>` is offered for each project of the old shape. The forge never pulls or merges on its own. The scripts' refusals under "If something goes wrong". One worked example, generic.
- inputs:
  .claude/skills/pull/SKILL.md
  scripts/forge-pull.py
  scripts/forge-status.py
- links:
  `docs/use/upgrade-the-engine.md`: what to do after a pull of the engine.
  `docs/use/migrate-a-project.md`: the migration a release may ask for.
  `docs/use/take-up-what-a-visitor-wrote.md`: `/github`, which takes up an issue or a discussion the look lists.
  `docs/use/save-your-work.md`: the save that must come first on unsaved work.
  `docs/use/settle-a-conflict.md`: what to do when the save of a diverged repository meets a conflict.
  `docs/about/persistence-in-git.md`: why the forge looks at the remote and offers.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no git command; no slug from the script's examples; no version numbers; no `/merge` command, which does not exist; no pull request, discussion or number of the forge project.
- made: mirrored
- state: regenerate

### docs/use/upgrade-the-engine.md
- title: Upgrade the engine
- line: How do you take a new version of the engine and bring your projects to its conventions?
- kind: how-to
- reader: user
- says: The job after a pull of the engine: read the Action required lines `/pull` showed, which stand first in every section of the release notes; then, project by project, `/check light <slug>` and `/check project <slug>` measure the project against the current conventions, and Claude brings the project current on your word. Where a release changed the shape of files, its Action required line says so: each project of the old shape is migrated once with `/migrate <slug>` on one clone, on `main`, and saved, the migrated shape reaching the remote by that save, and everyone else pulls the migrated project. Projects record no engine version and the pull does not touch them; a project left as it is stays valid under the conventions it was written to, though one of the old shape is read and not written until it is migrated. One worked example, generic.
- inputs:
  .claude/skills/pull/SKILL.md
  .claude/skills/migrate/SKILL.md
  projects/forge/10-intent.md#POS.0940
  projects/forge/10-intent.md#POS.0820
  projects/forge/recipes/release-notes.md#Instructions
- links:
  `docs/use/pull-from-the-remote.md`: the pull itself.
  `docs/use/check-conformance.md`: running a check and settling its findings.
  `docs/use/migrate-a-project.md`: the migration of a project to a new shape of files.
  `docs/about/upgrades-and-migration.md`: why a project records no engine version and when a migration comes with a release.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no version numbers; no history of past migrations; no repository address; nothing of the release-notes recipe beyond that Action required stands first in every section and carries a record's Action word for word; no reasons beyond the link; nothing of the migration of the templates' comments, which is the migrate page's.
- made: derived
- evidence: the pull skill's step 3 gives what follows a pull of the engine and the offer of `/migrate`; the migrate skill that a migration runs once per project, on one clone, on `main`, everyone else pulling, and that the migrated shape reaches the remote by the save it proposes; POS.0940 that a project records no engine version, the migration path through the two checks with Claude migrating on the user's word and a migration for a release that changes the shape of files; POS.0820 that an artefact stays valid under the conventions it was written to and that a project of the old shape is read, not written; the recipe's Instructions that Action required stands first among the groups and carries the Action of a record. The page joins them into one job.
- state: keep

### docs/use/migrate-a-project.md
- title: Migrate a project
- line: How do you bring a project to the shape of files a new release expects, with `/migrate`?
- kind: how-to
- reader: user
- says: `/migrate [slug]` (`forge` is the forge's own project, a repository of its own beside the engine) runs once per project, on one clone, on `main`, when a release changed the shape of files; everyone else pulls the migrated project. What happens, step by step: Claude runs the dry run, `python scripts/forge-migrate.py <slug>`, and shows its print as it came: the marks of the shape, the steps that would run and what each would change; a project already in shape ends there. Before the migration a tag is taken, `/save <slug> --tag <name>`, the way back once the migrated project is saved. On your word, and only then, the script runs with `--apply`: the fields that change with a round leave the headers, the project file is written, what only the ledger knew becomes records and index fields, the hand-kept ledger is kept as an immutable archive and the ledger leaves git, the threads file is cut into one file per thread, the `.gitattributes` is written; a library takes fewer steps. The script commits nothing. Then Claude walks through what the script printed for your judgement, above all the origin it guessed for each thread, as a walkthrough written into the thread files at the round's end; text that was not a thread goes where it belongs. Then the ledger is made and `/save <slug>` proposed; the migrated shape reaches the remote by that save. The way back before the save is `python scripts/forge-migrate.py <slug> --undo`; after it, the tag taken before. A project outside git is migrated the same, with none of git's refusals: you take a backup before `--apply`, as the dry run tells you, that backup is its way back, `--undo` refuses there, and a run that stops midway is finished by running it again. The refusals under "If something goes wrong": for a project that is a repository of its own, unsaved changes to tracked files, a branch behind or diverged from its origin, an origin that could not be reached, any branch but `main`; for every project, an instance file without the `Author` line. A second form, `/migrate <slug> --comments`, is a step of its own, run on your word and never a condition of a write: in every file made from a template that is not immutable, the template's comment is replaced by the one line that names the template; closed threads, archives, research and sources are left as they are. Its course is the same: the dry run shown as it came, `--comments --apply` on your word, what the script printed for you judged (a recipe whose genre the file does not tell, a comment of a file's own that was left and counted), then the ledger and `/save <slug>`. A third form, `/migrate <slug> --blocker`, is a step of the same kind: an open question that says whether it blocks in the wording before is brought to the one mark in its brackets, `blocker: yes` or `blocker: no`; the dry run shown as it came, `--blocker --apply` on your word, then the items the script printed and left, each put to you with the wording Claude would give it and written on your word, then the ledger and `/save <slug>`. One worked example with `my-idea`.
- inputs:
  .claude/skills/migrate/SKILL.md
  scripts/forge-migrate.py
  templates/project.md
- links:
  `docs/use/upgrade-the-engine.md`: the upgrade a migration belongs to.
  `docs/about/upgrades-and-migration.md`: why a shape change comes with a migration and why it runs once.
  `docs/use/save-your-work.md`: the save that takes the tag before and carries the migrated shape to the remote after.
  `docs/use/walk-through-a-list.md`: how the guessed thread origins are judged.
  `docs/reference/templates.md`: the templates, and the one line a file made from a template keeps of its comments.
  `docs/about/open-questions.md`: the one mark of blocking an open question carries.
  `docs/reference/scripts.md`: `forge-migrate.py`, its forms and what it needs.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no slug from the script's examples (`fixture` and the like; use `<slug>` or `my-idea`); no name of a release or of a brief of the forge project; no conversion to one sentence per line, which is not built; no manifest path or file name of the script's internals; no git command for the way back from the tag after the save; no reasons beyond the link; no letter of the script's steps and marks.
- made: mirrored
- state: regenerate

### docs/use/end-a-session.md
- title: End a session
- line: How does `/end` tell you what a shutdown would lose?
- kind: how-to
- reader: user
- says: `/end` says what lives only in this conversation (a round not written, verdicts carried, anything promised and not done) and offers the write; runs the status script without the remote and names every repository with unsaved changes, offering `/save`; makes the ledger and names stale renders as a fact; closes with one sentence: nothing lives only in this conversation and shutting the command line loses nothing, or the list of what it would lose. It writes nothing and runs nothing but its scripts. One worked example of the closing, generic.
- inputs:
  .claude/skills/end/SKILL.md
  scripts/forge-status.py
- links:
  `docs/use/save-your-work.md`: the save it offers.
  `docs/about/documents-and-records.md`: why state lives in files and never in the conversation.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no git command; no content of a real session; nothing of the status script's line on GitHub, which `/end` does not ask for.
- made: mirrored
- state: regenerate

### docs/use/read-the-history-of-an-item.md
- title: Read the history of an item
- line: How do you see the whole history of one position, requirement or part with `/history`?
- kind: how-to
- reader: user
- says: `/history <ID> [slug]` (a short form such as `pos580` is accepted; `forge` is the engine's own project) runs the history script and prints what it printed: the item as it stands today, its timeline oldest first and every other citation in the project; `--full` prints every Was whole. Claude adds at most three sentences of its own, marked as such; nothing is written. An ID nothing in the project knows is said so, never guessed. Read-only. One worked example with a placeholder ID.
- inputs:
  .claude/skills/history/SKILL.md
  scripts/forge-history.py
- links:
  `docs/about/versioning-and-history.md`: why the history is a log beside the document and is searched, never loaded whole.
  `docs/reference/history-companion.md`: the shape of a record the script reads.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no item of the forge project quoted; no script internals below the docstring.
- made: mirrored
- state: regenerate

### docs/use/work-on-a-branch.md
- title: Work on a branch
- line: How do you switch a repository to a branch without typing git?
- kind: how-to
- reader: user
- says: Branches are voluntary: `python scripts/forge-branch.py <slug> <branch>` switches the repository to the branch, creating it when it does not exist, `main` switching back; with the slug alone it reports the branch and lists the branches; `forge` means the engine and the forge's own project cloned beside it, switched together, every repository checked for unsaved changes before any is switched. Unsaved changes stop a switch. Merging, deleting and pushing branches stay with git: a new branch reaches the remote by the first save made on it; a release, a documentation run and a publish are made from `main` only. One worked example with `<slug>` and `<branch>`.
- inputs:
  scripts/forge-branch.py
  .claude/skills/release/SKILL.md
  .claude/skills/document/SKILL.md
  .claude/skills/publish/SKILL.md
  projects/forge/40-solution-design.md#SOL.0510
- links:
  `docs/use/save-your-work.md`: the save that carries a branch to the remote.
  `docs/about/persistence-in-git.md`: why merging is left to git.
  `docs/about/working-together.md`: how a contributor's branch reaches the integrator.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no git command other than through the script; no branch name or slug from the script's examples other than `forge` and `main`; no worktree, `--done` or `/merge`, which are not built; nothing of SOL.0510 beyond what `forge` names and that both are switched together or not at all.
- made: mirrored
- state: regenerate

### docs/use/spin-off-a-group.md
- title: Spin off a group
- line: How does `/spinoff` make a requirement group a project of its own?
- kind: how-to
- reader: user
- says: `/spinoff <project> <group> <slug>` splits a requirement group of an assignment into a project of its own, only on your explicit instruction: the items to move confirmed; the new project created by the `/new-project` procedure; a short brief derived from the source intent, approved on your word; mined into the new intent, the mining recorded in that intent's history; in the source project the intent records the spin-off first and the assignment marks the moved items superseded and replaces the group with one link item; the command itself writes the decision; both ledgers are made afresh. Claude may propose readiness, never run it. One worked example, generic.
- inputs:
  .claude/skills/spinoff/SKILL.md
- links:
  `docs/use/start-a-project.md`: what the new project is made of.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no group or slug of an instance project.
- made: mirrored
- state: keep

### docs/use/look-up-a-command.md
- title: Look up a command, or ask how to do something
- line: How does `/man` print the manual of a command or a working method, and answer a need you say in your own words?
- kind: how-to
- reader: user
- says: `/man [command | method | question]`, alias `/manual`, is the forge's manual, read at the moment of the call from the files that own it; it runs nothing, writes nothing and decides nothing. Bare, it lists the commands and the working methods. With a command, its purpose, arguments, the roster it dispatches over with what each entry looks for, and the skill file. With a method, its paragraph and the skill that holds its shape. With anything that is neither, it takes your words as a need: Claude reads the documentation's index, where every page carries the one question it answers, chooses the pages that meet the need, asks once in one sentence where the need can be read two ways that lead to different pages, reads those pages (and the skill they name where the detail matters; of an article the index lists, its headings first and then the part that answers) and answers in plain sentences: the way the forge has first, with what you type; then what matters on that way; where several ways fit, one recommended with its reason; and plainly where the way leaves the forge (a repository to initialise, a program to install). The pages read are named by path at the end. Where the forge has nothing for the need, it says so, names an open thread of the forge's own project if one carries the need, and marks what Claude would do without a mechanism as his own. It prints in the conversation language, the notation staying English. The word `help` is Claude Code's own. One worked example of a command page and one of a question, generic.
- inputs:
  .claude/skills/man/SKILL.md
  .claude/skills/manual/SKILL.md
- links:
  `docs/reference/commands.md`: the same table of commands, as a page.
  `docs/use/generate-the-documentation.md`: the run that makes the index the manual reads to answer a question.
  `docs/about/the-public-folders.md`: the articles the index lists and the manual may answer from.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no copy of the Commands table; no thread of the forge project named; no second help command, which the forge does not have; nothing of the skill as an instruction to Claude.
- made: mirrored
- state: keep

### docs/use/share-material-through-a-library.md
- title: Share material through a library
- line: How do you keep material shared across projects in a library and cite it?
- kind: how-to
- reader: user
- says: A library is a project of kind `library`, prefix `lib-`, with no chain: the project file, its `.gitattributes` and `.gitignore`, `sources/` and `research/` with their indexes, and a readme recipe whose render is a catalogue; its ledger is made by the script like every project's. Born by `/new-project lib-<name>`; documents enter by `/ingest`; a changed document is the owner's maintenance; `/forge <state>` on a library says that it has no chain and stops. A project uses a library document by citing its path: `/ingest` adds an index entry that names the path, and the ledger finds the citation and lists it under Dependencies; a deck template or a Word reference document, typically a document of a library project, is named by path in a recipe's Format section and reaches the conversion scripts as the path they are given; the roster of areas a BRD walks is such a library document too (one sentence, link). The `/forge` map says which libraries a project needs and whether each is cloned alongside; a missing one is brought in with `/import-project`. One worked example with `lib-<name>`.
- inputs:
  .claude/skills/new-project/SKILL.md
  .claude/skills/ingest/SKILL.md
  .claude/skills/forge/SKILL.md
  .claude/agents/check-light.md
  .claude/reference/project-layout.md
  templates/recipe.md
  scripts/md2pptx.py
  scripts/md2docx.py
  .claude/skills/forge/states/brd.md#Inputs
- links:
  `docs/about/projects-and-the-engine.md`: why a library is a kind of project.
  `docs/use/register-a-source.md`: the ingest the library shares with every project.
  `docs/use/bring-in-an-existing-project.md`: cloning a library that is missing alongside.
  `docs/use/write-a-brd.md`: the BRD that walks the instance's roster of areas, a library document.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no library name of an instance; no template file name of a company; nothing of the conversion scripts beyond that a template or a reference document is named by path.
- made: derived
- evidence: the library's file set is the layout of a project and of a library, `.claude/reference/project-layout.md`; what `/new-project` creates is its Every project and Library paragraphs; a changed document as maintenance is `/ingest`'s sweep paragraph; that `/forge <state>` on a library says so and stops is the forge skill's; citation by path, found by the ledger as a dependency, is `/ingest` step 6; the Format section's `template <path | none>` and `reference <path | none>` are `templates/recipe.md`'s, and that such a file is typically a document of a library project the headers of `md2pptx.py` and `md2docx.py`; the map's Dependencies line is `/forge` step 3; the missing-library finding is the light check's Dependencies clause; that the roster of areas a BRD walks is a library document of the instance, cited by path, is the BRD definition's Inputs block. The roster is the BRD page's; this page says one sentence.
- state: regenerate

### docs/use/run-the-tests.md
- title: Run the tests
- line: How do you run the engine's tests with `/test`, and what do you see when one is red?
- kind: how-to
- reader: extender, user
- says: `/test [pytest arguments]` runs the engine's tests from the engine root, `python -m pytest -q` over `tests/`, with whatever you give passed to pytest as it stands: `/test` the whole suite, `/test -k conflict` the tests whose name carries the word, `/test tests/test_git_scripts.py` one file, `/test -x` stopping at the first red test. The tests are the engine's, beside the scripts they test; a project has none, so the command takes no slug. What you see: the sum as pytest prints it, a line of the shape "N passed in M s"; a red test word for word as pytest printed it, the failing assertion included, and nothing fixed on this command's word: the fix is a round of its own, the script changed with its test. The tests run on copies of the fixture `tests/fixture` in a temporary directory and on no repository of the forge, so nothing of the engine or of a project changes. If something goes wrong: pytest not installed (`No module named pytest`) is said so, with the one thing a contributor installs beyond `python`, `python -m pip install pytest`. The same suite runs in CI at every push and pull request, on Linux and Windows, Python 3.8 and the newest; a release of the engine runs the tests before anything else and a red test stops it; a save never runs them. One worked example: one run with a placeholder sum, one red test as the shape pytest prints.
- inputs:
  .claude/skills/test/SKILL.md
  .claude/skills/release/SKILL.md
  .claude/skills/save/SKILL.md
  pytest.ini
  .github/workflows/tests.yml
- links:
  `docs/about/the-tests.md`: what is tested, what the fixture is and why the tests are in proportion.
  `docs/use/release-a-version.md`: the release that runs the tests first.
  `docs/use/save-your-work.md`: the save, which never runs them.
  `docs/extend/add-a-script.md`: changing a script with its test.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no count of tests as a fact (the sum is a shape with placeholder numbers); no content of a test file; no brief, decision or thread of the forge project named; no account or address of the CI; nothing of the release and save skills beyond what each does with the tests.
- made: mirrored
- state: regenerate

### docs/use/take-up-what-a-visitor-wrote.md
- title: Take up what a visitor wrote on GitHub
- line: How do you read an issue or a discussion with `/github`, register it, open a thread from it and answer it?
- kind: how-to
- reader: user, extender
- says: `/github [number] [slug]` takes up one issue or discussion of a repository on GitHub: the engine's, or with a slug that project's. Bare, what waits, as the status script prints it; nothing is written. With a number, step by step, each step after the reading on your word alone: Claude reads the item with its comments through `python scripts/forge-github.py read <number> [--project <slug>]` and says in a few sentences what it asks and who wrote it, raising what does not fit; when you say so, the script makes the source file, named by the kind, the number and a short slug, in the growing bundle `sources/github-issues/` of the project the repository belongs to (the engine's in the forge's own project, which must therefore be cloned beside the engine), registered there as `/ingest` registers a file of a growing bundle, the item as it stood that day; when you say so, a thread opened through `/thread`, its origin the path of that file; when you say so, a reply, drafted in the language of the item and shown whole, posted on your word through `python scripts/forge-github.py reply <number> -F <file> [--project <slug>]`, its address said: one reply, one word, and a reply that says what the forge did is posted after that is done and saved. It posts one comment under the login GitHub's tool is signed in with; it edits, closes, deletes and merges nothing: closing an issue is yours on GitHub, a pull request is merged with git. What the script refuses, under "If something goes wrong": an origin that is not on GitHub, a number that is neither an issue nor a discussion (a pull request among them), `gh` missing or not signed in, a file that exists already, an empty text, a comment with more replies than one request returns. One worked example with `<number>` and `<slug>`.
- inputs:
  .claude/skills/github/SKILL.md
  scripts/forge-github.py
  projects/forge/10-intent.md#POS.2060
- links:
  `docs/about/what-the-forge-reads-on-github.md`: what the forge reads on GitHub, what it posts and why nothing else.
  `docs/use/see-where-a-project-stands.md`: the map, which lists what waits.
  `docs/use/register-a-source.md`: the ingest, whose growing bundle the file enters.
  `docs/use/set-a-matter-aside.md`: the thread opened from the file.
  `docs/reference/scripts.md`: `forge-github.py`, its two operations and what it refuses.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no issue, discussion, number, login or address of the forge project; no slug or file name from the script's examples; nothing of the skill as an instruction to Claude; no reasons beyond the link.
- made: mirrored
- state: regenerate

### docs/use/switch-on-the-status-line.md
- title: Switch on the status line
- line: What does the forge's optional status line show, and how is it switched on and off?
- kind: how-to
- reader: user
- says: The forge offers a status line for Claude Code, the lines at the foot of the terminal, and nobody is given one: `/setup` offers it once, and asking for it in a word later switches it on. What you do: `python scripts/forge-statusline.py --on`, written into your own `.claude/settings.local.json` (or the file `--settings` names), never into the shared settings; a status line you already have is left and said, and replaced only with `--on --replace`, said back; `python scripts/forge-statusline.py --off` removes the forge's only. What you see: in the first line the project last named in `/forge` or `/thread` and the session's name, the thread taken up while it is open or else the count of the project's open threads with the high and the blocking among them, the model and its effort, the context, the prompt cache and the limits; in the second the engine with its last tag and the commits since, the forge's own project where it is cloned, and the other projects that have something unsaved or not yet pushed or pulled. It reads what the documents, git and the commands you typed say, no network, and writes nothing but its caches in the system's temporary directory; whatever it cannot read it leaves out, and the line stands. When to use it: with several terminals open on one engine, to tell one session from another and see what is unsaved. One worked example: the two lines drawn with placeholders.
- inputs:
  scripts/forge-statusline.py
  .claude/skills/setup/SKILL.md
  projects/forge/10-intent.md#POS.2090
- links:
  `docs/start/setup.md`: the first run, which offers it once.
  `docs/reference/configuration.md`: the settings file it is switched on in.
  `docs/use/set-a-matter-aside.md`: the threads whose count it shows.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no colours, seconds of the cache or other internals of the script beyond its header; no thread number; no project named but `<slug>`; no value of a limit or a model; nothing of the setup skill beyond the offer.
- made: mirrored
- state: regenerate

## about

### docs/about/what-it-is-and-is-not.md
- title: What the forge is and is not
- line: What is Forge of Thought, what is it not, and why?
- kind: explanation
- reader: user, extender, evaluator
- says: What the forge is: a general engine for forging any thought, bound to no person or management relationship; the principal is whoever's thinking is forged; Claude is a cognitive extension, an amplifier never a substitute, who proposes and never decides. What it is not: not a program; not a delivery tool, a run ends where its owner is satisfied; not a chat, state lives in files; not tied to one domain. Why the name, why "thought" and not "assignment", why the chain ends where the project needs it to. One worked example: one invented thought and where its run ends.
- inputs:
  CLAUDE.md#What this workspace is
  projects/forge/10-intent.md#Essence
  projects/forge/10-intent.md#POS.0005
  projects/forge/10-intent.md#POS.0010
  projects/forge/10-intent.md#POS.0070
  projects/forge/10-intent.md#POS.0780
  projects/forge/10-intent.md#POS.0330
  projects/forge/10-intent.md#POS.0600
  projects/forge/10-intent.md#POS.0620
  projects/forge/10-intent.md#REJ.0125
  projects/forge/10-intent.md#REJ.0130
- links:
  `docs/about/how-a-thought-travels.md`: the course of one thought through the forge.
  `docs/about/the-principal-and-claude.md`: the two roles and the rule between them.
  `docs/about/where-it-is-going.md`: the direction the forge is developed in.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no name or handle of the first principal or author; no company; no origin story beyond "it began as one person's tool, an instance fact"; no commands; no company rollout.
- made: derived
- evidence: CLAUDE.md gives the identity; the Essence and the positions the general engine, the amplifier, where a run ends, state in files, the name; the two REJ what was rejected.
- state: keep

### docs/about/how-a-thought-travels.md
- title: How a thought travels through the forge
- line: What happens to one idea from a rough brief to a saved release?
- kind: explanation
- reader: user, extender, evaluator
- says: One invented, generic thought followed through: it arrives as a brief; is chiselled into the intent by elicitation, rewritten for coherence every round; below the intent the project takes the layers it needs, an assignment, a BRD, user stories, a solution design, many ending at the intent; at every layer blind reviewers press on the documents and the thinking; research is planned and run where a position will rest on what the world already knows; outputs for every audience are generated through recipes, work products made beside them where the project needs work of its own, the documentation generated the same way; everything saved to git and released. Sources and research arrive at any stage. The main courses of events in one sentence each.
- inputs:
  CLAUDE.md#Document chain
  projects/forge/40-solution-design.md#How the parts work together
  projects/forge/10-intent.md#POS.0110
  projects/forge/10-intent.md#POS.0120
  projects/forge/10-intent.md#POS.0130
  projects/forge/10-intent.md#POS.1800
  projects/forge/10-intent.md#POS.1990
  projects/forge/10-intent.md#POS.1400
  projects/forge/10-intent.md#POS.0400
  projects/forge/10-intent.md#POS.0540
  projects/forge/10-intent.md#POS.1860
  projects/forge/10-intent.md#POS.0710
  projects/forge/10-intent.md#POS.0180
  projects/forge/10-intent.md#POS.1100
  projects/forge/10-intent.md#POS.1520
- links:
  `docs/about/the-document-chain.md`: the chain as a star.
  `docs/about/the-user-stories.md`: the stories, the layer between the BRD and the solution design.
  `docs/about/isolated-reviewers.md`: why the reviewers never see the conversation.
  `docs/about/the-research.md`: how a research is planned before it is searched.
  `docs/about/renders-and-recipes.md`: how an output is generated from the artefacts.
  `docs/about/the-work-product.md`: an output made with work of its own.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no command syntax beyond names in passing; no forge project detail; no version numbers; nothing of merging and conflicts beyond "saved to git" (the working-together page's); no position the design's head lists as answered by no part; nothing of the BRD or the stories beyond one clause each; no pull request or user the intent cites; nothing of a thread beyond that what is being worked waits in one.
- made: derived
- evidence: CLAUDE.md, Document chain gives the chain; the solution design's head the main courses of events; the positions what each station is for, POS.1800 the BRD and POS.1990 the user stories among the layers, POS.0400 and POS.0540 the three kinds of reviewer, POS.1860 the research, POS.1520 the work product. The page tells it in the order a thought meets it.
- state: keep

### docs/about/the-principal-and-claude.md
- title: The principal and Claude
- line: Who decides, who proposes, and which rules bind Claude?
- kind: explanation
- reader: user, evaluator
- says: The two roles and the prime directives that follow, each with its reason where one is recorded: when unsure ask, raising what does not fit as a question and saying in words how sure a claim is; never introduce a convention unilaterally; many iterations are normal; research before inventing; advisory never blocking; structure over prose; one write per round and "written" means a file; one mechanism in one place, the principal's request in free words being the command, run through its definition as if he had typed it. Why: nothing enters content because Claude proposed it; the rules bind Claude, not the principal. Authorship is the principal's whether an artefact is found together or handed over. One worked example of a question raised, generic.
- inputs:
  CLAUDE.md#Roles
  CLAUDE.md#Prime directives
  projects/forge/10-intent.md#POS.0005
  projects/forge/10-intent.md#POS.0010
  projects/forge/10-intent.md#POS.0020
  projects/forge/10-intent.md#POS.0030
  projects/forge/10-intent.md#POS.0040
  projects/forge/10-intent.md#POS.0050
  projects/forge/10-intent.md#POS.0070
  projects/forge/10-intent.md#POS.0190
  projects/forge/10-intent.md#POS.0200
  projects/forge/10-intent.md#POS.0430
  projects/forge/10-intent.md#POS.1070
  projects/forge/10-intent.md#POS.1370
  projects/forge/10-intent.md#POS.1410
- links:
  `docs/about/working-methods.md`: the named ways the two work together.
  `docs/about/how-the-rules-are-held.md`: how the harness backs the principal's word.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no name, role or handle of an instance's principal; no directive as an instruction to Claude beyond what it means for the person; no decision record cited; no project the reasons were learnt on; no run record or source of the forge project named.
- made: derived
- evidence: CLAUDE.md, Roles and Prime directives give the rules, directive 10 the request in free words as the command; the positions their reasons, POS.1070 why one mechanism lives in one place. A directive whose reason no position gives is said to have its reason not recorded.
- state: keep

### docs/about/working-methods.md
- title: The working methods
- line: What are the named ways a working conversation runs, and why each exists?
- kind: explanation
- reader: user, evaluator
- says: The forge's vocabulary of collaboration, none a command: Walkthrough, Propose never decide (and `??`), Step by step, Elicitation interview, In pieces, Draft early, Reflect back, One write per round (`write`), Intent-first, Handing over, Recommend do not push, Plain speech, Kind not count. For each, what it is in the operating layer's wording and why in the intent's: the one-item rule because text loaded once dissolves in a long conversation, which is why a hook repeats it with the lines of conduct at every prompt; `question` as a verdict so that a question is never mistaken for a yes; one write per round, because writing after every exchange buries the substantive change under churn; intent-first, a change of substance going into the intent first and from there down the chain, whichever layer showed the need for it, the rule stated with no reason recorded; step by step because consent is given to a concrete operation, a run of several agents arriving with the model and the size said, every such step closing with the verdict line so that the word is a letter and a yes that carries a question is a question; the same line closing every question that asks the principal to decide (a choice between options, an either/or, whether to write), only a question for information Claude lacks ending bare; in pieces because the pieces are incomplete and a question would ask what the principal is about to write; handing over because the principal's attention is the scarce thing; plain speech because the principal reads the first lines and carries no IDs in his head; kind not count because a numeric limit answers a problem of kind with a rule of amount. Every list that needs a decision ends by offering a walkthrough. One worked example of a method invoked, generic.
- inputs:
  CLAUDE.md#Working methods
  .claude/skills/walkthrough/SKILL.md
  projects/forge/10-intent.md#Working methods
  projects/forge/10-intent.md#POS.1410
  projects/forge/10-intent.md#POS.0190
  projects/forge/10-intent.md#POS.0140
- links:
  `docs/use/walk-through-a-list.md`: the walkthrough as a procedure.
  `docs/about/elicitation.md`: the process the elicitation interview is one instrument of.
  `docs/reference/verdict-words.md`: the words the principal types.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no hook text and no count of the hook's lines; no dates or incidents of the intent's reasons; no project, run record or brief the methods were learnt on; nothing of the assistant's memory; no reason invented for intent-first, which the page says is not recorded.
- made: derived
- evidence: CLAUDE.md, Working methods gives every method's name and wording, the verdict line of Step by step, the run of several agents and the questions that ask for a decision among it; the walkthrough skill the shape and the verdicts; the intent's group Working methods the reasons each method's position gives (the walkthrough and its verdict words, in pieces, plain speech, kind not count, step by step, the repetition at every prompt) and POS.1410 the reason of handing over, POS.0190 the reason of one write per round, POS.0140 the rule intent-first names, which gives the rule and no reason. Where a method's reason no position gives, the page says the reason is not recorded. The page keeps CLAUDE.md's order.
- state: keep

### docs/about/elicitation.md
- title: Elicitation
- line: How are the principal and Claude meant to find an artefact together, and what is a definition?
- kind: explanation
- reader: user, extender, evaluator
- says: Elicitation is the process by which the principal and Claude find an artefact together: the conversation is the medium, the interview one instrument, research and sources others. Three things kept apart: the map of what must be found, the process by which it is walked, the template where the result lands, the map standing before the template because a template can be filled and still miss what the artefact is for. Every kind of artefact has a definition in seven blocks, Target, Inputs, Aim, Partner, Map, Instruments, Course, paired with its template; a Map is a map of what must be found, not a questionnaire. What is not elicitation: composing a recipe, which is configuration from known options; `/setup`; a walkthrough of findings, which has its shape already. Found together or handed over, authorship is the principal's. One worked example: a Map walked for an invented artefact.
- inputs:
  projects/forge/10-intent.md#Elicitation
  templates/artefact-definition.md
  CLAUDE.md#Document chain
- links:
  `docs/about/the-document-chain.md`: how the definitions make the chain a star.
  `docs/extend/add-an-artefact.md`: writing a definition of one's own.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no block of a particular artefact's definition; no brief of the forge project named; nothing of the Elicitation group's history beyond the reasons.
- made: derived
- evidence: the intent's group Elicitation states what elicitation is, the seven blocks and the Map, with the reasons it gives (the map before the template, a recipe as configuration, the walkthrough's shape); the skeleton shows the blocks; CLAUDE.md, Document chain says every artefact has a definition paired with its template. Where no input gives a reason, `/setup` among them, the page says the reason is not recorded.
- state: keep

### docs/about/the-document-chain.md
- title: The document chain
- line: Why is the chain a star of definitions, and how does it grow?
- kind: explanation
- reader: user, extender, evaluator
- says: The chain starts at a brief and its trunk is the intent; below the intent a project takes the layers it needs, none a condition of another. The chain is a star: each definition declares its own inputs, so a layer branches from any artefact by adding one definition, and the dispatcher never changes; a new kind is added by one command, said in one sentence with a link. Files numbered in tens. Which artefacts exist is the listing of the definitions directory. Substance changes go into the intent first. The chain never spans two principals. The diagram: the artefacts of today's chain with their inputs as the definitions declare them (the brief; the intent from the briefs; the assignment from the intent; the BRD from the assignment, or from the intent where there is none, a file someone gave yielding a work product instead; the user stories from the BRD, or from the intent for a small change, a requirements document of someone else yielding a work product; the solution design from the lowest layer above it, the intent alone, the assignment, the BRD or the user stories). One worked example, generic.
- inputs:
  CLAUDE.md#What this workspace is
  CLAUDE.md#Document chain
  .claude/skills/forge/SKILL.md
  .claude/skills/forge/states/brief.md#Inputs
  .claude/skills/forge/states/intent.md#Inputs
  .claude/skills/forge/states/assignment.md#Inputs
  .claude/skills/forge/states/brd.md#Inputs
  .claude/skills/forge/states/user-stories.md#Inputs
  .claude/skills/forge/states/solution-design.md#Inputs
  projects/forge/10-intent.md#POS.0100
  projects/forge/10-intent.md#POS.0140
  projects/forge/10-intent.md#POS.0580
  projects/forge/10-intent.md#POS.0700
  projects/forge/10-intent.md#POS.1400
  projects/forge/10-intent.md#POS.1430
- links:
  `docs/about/the-brief.md`: the first artefact.
  `docs/about/the-intent.md`: the trunk.
  `docs/about/the-brd.md`: the business requirements below the assignment.
  `docs/about/the-user-stories.md`: the stories below the BRD.
  `docs/about/elicitation.md`: what a definition is.
  `docs/extend/add-an-artefact.md`: adding a kind of artefact with `/new-artefact`.
  `docs/reference/artefacts.md`: the definitions of today, one row each.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no planned layer drawn as if it existed; no forge project history; no library path or company of an instance; no thread number from a definition's Inputs; nothing of POS.1430 beyond that one command adds a kind.
- made: derived
- evidence: CLAUDE.md gives the trunk, the growth and the numbering; the `/forge` skill the star; the Inputs blocks the arrows of the diagram; the positions the reasons, POS.1430 that a kind is added by one command. Where no input gives a reason, the page says the reason is not recorded.
- state: keep

### docs/about/the-brief.md
- title: The brief
- line: What is a brief, who writes it, and why is it rough on purpose?
- kind: explanation
- reader: user, evaluator
- says: An artefact page: a brief is the principal's text of one whole of thinking, free form, no IDs, rough on purpose because the chiselling is the intent's. Not the record of the finding. Nothing marks authorship; `(source: <path>)` and `(remark: ...)` carry something else. Three origins equally legitimate. A project may have more than one, mined into the single intent when the principal says so; how far each is mined is said by the record of the mining in the intent's history, from which the ledger shows it, a judgement and never a metric. Approved on his word, never locked. Kept in the language it is written in. One worked example: a generic five-line brief.
- inputs:
  .claude/skills/forge/states/brief.md
  templates/brief.md
  projects/forge/10-intent.md#POS.0110
  projects/forge/10-intent.md#POS.0920
  projects/forge/10-intent.md#REJ.0040
  projects/forge/10-intent.md#REJ.0180
  projects/forge/10-intent.md#REJ.0220
  CLAUDE.md#Prime directives
- links:
  `docs/use/write-a-brief.md`: composing one.
  `docs/about/the-intent.md`: where the brief is mined.
  `docs/about/languages.md`: which language each kind of document carries, the brief the one exception.
  `docs/reference/history-companion.md`: the shape of the mining record.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no brief of the forge project named or quoted; no Course steps; no author field value; nothing of the prime directives but directive 6's language exception; no record line of the mining copied; no reason invented for the mining record standing in the intent's history, which no input gives.
- made: derived
- evidence: the definition gives the wording and how the files are made; the template the header; the positions what a brief is and why, POS.0920 that a project may have more than one brief, that the ledger shows how far each is mined from the record of the mining in the intent's history, and that "how much" is a judgement and never a metric; the three REJ what was rejected; prime directive 6 the language exception, whose reason no input records.
- state: keep

### docs/about/the-intent.md
- title: The intent
- line: What does the intent hold, why is it rewritten every round, and where does solving go instead?
- kind: explanation
- reader: user, evaluator
- says: An artefact page: the intent is the consolidated current state of what the principal holds, rewritten for coherence every round, never a log; it exists because the context of a conversation dies and anything of value must live in a file. It holds positions with reasons and provenance, facts, rejected directions; a position says what the principal holds and why and is dated once, the way to it going into its history. What is being worked lives in threads, files of their own beside the intent and read with it: the intent says what holds, the threads what is being worked (one sentence, link). An intent says what is wanted and why and does not solve: the test of a sentence is whether it would still hold if the thing were realised wholly differently. Complete for now when no thread blocks the next layer, never finished. One worked example: a generic position with its reason.
- inputs:
  .claude/skills/forge/states/intent.md
  templates/intent.md
  projects/forge/10-intent.md#POS.0120
  projects/forge/10-intent.md#POS.0230
  projects/forge/10-intent.md#POS.1390
  projects/forge/10-intent.md#REJ.0010
- links:
  `docs/use/forge-the-intent.md`: iterating it.
  `docs/about/threads.md`: what a thread is, what it holds and why threads are files of their own.
  `docs/about/elicitation.md`: how the intent is found.
  `docs/about/versioning-and-history.md`: the history companion a position's past lives in.
  `docs/about/the-solution-design.md`: where the solution goes instead.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no position or thread of the forge project quoted; no numbering rules beyond naming the prefixes; nothing of a thread's header, birth or closing, which are the threads page's; no challenge or brief the position cites.
- made: derived
- evidence: the definition gives the wording, its Aim what the intent keeps and when it is complete for now, and its Threads and files block that the threads are files read with the intent; the template of the intent its shape; POS.0120 why the intent exists, what a position carries and what goes into its history instead; POS.0230 and POS.1390 the positions' form and the test that divides the intent from the solution; REJ.0010 why a Q&A log was rejected.
- state: keep

### docs/about/threads.md
- title: Threads
- line: What is a thread, what does it hold and not hold, and why is every thread a file of its own?
- kind: explanation
- reader: user, evaluator
- says: A concept page: a thread is one matter of a project set aside to be taken up later, a task, a question, a decision to make, an idea; the forge does not ask which. It says what the matter is, where it came from, how much it matters, what waits on it where something does and what will close it, and carries what is known of the matter until it is taken up: the situation and its evidence, what was said and tried, the plan of a change under way, the proposals that await a decision, an unfinished conversation, Claude's view marked as its own. What it does not hold: a second matter, which is a thread of its own; what has been decided, which goes into the document the thread concerns; the text of a source, which is cited by path; the thing being made, which lives in its own file with the thread pointing there. A thread may concern an artefact, a recipe, a work product or any other document of the project. Every thread is a file of its own in `threads/`, and its header is its state: what it concerns, where it came from, whose it is, its priority (high, medium or low), what waits on it where something does, and whether it is open or closed. The priority says when the matter is taken up, not how much an item binds; a thread without a priority is read as medium and one without an owner as owner not said, so that no project need be migrated. The owner is the handle the instance gives its principal, never the git identity, which a project outside git lacks and which would put a name and an address into a public file. A thread is born on the principal's command only, whatever the matter came from, his own word, a document or Claude's synthesis; Claude may say that a matter deserves one. It is rewritten freely while open and has no version and no history of its own; the birth and the closing are records in the intent's history, or in the brief's while the project has no intent, not every saving of its debate; a closed thread is immutable and is the archive, and what returns is a new thread citing the old one; a thread is never moved, renamed or deleted, the one exception a number taken twice at a merge (one clause, link). Why files: two people on different threads never conflict, Claude reads only the threads it needs, and no merge need handle a block with an inner state; the price is a directory of many small files. Why the rules stand in a skill of their own: a thread is born outside the round of the intent too. The list of the open threads is made by the ledger, never kept by hand. One worked example: a generic thread, its header, its opening paragraph and one dated continuation.
- inputs:
  .claude/skills/thread/SKILL.md
  templates/thread.md
  projects/forge/10-intent.md#POS.0120
  projects/forge/10-intent.md#POS.1680
  projects/forge/40-solution-design.md#SOL.0720
  projects/forge/40-solution-design.md#SOL.0960
- links:
  `docs/use/set-a-matter-aside.md`: the command `/thread`, which lists, bears and takes up threads.
  `docs/about/the-intent.md`: the intent, which says what holds while the threads say what is being worked.
  `docs/about/the-ledger.md`: the ledger, whose Waiting list is made from the open threads.
  `docs/about/working-together.md`: how files merge when two people work on one project.
  `docs/about/stable-ids.md`: how a number taken twice is settled.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no thread of the forge project or of any project quoted or numbered; no challenge, brief, issue or date the positions cite; no record line copied from the history template; nothing of the design items beyond the choice of a file per thread and of a skill of its own, with what each costs; no script or module name; no rule on how a project's threads are sorted.
- made: derived
- evidence: the thread skill gives what a thread is, what it holds and does not, how the header is read, the upkeep, the life and the closing; the thread template the fields of the header and the three parts of the body; POS.0120 what a thread says and carries, that it is born on the principal's command only and that the intent's history, or the brief's, records its birth and closing; POS.1680 the header's fields, what the priority means, how a missing field is read and why, the owner as the instance's handle and not the git identity, the life of a thread and the reason threads are files; SOL.0720 the choice of a file per thread against one file with blocks and its cost, and that the ledger makes the list; SOL.0960 the choice of a skill of its own and its reason. Where the skill and the positions word a thing differently, the skill's wording and the position's reason stand.
- state: regenerate

### docs/about/the-assignment.md
- title: The assignment
- line: What makes an assignment complete, and where does assigning end and solving begin?
- kind: explanation
- reader: user, evaluator
- says: An artefact page: the assignment carries the in-scope substance of the intent to the recipients, complete and precise. Complete means nothing left to assumption: delegated or open on purpose is complete, silent is not. It assigns and does not solve, the boundary being the kind of content never its amount. Items with stable IDs, each an obligation in the indicative, no priorities, testability recommended, success criteria wanted not compulsory; in English the obligation is shall and shall not, strictly, and an artefact in another language uses that language's own verb of obligation under the same rule of kind, the forge naming no word of any other language; why an obligation in the indicative and not a conditional, a permission, a wish or MoSCoW, and why the verb follows the language of the artefact rather than being kept in English and translated by a render. Why a joint pass of three phases. Why the name. One worked example: a generic requirement item.
- inputs:
  .claude/skills/forge/states/assignment.md
  templates/assignment.md
  projects/forge/10-intent.md#POS.0130
  projects/forge/10-intent.md#Structure and style of an assignment
  projects/forge/10-intent.md#POS.0250
  projects/forge/10-intent.md#POS.1350
  projects/forge/10-intent.md#REJ.0050
  projects/forge/10-intent.md#REJ.0060
  projects/forge/10-intent.md#REJ.0120
  projects/forge/10-intent.md#REJ.0540
- links:
  `docs/use/distil-an-assignment.md`: the joint pass as a procedure.
  `docs/about/stable-ids.md`: why every item carries an ID.
  `docs/about/languages.md`: which language an artefact is written in.
  `docs/reference/requirement-style.md`: the rule set.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no rule set reproduced; no item of an instance project; no spin-off mechanics; nothing of the ID group's merge clash or blocks of IDs, which are not built; no group or company standard named; no language, project or wording the position cites as the case that changed the verb rule; no thread number or date.
- made: derived
- evidence: the definition gives the wording, the Requirement style and the two "why not"; the positions the reasons, POS.0250 the obligation in the indicative, shall in English, the language's own verb elsewhere and why; the four REJ what was rejected, REJ.0540 why the verb is not kept in English and translated by a render. Where no input gives a reason, the rejection of the name "mandate" among them, the page says the reason is not recorded.
- state: regenerate

### docs/about/the-brd.md
- title: The BRD
- line: What does a BRD hold, how does it start, and why does the forge name what it cannot know instead of writing it?
- kind: explanation
- reader: user, extender, evaluator
- says: An artefact page. What it is: the business requirements, `30-brd.md`, below the assignment and above the solution design; it breaks its parent into rules the stakeholders of each area review on their own, behaviour that must be agreed as a sequence, and qualities with values from the stakeholders, so that the delivery can estimate and the solution design can start. Who writes and reads it: an analyst working as the principal of his own project, with Claude as partner doing the recast; the stakeholders and the delivery teams read it. Made from: the assignment, read with the intent and the threads, or the intent alone where there is none; a file someone else gave is a third way in and yields a work product, never the artefact, since what someone said does not become the principal's position by being run through a command; around the parent the decisions, the ledger, the resource indexes of the project and of its libraries, and the roster of the instance, a library document cited by path that names the areas of the enterprise a BRD must consider and which of them are mandatory, a project with no enterprise around it having none and writing `Roster: none`. What it holds: four prefixes of its own (BR a business requirement, UC a use case at user-goal level, DEP a dependency, NFR a quality by category) beside OOS, ASM, TBC and SCR; the stakeholders as roles, the scope of the document, the touched areas of the enterprise walked against the roster, the phasing always stated, the terms, a traceability appendix; every BR and UC cites its parent; an open question is defined once, in Open questions, with its owner and its mark whether it blocks estimation, and an item whose rule is not known cites it in brackets; the Requirement style is the assignment's made stricter. Complete when nothing of the parent is left out in silence, every matter that must come from outside has its owner, and no open question that blocks estimation remains. How it is found: found together or drafted automatically on the principal's word, from a provenance map first. What the forge cannot know, it names: the suppliers' and systems' documentation, the standards and regulation, what the operations know are brought by the analyst; Claude writes none of it from imagination and puts a DEP or a TBC with an owner in its place, and the pass ends with the list of what must be supplied from outside. The reviewers: no lens of its own, `clarity` and `essence` read it as they read an assignment, a persona `business-analyst` hunts the world outside the parent, a check `brd` the mechanics. The stakeholders' sign-off is the organisation's act outside the forge. Why: each, as the positions give it; why the company's content lives in the instance's library and the engine carries a generic Map; why no prefix REF, no range of numbers for qualities, no FR, no lens of its own, no BRD of the chain from someone else's file. One worked example: a generic BR item with its parent and a generic NFR with a TBC for its value.
- inputs:
  .claude/skills/forge/states/brd.md
  templates/brd.md
  projects/forge/10-intent.md#POS.1800
  projects/forge/10-intent.md#POS.1810
  projects/forge/10-intent.md#POS.1820
  projects/forge/10-intent.md#POS.1830
  projects/forge/10-intent.md#POS.1840
  projects/forge/10-intent.md#POS.1850
  projects/forge/10-intent.md#POS.1990
  projects/forge/10-intent.md#REJ.0390
  projects/forge/10-intent.md#REJ.0400
  projects/forge/10-intent.md#REJ.0410
  projects/forge/10-intent.md#REJ.0420
  projects/forge/10-intent.md#REJ.0430
- links:
  `docs/use/write-a-brd.md`: iterating it with `/forge brd`.
  `docs/about/the-assignment.md`: the usual parent of a BRD.
  `docs/about/the-user-stories.md`: the layer that may follow a BRD.
  `docs/about/open-questions.md`: how an open question is written and what its mark of blocking is for.
  `docs/about/the-work-product.md`: what a BRD from someone else's file becomes.
  `docs/about/sources-and-research.md`: why what someone said is never silently the principal's position.
  `docs/about/projects-and-the-engine.md`: the library, a project of its own, where an instance keeps its roster of areas.
  `docs/reference/requirement-style.md`: the rule set of its items.
  `docs/reference/challenger-personas.md`: the business-analyst persona.
  `docs/reference/checks.md`: the `brd` check.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no company, group standard, colleague, fork, library path or instance roster named (the public standards the position names may stand); no trial, transcript, vendor, date, challenge or decision the positions cite; no thread number; no item of a real project; nothing of the Partner block as an instruction to Claude.
- made: derived
- evidence: the definition gives the target, the three ways in, the inputs around the parent with the roster as a library document of the instance cited by path and `Roster: none`, the Aim and its completion, the Partner's line of what Claude does not do, the Map's areas and the Requirement style with the TBC defined once and cited in brackets; the template the sections, `parent:` and the appendix; POS.1800 what the BRD is, where it stands, the analyst as the principal of a project of his own and that the company's content lives in the instance's library while the engine carries a generic Map; POS.1810 the ways in and the reason for the work product; POS.1820 what the forge names and why an assumption never settles an open question; POS.1830 the prefixes and the stricter style; POS.1840 the reviewers; POS.1850 the sign-off, whose reason no input records; POS.1990 that the user stories stand below the BRD and take it as their parent, and nothing more of them; the five REJ what was rejected and why. Where the definition and the positions differ in wording, the definition's wording and the position's reason stand.
- state: keep

### docs/about/the-user-stories.md
- title: The user stories
- line: What are the user stories, what does one story hold, and why does the export the stakeholders get leave the intent out?
- kind: explanation
- reader: user, extender, evaluator
- says: An artefact page. What it is: the user stories, `35-user-stories.md`, below the BRD and above the solution design: the parent broken into behaviour seen from the outside, what the user or the business sees happen and under which conditions it is accepted, so that the stakeholders approve them as a whole, the delivery makes its technical analysis and builds from them without an empty place, and the testers write their test cases from them; one item of the parent may be served by several stories and one story may serve several items, and the solution design cites the stories, never the reverse. Who writes and reads it: the principal with Claude, handed over by default; the stakeholders, the delivery and the testers read it. Made from: the BRD, read with the layers above it for the reasons it does not carry; or the intent with its threads where the change is small, the ask precise and without further impact, on the principal's word; a requirements document of someone else, registered and cited by path, yields stories that are a work product, never the artefact; around the parent the decisions, the ledger and the resource indexes. What it holds: stories only, under one prefix of its own, US; a story is a heading `US.NNNN — <name>`, a free sentence carrying who or what wants it, what happens and why (the form "As a... I want... so that..." neither required nor forbidden), its acceptance criteria as bullets in the indicative, one behaviour each, and then only the parts it has, under fixed English labels, `Edge cases` (situation and what happens), `Risks` (each with its mitigation or its consequences), `Note` (a link to an attachment or a technical analysis with what lies behind it), `Questions` (each a TBC item with its owner and whether it blocks the delivery, an item with an ID so that it can be cited by the item of the parent that takes its answer and seen by the ledger), `Reference`, the one part every story has, the BR, NFR, UC or DEP it serves, or in a small change the POS; a story is one function as the one who uses it meets it, its variants by condition, its qualities and its transitions being its criteria and edge cases, never stories of their own; a quality cutting across the whole is a story of its own; no vague word in a criterion, no priority, no estimate, no technical solution, no section of notes, dependencies or introduction; the labels English, the content in the project's language. Complete when every in-scope item of the parent is served by at least one story or said not to be, every criterion can be tested, no two stories contradict each other or describe one function twice, every open question has an owner and none that blocks the delivery is open; the stakeholders' approval of the whole is the instance's act. How it is found: handed over by default, Claude returning first the cut, the name of every story with a short description and the items of the parent no story serves, and only on the cut agreed the whole draft, walked story by story, an interview where the parent does not suffice for a story; what is missing stands as a question with an owner, never an assumption, and a change of substance goes to the parent first. The reviewers: no new critic and no new persona, `clarity` reads the stories with their Story style, `essence` compares them with their parent, a challenger of the roster may be sent where the principal wants the substance tried, and a check `user-stories` verifies the mechanics, coverage counted and never judged. The export the instance hands over is a render of the genre `user-stories-export`, made from the skeleton of that genre: two headings and a purpose line, then the stories one after another in the order of the artefact, each its heading, its sentence, its criteria and then only the parts it has, each label on a line of its own, no table and no line wrapped, each question on one line with its ID, its owner and whether it blocks, pasted into a wiki or a tracker; it leaves out every reference to a POS since the stakeholders never see the intent, a story whose Reference holds only POS losing its Reference part, so that the artefact keeps its references and the export changes without touching it. Why: each, as the positions give it; why a section of dependencies was rejected, the Reference carrying them; why no persona of its own, the business-analyst persona hunting in the BRD above what a persona would hunt in stories; why the export is a render of its own genre and not a format of the artefact. One worked example: one generic story with two criteria, one edge case, one question and its Reference, and the same story as the export shows it.
- inputs:
  .claude/skills/forge/states/user-stories.md
  templates/user-stories.md
  .claude/skills/recipe/genres/user-stories-export.md
  templates/recipe-user-stories-export.md
  projects/forge/10-intent.md#POS.1990
  projects/forge/10-intent.md#POS.2000
  projects/forge/10-intent.md#POS.2010
  projects/forge/10-intent.md#POS.2020
  projects/forge/40-solution-design.md#SOL.0920
- links:
  `docs/use/write-user-stories.md`: iterating them with `/forge user-stories` and making the export.
  `docs/about/the-brd.md`: the usual parent of the stories.
  `docs/about/open-questions.md`: how an open question is written and what its mark of blocking is for.
  `docs/about/the-solution-design.md`: the layer that cites the stories.
  `docs/about/the-work-product.md`: what stories from someone else's document become.
  `docs/about/renders-and-recipes.md`: the render, which the export is and the artefact is not.
  `docs/reference/requirement-style.md`: the Story style, rule by rule.
  `docs/reference/checks.md`: the `user-stories` check.
  `docs/reference/recipe-genres.md`: the export genre and its checklist.
  `docs/reference/templates.md`: the stories' skeleton and the export recipe's skeleton among the templates.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no pull request, user, clone, trial, project or date the positions and the design cite; no story of a real project; no product name of a wiki or a tracker; no source file of the forge project named; no brief of the forge project named; nothing of the Partner block as an instruction to Claude; no restatement of the Story style beyond what the shape of a story needs; nothing of the scripts' pattern of prefixes, which is the stable IDs page's; no reason invented for `Reference` being the one part every story has or for the approval being the instance's act, which no input records.
- made: derived
- evidence: the definition gives the target, the inputs with the three ways in, the Aim and its completion, the Partner's line of what Claude does not do, the Map, the Instruments, the Course and the Story style; the template the heading, the parts and their order, the fixed labels and `parent:`; the genre file that the export is a render and never the artefact and why it carries no table; the export recipe's skeleton the layout of the export, the two headings and the purpose line, the order of the stories, the parts each after a blank line with its label on a line of its own, no line wrapped and the POS left out, a story with POS alone losing its Reference part; POS.1990 what the stories are, where they stand, the many-to-many relation to the parent and the export without a POS, with the reason; POS.2000 how they are made with the reason; POS.2010 the shape of a story and why the section of dependencies was rejected; POS.2020 the reviewers with the reason; SOL.0920 the check without a persona and the export as a render of its own genre, each with what it was chosen against and its price. Where the definition and the positions differ in wording, the definition's wording and the position's reason stand.
- state: keep

### docs/about/the-solution-design.md
- title: The solution design
- line: What does a solution design hold, and why does it restate nothing above it?
- kind: explanation
- reader: user, extender, evaluator
- says: An artefact page: the solution design says how the things wanted are realised, kept current, read by whoever realises it without the principal in the room. Derived from the lowest layer above it, the intent alone, the assignment, the BRD or the user stories; worth writing where the way is not obvious or a choice has a price. It holds what is designed, whole enough that the thing can be built from it without a look at what realises it: what each part does, why, against what, at what price, how the parts fit; an item carries the detail of its part, whatever file realises it, and names that file by path; it cites the layer above by ID and never restates it. The shape of a SOL item; a TBC with its owner, its mark whether it blocks realisation and what would close it (one clause, link). Why an intent does not solve and a design does, with the test of a sentence. One worked example: a generic SOL item.
- inputs:
  .claude/skills/forge/states/solution-design.md
  templates/solution-design.md
  projects/forge/10-intent.md#POS.1390
  projects/forge/10-intent.md#POS.1400
  projects/forge/10-intent.md#POS.1420
- links:
  `docs/use/design-the-solution.md`: iterating it.
  `docs/about/the-intent.md`: the layer whose "what" this answers.
  `docs/about/the-user-stories.md`: the stories, which a design cites and never the reverse.
  `docs/about/open-questions.md`: how an open question is written and what its mark of blocking is for.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no item of the forge's own design quoted; no check named that does not exist; no thread number the positions cite; no claim that the detail of a part is left to the file that realises it, which the design no longer holds.
- made: derived
- evidence: the definition gives the wording, its Aim that the design holds what is designed whole enough to build from, and the shape of an item, which carries the detail of its part and names the file; POS.1390 the division between intent and solution with its reason; POS.1400 and POS.1420 what the design is, where it is derived from and what it holds. Where no input gives a reason, the audience without the principal in the room among them, the page says the reason is not recorded.
- state: keep

### docs/about/the-work-product.md
- title: The work product
- line: What is a work product, why is it two files, and why is it neither an artefact nor a render?
- kind: explanation
- reader: user, extender, evaluator
- says: A concept page: a work product is an output of the project made with work of its own, a model, an analysis, a worked task, in whatever form the work needs; it takes its inputs from the chain and the resources, is iterated, is handed over, and what it shows flows back into the intent. It is two files in `work/`: the file, named by the work alone, holds the content; the specification beside it holds the way and the why (the task, the inputs cited by ID and path and never copied, the method, assumptions as ASM, open matters as TBC, how the file is made), versioned with its history companion and approvable. The specification is in the project's language, the file in the language the work needs. The principal works with the file freely; whether the file is current, stale or worked by hand is recorded in the specification's history, and the ledger's Work table shows it. Why it is not a render (a render carries no content of its own and is never edited by hand), not a research note, not an artefact of the chain; why stretching the render was dropped. One worked example: a generic specification.
- inputs:
  projects/forge/10-intent.md#POS.1520
  projects/forge/40-solution-design.md#SOL.0640
  templates/work.md
  CLAUDE.md#Document kinds
- links:
  `docs/use/work-a-work-product.md`: working one with `/work`.
  `docs/about/renders-and-recipes.md`: the render, which a work product is not.
  `docs/about/documents-and-records.md`: the kinds of document a project holds.
  `docs/reference/templates.md`: the specification's skeleton.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no work product of a real project; no command steps beyond one sentence; nothing of the design's group beyond SOL.0640.
- made: derived
- evidence: POS.1520 gives what a work product is, the two files, its neighbours and the reason the render was not stretched; SOL.0640 the one command, the Work table made by the ledger script from the records and its choice; the template the shape of the specification; CLAUDE.md, Document kinds the row of the kind.
- state: regenerate

### docs/about/open-questions.md
- title: Open questions
- line: How is an open question written in every document, and what is its mark of blocking for?
- kind: explanation
- reader: user, extender, evaluator
- says: A concept page. What it is: wherever a document of the chain or a work specification holds an open question, it is a TBC item with its owner, the questions of a user story among them. How it works: one list item, its ID, the owner in brackets, then the question; in the layers whose definition says what an open question can keep the document from, the brackets carry one mark after the owner, `blocker: yes` or `blocker: no`, the same in every such layer: the BRD, where it keeps from estimation, the solution design, from realisation, the user stories, from delivery; what done means stays the definition's. The assignment and the work specification carry the owner alone, since their definitions name nothing an open question could keep them from. What would close a question is said where that is more than its owner's answer, in the solution design and the work specification. A question with no owner (`owner: unassigned`), one that blocks and one whose answer is the principal's stand in the list of what waits on the principal, whoever is named as owner; one that has an owner and blocks nothing stays in its document, which is complete with it. A document written before the mark may be brought to it by a step of the migration (one clause, link). Why: a mark worded per layer made the rule of that list, the ledger's template and its script name every layer's wording, and each new layer would have added its own; a field nothing reads is filled without meaning; the list says what a document still lacks, never who owes it; why one set of fields in every layer was rejected. One worked example: the item in a BRD, in a solution design and in an assignment, generic, the number shown as `NNNN`.
- inputs:
  projects/forge/10-intent.md#POS.2040
  projects/forge/10-intent.md#POS.1620
  projects/forge/10-intent.md#REJ.0560
  projects/forge/40-solution-design.md#SOL.0980
  templates/ledger.md#Waiting on principal
  templates/brd.md
  templates/solution-design.md
  templates/user-stories.md
  templates/assignment.md
  templates/work.md
- links:
  `docs/about/the-ledger.md`: the list of what waits on the principal, made by rule.
  `docs/about/the-brd.md`: the BRD, whose open questions may block estimation.
  `docs/about/the-user-stories.md`: the stories, whose questions stand inside their story.
  `docs/about/the-solution-design.md`: the design, whose open questions say what would close them.
  `docs/use/migrate-a-project.md`: the step that brings a document written before to the one mark.
  `docs/reference/id-scheme.md`: the prefix TBC and where its items live.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no open question of the forge's own design or of any project; no discussion, issue, date or version the positions and the design cite; no wording of the mark from before; nothing of the templates beyond the item of an open question; no script name; no reason invented for the number of the layers that carry the mark.
- made: derived
- evidence: POS.2040 gives the one way, the mark, which layers carry it and the reason; SOL.0980 the notation of the item, what the definitions name and the step of the migration; POS.1620 and the ledger's template which questions wait on the principal, and POS.1620 why; REJ.0560 why not every field in every layer; the templates the item as each layer has it.
- state: keep

### docs/about/documents-and-records.md
- title: Documents and records
- line: What kinds of document does a project hold, and why does state live in files?
- kind: explanation
- reader: user, extender, evaluator
- says: "Document" is every file of a project; "artefact" is reserved for the documents of the chain. Every document has one kind, in six groups: artefacts; records (history and decisions append-only; reviews and challenges immutable); state (the ledger made at read time, the project file written once, the threads, the indexes, the documentation map); rendering (recipes, renders, pages); work (the work product); resources (sources and research, a research of several questions being a bundle). Three files have no kind and are read by the forge as no document: a file of the engine's working folder `tmp/`, the player page of the videos, and the principal's own file beside the forge's in `renders/` or `published/`. Why state lives in files and never in the conversation. The ledger is the single source of truth for state, made from the other files and never written by hand, said in one sentence with a link. Why immutability is a process rule. Prose hard-wrapped at about 72 columns. One worked example, generic.
- inputs:
  CLAUDE.md#Document kinds
  templates/decisions.md
  projects/forge/10-intent.md#POS.1080
  projects/forge/10-intent.md#POS.0160
  projects/forge/10-intent.md#POS.0320
  projects/forge/10-intent.md#POS.0330
  projects/forge/10-intent.md#POS.0550
- links:
  `docs/reference/document-kinds.md`: the table of kinds, verbatim.
  `docs/about/the-ledger.md`: what the ledger is made from and why nobody writes it.
  `docs/use/end-a-session.md`: the command that says what lives only in the conversation.
  `docs/about/versioning-and-history.md`: the history companion of every versioned kind.
  `docs/about/the-documentation.md`: the map and the pages.
  `docs/about/the-work-product.md`: the work kind.
  `docs/about/renders-and-recipes.md`: the principal's own files beside the forge's, which have no kind.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no table reproduced; no forge project ledger content; no merge driver of the record files, which is not built; no "one sentence per line", which is not built; no run record or source of the forge project named.
- made: derived
- evidence: CLAUDE.md, Document kinds gives the groups and kinds and the three files that have no kind; the decisions skeleton the shape of a record; the positions the reasons, POS.0550 why immutability is a process rule and not a mechanism of git. Where no input gives a reason, the page says the reason is not recorded.
- state: keep

### docs/about/the-ledger.md
- title: The ledger, made from the records
- line: Why is the ledger made at read time from the other files, and where does the state it shows really live?
- kind: explanation
- reader: user, extender, evaluator
- says: A concept page. What it is: the ledger is the single source of truth for a project's state (its briefs, documents, renders, published files, work products, sources, research, dependencies, findings, challenges and what waits on the principal), made at read time by a script from the project's documents and never kept in git; nobody writes a row, and every command that changes state makes it afresh. How it works: what only the ledger once knew lives in records and fields where it belongs: the mining of a brief as a record in the intent's history, the settling of a finding or a challenge as a closing record or a decision's verdict line, a work product's state in its specification's history, a source's date and form in its index entry, a published file's provenance in its companion; a record of state only carries the current version and does not raise it. Waiting on the principal is a rule, not a list: the open threads, the open questions a document is not finished with (his own, one without an owner, one that blocks, whoever owns it; link), the open findings of a critic and the open challenges, and the parked ones under a heading of their own. The Reports section says what the merged files cannot say by themselves (an ID defined twice, a closed thread touched later, a thread cited with no file), and a file the script cannot read is named in the header instead of breaking the run. The hand-kept ledger of a migrated project stays as an immutable archive, read for every item with no newer record. Where the state is wanted on the remote, a release writes it as a tracked render. Why: the ledger was the one file present at every collision of two people or two windows on one project, since every operation wrote it; made at read time it stops being a thing to merge; a hand-kept list of what waits differed from any rule in both directions. One worked example: a generic closing record and the ledger row it yields.
- inputs:
  CLAUDE.md#Ledger
  templates/ledger.md
  templates/history.md
  scripts/forge-ledger.py
  projects/forge/10-intent.md#POS.1600
  projects/forge/10-intent.md#POS.1610
  projects/forge/10-intent.md#POS.1620
  projects/forge/10-intent.md#POS.1630
  projects/forge/10-intent.md#POS.1640
  projects/forge/10-intent.md#POS.1650
- links:
  `docs/reference/ledger.md`: the tables, their columns and the state words, exactly.
  `docs/use/see-where-a-project-stands.md`: the map and `/ledger`, which read it.
  `docs/about/open-questions.md`: how an open question is written and which of them wait on the principal.
  `docs/about/documents-and-records.md`: the kinds of document the ledger is made from.
  `docs/about/upgrades-and-migration.md`: the migration that turned a hand-kept ledger into an archive.
  `docs/about/working-together.md`: why the ledger never conflicts when two people work on one project.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no landing of branch records, no `+` version token, no version on a branch, which the forge does not have; no report the ledger template does not list (a version given twice among them); no row of a real project's ledger; no project named at whose merges the reason was found; no count of documents or reports; no slug from the script's examples; no reason invented for the archive being kept immutable, which no input records.
- made: derived
- evidence: CLAUDE.md, Ledger gives the made-at-read-time rule, that nobody writes a row and where what only the ledger knew lives; the ledger skeleton the tables, the Waiting rule, the Reports and the archive; the history skeleton the records of state; the script's header the kinds of document it reads and that an unparsable file is a header line; POS.1600 to POS.1650 the reasons and the state render, POS.1640 and the skeleton's Reports agreeing on the three reports.
- state: regenerate

### docs/about/versioning-and-history.md
- title: Versioning and history
- line: What does a version number mean, what is a major, and where does a document's history live?
- kind: explanation
- reader: user, extender, evaluator
- says: Integers denote signed-off versions, drafts 0.x; status agrees with the number; a recipe carries no status and stays 0.x unless the principal names an integer, from which the count goes on, the number his own mark and not an approval, because approval has a meaning only where someone receives the document and a recipe is received by nobody. A header carries nothing that changes with a round: the date and the last change of a document are computed from its history by whatever reads them, so that no field asks for a write at every round. What a major of the forge's own intent is, what it passes before its tag and what its test attests. Every versioned document, a work specification included, keeps its history in an append-only companion beside it, a log of one record per change with the reason, Action and Was; a record of state only (a mining, a closing, a work product's state) carries the current version and does not raise it. A record is written in the same step as the change it records, appended at the end of its file through a script and never by an edit, because a line that an editor can place anywhere breaks the order the log is read by; the reflection before a write shows the new wording and the records together. Why: the way to an item does not belong in the item; the log is the single primary from which commit messages and release notes derive; a history is searched by `/history`, never loaded whole, because the history of an item is scattered over the log, the archive and the records of other items. One worked example: a generic record.
- inputs:
  CLAUDE.md#Versioning & status
  templates/history.md
  projects/forge/10-intent.md#POS.0300
  projects/forge/10-intent.md#POS.0310
  projects/forge/10-intent.md#POS.0710
  projects/forge/10-intent.md#POS.1570
  projects/forge/10-intent.md#POS.1630
  projects/forge/10-intent.md#POS.0730
  projects/forge/10-intent.md#POS.1510
  projects/forge/10-intent.md#REJ.0110
- links:
  `docs/reference/versioning-and-front-matter.md`: the fields and the scheme, exactly.
  `docs/reference/history-companion.md`: the record's shape, and the archive of a history written before the log.
  `docs/use/read-the-history-of-an-item.md`: reading one item's history by command.
  `docs/use/release-a-version.md`: where the tag of a major is proposed.
  `docs/about/renders-and-recipes.md`: the recipe, the one versioned kind that is never approved.
  `docs/reference/scripts.md`: the script that appends a record or a decision at the end of its file.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no record of the forge project; no version number of the forge; no list of the checks a major of the forge ran as a history; no `landed` kind, `+` token, landing on main or version written on main only, which are not built; nothing of POS.0710 beyond the recipe's version and its reason; no challenge or thread the positions cite; no option of the record script.
- made: derived
- evidence: CLAUDE.md gives the scheme, the header rule, the recipe's integer on the principal's word, the companion rule and that a record is written in the same step as the change through the record script, never by an edit; the template the record and the records of state; the positions the reasons, POS.0300 what a major passes and attests, POS.0310 why the end of an append-only file is found by a mechanism and that the reflection shows the wording and the records, POS.0710 why a recipe stays 0.x and what an integer means on it, POS.1570 the header and POS.1630 the state records, POS.1510 why the history is searched by a script; REJ.0110 the rejected scheme. Where no input gives a reason, the page says the reason is not recorded.
- state: regenerate

### docs/about/stable-ids.md
- title: Stable IDs
- line: Why does every item carry an ID that is never renumbered, and what happens when two items share one number?
- kind: explanation
- reader: user, extender, evaluator
- says: Every item carries `PREFIX.NNNN`, a prefix of two or three letters, four digits as long as the number fits and a fifth only beyond 9999, numbered in tens with each group at the next hundred, global and stable, never renumbered, every sorting numeric. The one exception: two items with one number in one project, however they came to it (a merge of two branches, a hand's edit, documents born apart), are settled the same way: the older keeps its number, the younger takes a new one with a `changed` record naming the clash, its citations corrected and a thread's file renamed with it; a finding or a challenge that clashes is renumbered wherever the ledger reads its state (the heading of every report that names it, the subject of its `closed` record, the ID of its Verdict line, and of a line that settles several items its ID alone), nothing but the number changing and the same `changed` record saying so, the one exception to the immutability of a report, a record and a decision, because the ledger finds the state by the number alone and a `closed` record or a Verdict left under the old number would settle the other item; the ledger script reports the clash and writes nothing, and the renumbering is Claude's with the principal, never Claude's alone. IDs stay one sequence per project, taken at the write, with no blocks per author. Why structure over prose: an item with a stable ID can be cited, reviewed, traced and changed one at a time. Why the fifth digit: a prefix may outgrow four digits on use alone. Why two letters are allowed beside three: the BRD's prefixes had two already. Why a fact, a position and a thread have prefixes of their own; why a thread carries its origin. Why detection and the existing remedy over blocks of IDs: a clash is rare on a project of one or two people. One worked example, generic.
- inputs:
  CLAUDE.md#ID scheme
  projects/forge/10-intent.md#POS.0200
  projects/forge/10-intent.md#POS.0220
  projects/forge/10-intent.md#POS.0230
  projects/forge/10-intent.md#POS.1790
  projects/forge/10-intent.md#REJ.0020
  projects/forge/10-intent.md#REJ.0100
- links:
  `docs/reference/id-scheme.md`: the prefix table and the numbering rules.
  `docs/use/settle-a-conflict.md`: where a number taken twice usually shows up, after a merge.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no table; no ID of an instance project; no group name of a company standard; no decision, challenge, report name, source or date the positions cite; no count of the forge's own positions; no blocks of IDs, allocation over branches or hashed IDs presented as anything but a rejected direction; no project named at which a clash occurred; no run record or source of the forge project named.
- made: derived
- evidence: CLAUDE.md gives the rules, the two or three letters, the fifth digit, the numeric sort and the one exception; POS.0220 the exception's procedure, the renumbering of a finding or a challenge wherever the ledger reads its state with its reason, the reason for the fifth digit and why two letters are allowed; POS.1790 the one sequence, no blocks, and the reason detection was chosen; POS.0200 and POS.0230 the reasons for structure and the prefixes; the two REJ what was rejected.
- state: regenerate

### docs/about/isolated-reviewers.md
- title: The isolated reviewers
- line: Why do three kinds of reviewer never see the conversation, and what does their agreement mean?
- kind: explanation
- reader: user, extender, evaluator
- says: Three kinds of reviewer of one shape: the critic, the challenger, the check. All run as isolated subagents that see the project's documents and never the working conversation, on the session model, the light check alone excepted, which verifies bookkeeping and runs at every save and so runs on another model, named in its file; their blindness is the source of their value. What holds for every isolated subagent of the forge (a reviewer, a renderer, a documentation agent, a research agent) in one sentence: it sees nothing of the conversation, reads every input from disk in its own run because the copy of the core file in its context may be older, and lets no instance fact into what it returns. All reviewers run on the principal's word alone, because a run costs tokens, some checks a great deal, and what is spent is his to decide; the word may be given once in a command's definition that names the checks it runs, and what is ruled out is a run on Claude's own judgement. Settled by walkthrough, reports immutable and dated, each named by its date, the time and a short content hash so that two branches never make the same name; nothing blocks. Every agent returns its report with its findings unnumbered and writes nothing; the command numbers it and files it, one report at a time, so that no ID is given twice and reviewers may run in parallel. A filed finding is reported under the ID it has, still open, reopened or verified resolved, and a rejected one is not raised again. The shared behaviour of each kind is one contract, the agent file owns only its Lens; a new lens, persona or check is added by one command on the principal's decision (one clause, link). Isolation is not independence: the reviewers share one model family with the author, so their agreement is never validation; the calibration lies outside, in people or another model family, said in one sentence with a link. Instance facts never enter a report. One worked example, generic.
- inputs:
  CLAUDE.md#Isolated reviewers
  .claude/skills/check/SKILL.md
  projects/forge/10-intent.md#POS.0400
  projects/forge/10-intent.md#POS.1120
  projects/forge/10-intent.md#POS.1140
  projects/forge/10-intent.md#POS.1720
  projects/forge/10-intent.md#POS.0430
  projects/forge/10-intent.md#POS.0440
  projects/forge/10-intent.md#POS.0450
  projects/forge/10-intent.md#POS.0540
  projects/forge/10-intent.md#POS.0790
  projects/forge/10-intent.md#POS.0930
  projects/forge/10-intent.md#REJ.0080
- links:
  `docs/about/the-critic.md`: what the critic judges.
  `docs/about/the-challenger.md`: what the challenger judges.
  `docs/about/the-check.md`: what a check verifies.
  `docs/extend/add-a-reviewer.md`: the command that adds a lens, a persona or a check.
  `docs/about/another-model-family.md`: the link to a model of another family, and why its reviewers are not built yet.
  `docs/use/walk-through-a-list.md`: how findings are settled.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no roster; no contract text; no reviewer on another model family presented as built; the documentation agents and the research agent are not reviewers; no version on a branch in a report, which is not built; no date the positions cite; no trial or thread the positions cite; nothing of the check skill beyond that the command files one report at a time and numbers its findings.
- made: derived
- evidence: CLAUDE.md, Isolated reviewers gives what holds for every isolated subagent, the three jobs kept strictly apart, the session model, the walkthrough, the immutable dated reports, how a filed finding is reported and that a rejected one is not raised again, and the contract with its Lens; the check skill's step 1 the filing by the command, one report at a time, so that no ID is given twice; POS.0400 why a reviewer runs on the principal's word alone and where that word may be given once; POS.1140 why the command numbers and files and that reviewers may therefore run in parallel; POS.1720 why the names are unique; POS.0790 that isolation is not independence and that another family is reached over the link, the research first; POS.0930 why the reviewers run on the session model and why the light check does not; the other positions the reasons; REJ.0080 why review and challenge are two reviewers. Where no input gives a reason, the page says the reason is not recorded.
- state: keep

### docs/about/the-critic.md
- title: The critic
- line: What does a critic lens judge, and why two lenses?
- kind: explanation
- reader: user, extender, evaluator
- says: The critic judges the quality of the artefacts as documents through a lens, never the substance; two lenses because one critic hunted formalities and never guarded the chain: `clarity` reads each artefact on its own, `essence` distils every adjacent pair blind and compares. A target narrows a run to one artefact, or to any file of the project read with the chain around it, a work product with its specification, so that what Claude composes gets the isolated look as well. How it works: regression first, respect for rejected findings, sharp and few, each artefact judged against its own definition, deliberate omissions never defects; the lens returns its report with its findings unnumbered and the command numbers and files it, so that no ID is given twice. What it produces. One worked example of a finding, generic.
- inputs:
  .claude/skills/critic-contract/SKILL.md
  projects/forge/10-intent.md#POS.0400
  projects/forge/10-intent.md#POS.0410
  projects/forge/10-intent.md#POS.0270
  projects/forge/10-intent.md#POS.1140
  CLAUDE.md#Isolated reviewers
- links:
  `docs/use/critique-the-documents.md`: running a lens.
  `docs/reference/critic-lenses.md`: the lenses and their angles.
  `docs/extend/add-a-critic-lens.md`: adding a lens of one's own.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no report template; no instruction to the agent copied as such; no finding of the forge project.
- made: derived
- evidence: the contract gives subject, target, way of working and output, the lens returning its report and the command filing and numbering it; the positions why two lenses, why a file may be the target and why testability is a recommendation, POS.1140 why the command gives the IDs and never the agent; CLAUDE.md, Isolated reviewers how a filed finding is reported and that a rejected one is not raised again. Where no input gives a reason, the page says the reason is not recorded.
- state: regenerate

### docs/about/the-challenger.md
- title: The challenger
- line: What does a challenger persona attack, and why may it be wrong?
- kind: explanation
- reader: user, extender, evaluator
- says: The challenger attacks the substance through a persona with a register and blind spots of its own. Its target is an artefact, any file of the project read with the chain around it, or the whole chain. How it works: reads for what is not there, grounds itself externally, never fabricates, three to seven challenges by severity with an epistemic status, never proposing edits; it may be wrong. What it produces. Why best run before the next layer; that rejecting and parking are legitimate outcomes and silently ignoring is not; that an accepted challenge is mended wherever it needs to be. One worked example, generic.
- inputs:
  .claude/skills/challenger-contract/SKILL.md
  projects/forge/10-intent.md#POS.0420
  projects/forge/10-intent.md#POS.0440
  projects/forge/10-intent.md#POS.0450
  projects/forge/10-intent.md#POS.0790
- links:
  `docs/use/challenge-the-thinking.md`: running a persona.
  `docs/reference/challenger-personas.md`: the personas and what each hunts.
  `docs/extend/add-a-challenger-persona.md`: adding a persona of one's own.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no report template; no challenge of the forge project; no persona text.
- made: derived
- evidence: the contract gives subject, target, way of working and output; the positions the reasons. Where no input gives a reason, the page says the reason is not recorded.
- state: keep

### docs/about/the-check.md
- title: The check
- line: What does a check verify, why is it read-only, and who files its report?
- kind: explanation
- reader: user, extender, evaluator
- says: A check verifies mechanical conformance with the current conventions, never substance or quality, each check owning one concern; it reads the rules at their owners. Read-only: it returns its report and the command files it, only when it has findings. Findings only, precise to file and line, ranked; a finding decided once by a decision is not raised again, and a known one is reported under the ID it has. Advisory. Composition is the caller's: `/save` runs `light` unless told otherwise, `/release` runs `light` and `project`, for the engine `engine` too; any other check runs on the principal's word. The light check runs on a model of its own, named in its file, every other on the session model (one clause, link to the reviewers). One worked example, generic.
- inputs:
  .claude/skills/check-contract/SKILL.md
  .claude/skills/check/SKILL.md
  .claude/skills/save/SKILL.md
  .claude/skills/release/SKILL.md
  projects/forge/10-intent.md#POS.0540
  projects/forge/10-intent.md#POS.0570
  projects/forge/10-intent.md#POS.1140
- links:
  `docs/use/check-conformance.md`: running a check.
  `docs/about/isolated-reviewers.md`: what the three kinds of reviewer share, the model they run on among it.
  `docs/reference/checks.md`: the checks and what each verifies.
  `docs/extend/add-a-check.md`: adding a check of one's own.
  `docs/about/the-documentation.md`: the documentation run, which files what it cannot place as a check's report.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no report template; no Lens text; no finding of the forge project; no overlap check of ID reservations, which is not built; no check run as a program, which is a trial run by no command.
- made: derived
- evidence: the contract gives subject, way of working and output; the check skill that the command files the report only when it has findings and launches a check on the model its file names; the save and the release skill which checks each runs; the positions the reasons. Where no input gives a reason, the page says the reason is not recorded.
- state: regenerate

### docs/about/renders-and-recipes.md
- title: Renders and recipes
- line: Why is an output generated from a recipe and never edited by hand?
- kind: explanation
- reader: user, extender, evaluator
- says: A render is an audience-specific output generated from the chain, never a source of truth; what is iterated is its recipe; never edited by hand. The boundary between chain and render is authorship. Every render opens with provenance and is stale when a cited version differs; regenerated only on the principal's word or by a release, because regeneration is stochastic. A recipe is a tool, not a record of thinking: it carries a version and no status, stays 0.x unless the principal names an integer, and that integer is his own mark and not an approval, since a recipe is received by nobody. A recipe may declare several languages, the first primary and the rest translated from it in the same run, one render per language, because a second generation would choose the quotes and the cut again differently. Everything the forge produces is Markdown, a picture in the format its recipe names: mermaid inside the Markdown, or a `png` that the renderer draws itself in the render's run beside a render carrying the provenance and a link to it. An output is made in two steps divided by cost: the plain file with the render through pandoc, or through the screenplay script, and the designed file by `/publish` through a model, whose provenance stands in a companion beside it; a screenplay and a picture have no designed step. The forge owns in `renders/` and `published/` only the files its recipes name; any other file there is the principal's own, made by hand from the forge's files (a copy under a new name that he edits, a PDF saved from Word or PowerPoint, an HTML of a diagram), kept in git beside them with no companion, no row and no check, never read, overwritten or raised by the forge; what is to change in a forge's file is copied first. Every project's README and release notes are renders; recipes may be composed by genre; a recipe's `output:` may send a root render out of the project, as the forge's own project sends the engine's README, release notes and CONTRIBUTING into the engine root. A page of the documentation and a work product are not renders. One worked example: a generic recipe's shape.
- inputs:
  CLAUDE.md#Document chain
  templates/recipe.md
  templates/recipe-readme.md#Instructions
  projects/forge/10-intent.md#POS.0710
  projects/forge/10-intent.md#POS.0720
  projects/forge/10-intent.md#POS.0730
  projects/forge/10-intent.md#POS.0590
  projects/forge/10-intent.md#POS.0770
  projects/forge/10-intent.md#POS.0810
  projects/forge/10-intent.md#POS.1000
  projects/forge/10-intent.md#POS.1520
  projects/forge/10-intent.md#POS.1550
  projects/forge/10-intent.md#POS.1910
  projects/forge/10-intent.md#POS.1920
  projects/forge/10-intent.md#POS.1980
  projects/forge/10-intent.md#REJ.0160
  projects/forge/10-intent.md#REJ.0240
  .claude/skills/publish/SKILL.md
- links:
  `docs/use/compose-a-recipe.md`: composing a recipe.
  `docs/use/render-an-output.md`: generating a render.
  `docs/use/publish-a-designed-file.md`: the designed file.
  `docs/about/the-screenplay-and-its-player.md`: the screenplay and its two formats.
  `docs/about/the-public-folders.md`: where a project's file is made public.
  `docs/about/the-work-product.md`: the output that is not a render.
  `docs/about/projects-and-the-engine.md`: the forge's own project, whose root renders land in the engine.
  `docs/reference/render-provenance.md`: the provenance block and the definition of stale.
  `docs/about/the-documentation.md`: the pages, generated without a recipe.
  `docs/about/the-security-policy-and-the-code-of-conduct.md`: the two fixed files of the root, which are no render either.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no recipe of the forge project quoted; no author line; no pitch content; no script options; not the readme skeleton's fixed closing sentence; no version on a branch in a provenance, which is not built; no project, file or decision named at which the principal's own files came up; nothing of POS.1980 beyond the root renders landing in the engine root by `output:`; no address of a repository; no picture of the forge project named and no library the renderer draws with.
- made: derived
- evidence: CLAUDE.md, Document chain (Renders) gives the mechanism, the two steps of an output with their commands, the plain and the published file tracked in git and the boundary of authorship; the recipe skeleton the sections, the `languages:` and `output:` lines with the leading slash for the engine root, and in its Format the formats, the `png` drawn in the render's run among them, with no published file; the readme skeleton's Instructions what a README carries; the positions the reasons, POS.0710 the recipe as a tool with a version and no status, its integer on the principal's word and why, POS.1520 that a work product is not a render, POS.1920 that the two fixed files of the root are none either, the publish skill what the published companion holds, POS.1550 the languages, POS.0590 that everything is Markdown, the picture's format as the recipe's choice and the two steps divided by cost, POS.1910 the principal's own files with the rule that the forge's file is copied first, POS.1980 the root renders of the forge's own project landing in the engine root; the two REJ what was rejected. Where no input gives a reason, the page says the reason is not recorded.
- state: keep

### docs/about/the-screenplay-and-its-player.md
- title: The screenplay and its player
- line: What is a teaching video of the forge made of, and why does one script make both of its formats?
- kind: explanation
- reader: user, extender, evaluator
- says: A concept page: a recipe of the genre `screenplay` renders a screenplay of a terminal conversation cut from session records: a title card that discloses the composition, a card of what the viewer will see, scenes with the real time of day, each with a caption of two parts (what happens now, why the forge does it this way) and a fenced block of what the terminal shows, and an end card; the caption is the teaching, the terminal the evidence. Its inputs are session records registered as sources and the brief of the videos; a recipe may render in several languages, the translations cut scene for scene from the primary. Its Format names one of two formats: `video`, an MP4 painted frame by frame as a simulated terminal, or `html-player`, the timed events for the player page of the engine; both made by one script, deterministic, no model in it, the plain file of `/render`, no designed step and no published file; the pace of reading and the look stand in the recipe's Format section and reach the script as arguments, never in the render, so that the render carries content only and the plain file would not carry the instructions as text. The player page is one fixed file of the engine, a single file with no dependency beyond the browser: a sidebar of the videos by title, grouped by the section of the course each file names, the simulated terminal with its caption band and cards, play and pause, speed, the scenes as chapters, the language where a video has siblings, three font sizes; it is written anew from its skeleton by the script, never by hand and never by a model. A player file may go out to the engine's public folder, said in one sentence with a link. The choices and their price as the solution design records them. One worked example: a generic scene of a screenplay.
- inputs:
  projects/forge/10-intent.md#POS.1530
  projects/forge/10-intent.md#POS.1540
  projects/forge/10-intent.md#POS.1550
  projects/forge/40-solution-design.md#SOL.0420
  projects/forge/40-solution-design.md#SOL.0650
  projects/forge/40-solution-design.md#SOL.0660
  .claude/skills/recipe/genres/screenplay.md
  templates/html-player.html
- links:
  `docs/use/make-a-video-from-a-recipe.md`: the job from the recipe to the played file.
  `docs/about/renders-and-recipes.md`: the render and its recipe, which a screenplay is one of.
  `docs/about/the-public-folders.md`: why the engine hosts what a project shows in public.
  `docs/reference/scripts.md`: the script that makes both formats.
  `docs/reference/recipe-genres.md`: the genre's checklist in full.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no video, recipe or project of an instance named; no course address; no name of a person; no section name or order of the forge's own course; nothing of the page's styles or code; no research or trial of a project named.
- made: derived
- evidence: POS.1530 gives the screenplay and its two formats; POS.1540 that a recipe may send its player file into the engine's folder of videos and that one page plays the files and is kept current by the forge, the rest of it being the public folders' page; POS.1550 the languages; SOL.0420 why the Format section is never copied into the render; SOL.0650 the one script that makes both formats, with its choices and their price; SOL.0660 what the page does, its grouping, that the script writes it anew from its skeleton and renews its list, and that the documentation leaves the folder alone; the genre file the product and the inputs; the skeleton's head comment that the page is written from it by the script and never edited.
- state: keep

### docs/about/the-public-folders.md
- title: The public folders of the engine
- line: Why does the engine host what a project shows in public, and what may go out?
- kind: explanation
- reader: user, extender, evaluator
- says: A concept page. What it is: a project may send a file of its own into the engine's repository by an `output:` path, a recipe its player file into `docs/videos/`, a work specification its file into `docs/articles/`. The engine, public on GitHub and served by GitHub Pages from `docs/`, is the one public place of an instance, while the project that made the file stays where its sources require. How it works: the engine carries the file only; its recipe or its specification, its render, its provenance and its history stay in the project, and whoever has the project makes it again. What goes out is chosen in the recipe or in the specification, file by file; an article is copied as it lies and scanned for instance facts; the principal reads the file before the engine is saved, which is the clearing of a public version, one step. A video kept for the company names no `output:` and stays in the project. Both folders are flat and not the documentation's: its run and its checks generate and verify the documentation around them and leave them alone. The videos stand in the order of their names, and one page of the folder plays them, kept current by the forge and never by hand. An article is listed in the documentation's index with its title and its opening paragraph, so that the manual `/man` finds it for a question on why the forge works as it does and reads its headings first, then the part that answers. Video files never enter the tree: they go out as assets of a release. GitHub Pages is switched on by the principal once, by hand. Why: each, as the positions and the design give it; why the article is kept as it lies rather than retold on a generated page; why the articles have a folder of their own beside the videos. One worked example: a generic file going out by one `output:` line.
- inputs:
  projects/forge/10-intent.md#POS.1540
  projects/forge/40-solution-design.md#SOL.0660
  projects/forge/40-solution-design.md#SOL.1040
  .claude/skills/work/SKILL.md
  .claude/skills/man/SKILL.md
- links:
  `docs/about/the-screenplay-and-its-player.md`: what a teaching video is made of and how its page plays it.
  `docs/about/the-work-product.md`: the work product, whose file an article is.
  `docs/about/the-documentation.md`: the documentation, which the two folders are not.
  `docs/use/make-a-video-from-a-recipe.md`: sending a player file out.
  `docs/use/work-a-work-product.md`: sending an article out.
  `docs/use/look-up-a-command.md`: the manual, which may answer from an article.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no article, video, recipe or project of an instance named; no address; no section or order of a course; no name of a person; no date; no thread number; nothing of the work and the man skill beyond the copy, the scan and how an article is read; nothing of the player's features, which are the screenplay page's; no reason invented for the video files staying out of the tree or for the folders being flat, which no input records.
- made: derived
- evidence: POS.1540 gives what may go out and where, what the engine carries, the clearing, the two folders as foreign to the documentation, the listing of an article and the switching on of Pages; SOL.1040 the folder of articles, the copy, the scan, the index's section and the two choices; SOL.0660 the folder of videos and its page; the work skill the copy, the scan and the principal's reading; the man skill how an article is read.
- state: keep

### docs/about/the-documentation.md
- title: The documentation
- line: What is the documentation, who reads it, and why is it generated rather than written?
- kind: explanation
- reader: user, extender, evaluator
- says: The documentation of a project is a set of pages of one topic each in `docs/`, with an index that names each reader's path. Three readers in order of weight. Five sections by the reader's journey, filled only where the project has material; each page of one kind (how-to, explanation, reference), the kind saying what content belongs on it; one rule has one home page; every page is reached from another page. Generated and never composed by hand: a page mirrors the files that own its topic or is derived from named evidence; the map lies beside the owning project's ledger, carries only its target and owner in its header, and is never shown to the reader; the previous map is taken from git, since the map's header carries no field that changes with a run. Two agents make it under one contract, a planner and a writer per page, the writer seeing its own entry and inputs alone, the paths of the page's links computed by the state script and handed to it ready to copy; for the engine the planner reads the core, the reference files read on demand, the skills, the agents, the settings, the templates, the scripts' headers and the owning project's briefs, intent, threads, design, decisions and recipes, which is why the engine's documentation is made where the forge's own project is cloned beside the engine and the paths `projects/forge/...` the pages cite are the paths of that clone; for a project its briefs, intent, threads, the layers below the intent, its ledger, its indexes and its recipes and whatever they point to, and nothing a project would set for itself; the pages are written in the project's language, as its artefacts are, the README staying English. A run regenerates only pages whose inputs changed, an input hashed as the named part of a file, the rule the pages are made by hashed with them, its whitespace normalised so that a re-wrap of the rule regenerates nothing; a run is made on `main` only, since the pages are taken as `ours` at a merge and that turns round in the rebase of a save; a release by hand reports the index's age and offers the command, with `--auto` it asks once before anything runs. A page is never mended by hand, because the next run writes it again from its owners and the mend is gone; only a mend in the file that owns the matter survives. What a run cannot place, a fact with no owner, a matter the map and an owner disagree on, a reason a page wants and no file records, is a finding of the run, filed in `reviews/` as a check's report and settled as a check's findings are, since the documentation finds what no other check does. The index is also what the manual `/man` reads to answer a need said in free words, since every page carries the one question it answers. The two public folders under `docs/`, the videos and the articles, are not the documentation's, left alone by the planner, the state and the check, the index listing the articles alone (one sentence, link). Why: the README was the whole documentation and poor as one; why not a recipe per page, a site, a hand-kept philosophy. The diagram: one documentation run. One worked example: a generic entry of the map.
- inputs:
  CLAUDE.md#Document chain
  .claude/skills/document/SKILL.md
  .claude/skills/docs-contract/SKILL.md
  .claude/agents/docs-planner.md
  .claude/agents/docs-writer.md
  templates/docs-map.md
  .claude/skills/man/SKILL.md
  scripts/docs-state.py
  projects/forge/10-intent.md#POS.1450
  projects/forge/10-intent.md#POS.0930
  projects/forge/10-intent.md#POS.1540
  projects/forge/10-intent.md#POS.1690
  projects/forge/10-intent.md#POS.1710
  projects/forge/10-intent.md#POS.1980
  projects/forge/10-intent.md#REJ.0240
  projects/forge/10-intent.md#REJ.0250
  projects/forge/10-intent.md#REJ.0260
  projects/forge/10-intent.md#REJ.0500
  projects/forge/40-solution-design.md#SOL.0460
  projects/forge/40-solution-design.md#SOL.0700
- links:
  `docs/use/generate-the-documentation.md`: running `/document`.
  `docs/extend/change-a-documentation-page.md`: changing a page through its owners.
  `docs/reference/documentation-map.md`: the map's entry and the page's front-matter, field by field.
  `docs/about/renders-and-recipes.md`: the renders, which the pages are not.
  `docs/about/the-check.md`: the check, whose report shape and settling the documentation run borrows.
  `docs/about/the-public-folders.md`: the two folders under `docs/` that the documentation leaves alone.
  `docs/about/projects-and-the-engine.md`: the forge's own project, cloned beside the engine by whoever develops it.
  `docs/about/languages.md`: which language each kind of document carries, the pages among them.
  `docs/use/look-up-a-command.md`: the manual that reads the index to answer a question.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no count of pages or date of a run; no model name; no entry of the engine's map quoted; no name of a project other than `forge`; nothing of the contract as an instruction to Claude; no list of pages the design says are to be regenerated after a release; no finding of the forge project; nothing of REJ.0500 beyond what a project's planner reads; nothing of POS.1980 beyond the paths the pages cite being those of the clone beside the engine; no address of a repository; no thread number; no reason invented for the order of the three readers or for the run asking nothing, which no input records.
- made: derived
- evidence: CLAUDE.md, Document chain (Documentation) gives what the documentation is and where the map lies; the `/document` skill the one run, the main-only rule, the previous map from git and the filing of what the run cannot place as a check's report; the contract what the two agents share, the kinds of a page and the language of the pages; the planner the readers, the outline, what it reads for the engine, the files of `.claude/reference/` among it, and for a project, and the two public folders left alone; REJ.0500 that what a project wants documented beyond what the planner reads is not a setting of its own; the writer the page's shape; the map's skeleton its header; the `/man` skill that a question is answered from the index, every page carrying the question it answers; the state script's header that an input is hashed as the named part of a file and that the generator is hashed with its whitespace normalised, and why; POS.1450 the position with its reason, the readers, the sections, the kinds, the pages in the project's language, why a page is never mended by hand and the report of the run; SOL.0460 how a run is built, what a release does by hand and with `--auto`, the choices and the parts of a run the diagram draws; POS.0930 the faster model for a mirrored page; POS.1540 that the two public folders are kept apart and that an article is listed in the index; POS.1690 and POS.1710 why the run is on `main` only; POS.1980 that the paths `projects/forge/...` the documentation cites are the paths of the clone beside the engine; SOL.0700 why the previous map comes from git; the three REJ what was rejected. Where no input gives a reason, the page says the reason is not recorded.
- state: regenerate

### docs/about/sources-and-research.md
- title: Sources and research
- line: Why are sources immutable, why is registration not intake, and what is a research for?
- kind: explanation
- reader: user, evaluator
- says: External inputs live in `sources/`, immutable once registered, one form each: text or a functional binary, never both by default, because the repository carries what the forge works with and a binary nobody reads is weight without use; a page behind a web address is taken the same way, one page on the principal's word, its extract cut to the page's own content, because what a site puts around an article is not the source and may carry personal matter of people the article does not concern; a related set is a bundle. Registration is not intake: what a source is for is the principal's word, asked before its index entry is written so that the entry carries it from its birth, its Role in the index; source content enters the intent only by his explicit act with provenance, so that what someone said is never silently promoted to his position. Research is a durable answer to one question: a single note, or, for several questions, a bundle with the plan and the synthesis at its head and one note per question per engine; immutable; that it is planned before it is searched is said in one sentence with a link. What a visitor wrote on GitHub may be registered as a source of a growing bundle, said in one clause with a link. A source and a research note are immutable because they record a moment, a state of the world the forge did not make and has no business editing; a newer state is a new file, a research run again, a document that arrives in a new version a further file of a bundle of one origin, whose index says which is the newest, so that every citation of the intent keeps pointing at the text it was made from. Every `sources/` and `research/` directory carries an index that tracks nothing and is an automatic input of no command; a source's date, origin and form are fields of its entry. Why personal matter stops an ingest before the store. One worked example: a generic index entry.
- inputs:
  CLAUDE.md#Document chain
  CLAUDE.md#Document kinds
  templates/index.md
  templates/index-bundle.md
  projects/forge/10-intent.md#POS.0050
  projects/forge/10-intent.md#POS.0180
  projects/forge/10-intent.md#POS.0840
  projects/forge/10-intent.md#POS.1040
  projects/forge/10-intent.md#POS.2060
- links:
  `docs/use/take-up-what-a-visitor-wrote.md`: how an issue or a discussion becomes a source.
  `docs/use/register-a-source.md`: the ingest procedure.
  `docs/use/research-a-topic.md`: the research procedure.
  `docs/about/the-research.md`: how a research is planned before it is searched and kept honest.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no source of the forge project; no index entry reproduced; no merge driver of the index, which is not built; nothing of the research's course beyond the one sentence and the link; no run record of the forge project named, and none of its step letters; no date the position carries.
- made: derived
- evidence: CLAUDE.md, Document chain gives the rules of sources and indexes; Document kinds the research row with the bundle; the skeletons the fields; the positions the reasons, POS.1040 the one form of a source and its reason, the web page taken the same way and why its extract is cut, why a source and a research note are immutable and why personal matter stops the command before the store. Where no input gives a reason, the page says the reason is not recorded.
- state: regenerate

### docs/about/the-research.md
- title: How a research is made
- line: Why is a research planned before it is searched, and how is what it found kept honest?
- kind: explanation
- reader: user, extender, evaluator
- says: A concept page. What it is: a research grounds the principal's artefacts in what the world has already solved, so that he does not reinvent it; its quality is made by its plan, not by the searching. How it works: the plan comes first and is confirmed in a walkthrough before anything is searched or costs anything: the purpose, the perspectives each with its cards or none, the assumptions with a premortem marked as Claude's, what is left out on purpose, and the cards, each one question answered by one kind of evidence from one kind of source, with why it matters, where to look, a disconfirming query and a stop rule; a card that needs two kinds is two cards, a card with nothing under why it matters is cut. Two depths: deep, a bundle with one note per card per engine and a synthesis; quick, one card filed as one note, still shown before the search. Every card is searched by an agent that sees a packet made from the forge's own definition and nothing of the conversation, the agent's brief the same in every packet: start wide, open a page or do not cite it, go upstream to the first publisher, exclude sources by kind, name conflicts and what was not found, never fabricate. Before a note is filed it is read against its shape, scanned for instance facts and every URL it cites opened by a script; a dead page or an identifier that names another paper sends it back once, an unanswered page is unverifiable and never a failure. The synthesis is Claude's from the notes alone: completeness card by card, the answers side by side, the unexpected gathered before any judgement, what was not found, Claude's own view last and apart. A second round only for gaps the notes name, never a third. Why: each, as the positions give it; why no recursive deep-dive to a fixed depth, no fact verified by a count of agreeing sources, no saturation as a percentage. The research on a second model family is said in one sentence with a link. One worked example: a generic card.
- inputs:
  projects/forge/10-intent.md#POS.0050
  projects/forge/10-intent.md#POS.1860
  projects/forge/10-intent.md#POS.1890
  projects/forge/10-intent.md#POS.1370
  projects/forge/10-intent.md#REJ.0450
  projects/forge/10-intent.md#REJ.0460
  projects/forge/10-intent.md#REJ.0470
  projects/forge/40-solution-design.md#SOL.0860
  projects/forge/40-solution-design.md#SOL.0880
  .claude/skills/research/SKILL.md
  templates/research-plan.md
- links:
  `docs/use/research-a-topic.md`: running `/research`.
  `docs/about/another-model-family.md`: the second engine, how it is reached and how its independence is measured.
  `docs/about/sources-and-research.md`: research as a resource of the project.
  `docs/reference/research-bundle.md`: the shape of a note, a bundle and its plan.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no agent's brief copied as an instruction to an agent; no topic, bundle or note of the forge project; no date, trial or count of notes the positions or the design cite; no brief named; no subagent type; no model name; nothing of the second engine beyond the sentence and the link; nothing of SOL.0880 beyond how a cited URL is opened and judged before a note is filed.
- made: derived
- evidence: POS.0050 gives the purpose; POS.1860 the plan before the search, the cards, the two depths, the packet, the synthesis and the second round, with the reason; POS.1890 that a note is checked before it is filed and why; SOL.0880 how the script opens every URL a note cites and what a dead page, a mismatched identifier and an unanswered page mean; POS.1370 Claude's own view apart; the three REJ what was rejected and why; SOL.0860 the choice of the plan as the unit of consent; the research skill the course and the agent's brief in the operating layer's wording; the plan skeleton the sections of a plan and a card. Where the skill and the positions differ, the skill's wording and the position's reason stand. Where no input gives a reason, the page says the reason is not recorded.
- state: keep

### docs/about/another-model-family.md
- title: Another model family
- line: Why does the forge reach a model of another family, how is it reached, and how is its answer kept independent?
- kind: explanation
- reader: user, extender, evaluator
- says: A concept page. What it is: the author, the critic and the challengers share one model family, so what that family cannot see none of them finds; a model of another family is a calibration point outside. How it is reached: one script runs one packet on an engine of its table, one row per engine, over that engine's own command-line tool; the login is the user's, made once in the engine's own tool, how the tool is installed and signed in being the tool's own documentation's, the forge asking only that it is on PATH and carrying no key, no account and no configuration; the forge names engines and tiers, never models or versions, so that a name always means the newest of its kind and nothing in the forge changes when a new version arrives. The engine works in a packet folder under the engine's working folder `tmp/`, never at the forge's root, whose hooks and instance file it must not see; because the place alone locks nothing, the script gives the engine a profile of its own for the run, which denies the forge's tree and the shell and allows the web, the user's own settings untouched and the profile kept in the run folder as its record. Every tool call is allowed and the engine's sandbox contains it, since a run that cannot ask returns nothing; read-only is verified by comparing the folder before and after, and a run that changed anything is refused. The answer comes back as a note with the engine, the model word, the usage and the run in its front-matter, and the command files it. Where it is used today: a deep research may take a second engine by name; it reads the draft plan and answers every card in full on the same packet, so that two whole answers lie side by side; agreement is consistency, never validation, and difference is spelled out. Independence is measured, never assumed: the first engine's notes are held out of reach until the second's note of the card has returned, and the URLs and the sentences the two notes share are counted before filing; a note written from the other's goes back once or is said to be no second voice. An engine's quota is spent one or two runs at a time. The reviewers on this link are intended and not built. Why: each, as the positions give it; why both engines do the whole work rather than a split of roles; why no skill on the other engine's side; why a command-line tool and not a library or a server. One worked example: one generic card answered by two engines and the measure of their independence.
- inputs:
  projects/forge/10-intent.md#POS.0790
  projects/forge/10-intent.md#POS.0800
  projects/forge/10-intent.md#POS.1870
  projects/forge/10-intent.md#POS.1880
  projects/forge/10-intent.md#REJ.0440
  projects/forge/10-intent.md#REJ.0480
  projects/forge/10-intent.md#REJ.0490
  projects/forge/40-solution-design.md#SOL.0860
  projects/forge/40-solution-design.md#SOL.0870
  projects/forge/40-solution-design.md#SOL.0880
  scripts/forge-engine.py
  scripts/forge-cite.py
- links:
  `docs/about/the-research.md`: the research, the first job on this link.
  `docs/about/isolated-reviewers.md`: the reviewers of one family and why their agreement is not validation.
  `docs/use/research-a-topic.md`: a research with `--engine`.
  `docs/extend/add-an-engine.md`: adding an engine as one row of the table.
  `docs/reference/scripts.md`: the engine script and the citation script, their options.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no vendor, product or model family named beyond the table's row `antigravity` and its tool `agy`; no date, probe, trial, count of notes or research of the forge project; no path of the user's settings file or of the profile beyond "in the run folder"; no thread or challenge number; no consultation or spool; no reviewer on the link presented as built; no flags beyond naming that every tool call is allowed and the sandbox is on.
- made: derived
- evidence: POS.0790 gives isolation not independence and the calibration outside; POS.0800 the reviewers intended on the link and not built; POS.1870 the second engine on one plan, the side-by-side answers, independence measured and never assumed, the unusable engine and the quota; POS.1880 the one link over the engine's own command-line tool, the login and the installation as the tool's own documentation's, no key and no configuration, that the engine never works in the forge's root and is denied what it may read and do for the run, the verified read-only, the returned note, and that the forge names engines and tiers and never versions, with the reason; the three REJ what was rejected; SOL.0870 the one script with its table, the packet folder, the profile's allow and deny and its price; SOL.0860 and SOL.0880 the notes held until the second engine's note has returned and the counts of independence; the two scripts' headers what each does in the operating layer's wording. Where a header and a position differ, the header's wording and the position's reason stand.
- state: regenerate

### docs/about/projects-and-the-engine.md
- title: Projects and the engine
- line: Why is every project a repository of its own that the engine does not know, the forge's own project among them?
- kind: explanation
- reader: user, extender, evaluator
- says: The engine is one public repository: the core and nothing else, `CLAUDE.md`, `.claude/`, `scripts/`, `templates/`, `docs/`, `tests/`, `tmp/` and the root files; every project is a repository of its own under a gitignored `projects/`, with any remote and visibility, or none, the directory's own README the one file of it the engine keeps so that a clone has the directory and a line on what belongs in it. A project is under git when git names its directory as the top of a repository, the one question the scripts ask; a project whose top lies elsewhere, or that has none, is a project outside git: the forge writes its files and runs no git on it, the repository above it asked nothing, and it comes in by hand, a copy or a link into `projects/`. Why: the engine and the forge's own project hold nothing sensitive and are public, while users keep their projects wherever they choose and answer for what those contain. A project has a project file, written once at its creation, that declares its slug, its kind (thought or library) and the language of its artefacts; a library is shared material cited by path as a dependency taken knowingly. The forge's own project, `projects/forge`, the thinking behind the engine, is one project among the others: a repository of its own beside the engine, public under the same account and named `forge` so that `/import-project` brings it into `projects/forge` without a rename; a user clones the engine alone and nothing he runs reads it; whoever develops the engine, the author on any machine and a contributor, clones it beside the engine, since the author's commands read it (`/check engine`, `/document`, `/release forge`, `/new-artefact` and the renders of the README, the release notes and CONTRIBUTING), and the paths `projects/forge/...` the documentation cites are the paths of that clone; what stays special is in its recipes, whose root renders land in the engine root by their `output:`, so that a release of the engine lands in two commits; in the commands of git (`/save`, `/pull`, the branch script, `/release`) `forge` names the whole, the engine and that project beside it, each its own commit, a tag of a release on both under one name so that one release is one tag in both repositories, while in the commands over documents `forge` is the project; its own README on GitHub is a render of a recipe of its own; why a repository of its own was chosen over a filtered branch of the engine for users. Instance facts live in `CLAUDE.local.md`; the forge's behaviour lives in the engine, never in the assistant's memory. A project records no engine version, said in one sentence with a link. The engine is the one public place of an instance: what a project shows in public goes out as a file into the engine, said in one sentence with a link. The shapes rejected. The diagram: the engine root, the forge's own project beside it and the other project repositories under `projects/`. One worked example, generic.
- inputs:
  CLAUDE.md#Repository layout
  .claude/reference/repository-layout.md
  .claude/reference/project-layout.md
  CLAUDE.md#The system's own project
  projects/README.md
  templates/project.md
  projects/forge/10-intent.md#POS.0550
  projects/forge/10-intent.md#POS.0760
  projects/forge/10-intent.md#POS.0940
  projects/forge/10-intent.md#POS.0950
  projects/forge/10-intent.md#POS.0960
  projects/forge/10-intent.md#POS.1590
  projects/forge/10-intent.md#POS.0970
  projects/forge/10-intent.md#POS.1020
  projects/forge/10-intent.md#POS.1030
  projects/forge/10-intent.md#POS.1540
  projects/forge/10-intent.md#POS.1980
  projects/forge/10-intent.md#REJ.0140
  projects/forge/10-intent.md#REJ.0150
  projects/forge/40-solution-design.md#SOL.0500
  projects/forge/40-solution-design.md#SOL.0510
  projects/forge/40-solution-design.md#SOL.0930
- links:
  `docs/use/share-material-through-a-library.md`: using a library.
  `docs/use/bring-in-an-existing-project.md`: cloning a project, the forge's own among them, into `projects/`.
  `docs/about/upgrades-and-migration.md`: why a project records no engine version and how it follows the engine.
  `docs/about/the-public-folders.md`: the public files a project sends into the engine.
  `docs/about/renders-and-recipes.md`: the renders, the root renders of the forge's own project among them.
  `docs/extend/how-a-change-is-made.md`: how a contributor works with the engine and the forge's own project side by side.
  `docs/reference/repository-layout.md`: the layout, file by file.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no host, company or project name other than `forge`; no repository address, the forge's own project's included; no history of the split or of the cut as a story, no branch name, no rehearsal, no date; no issue, challenge, research or thread the positions and the design cite; no fixture project; no second working tree of the engine, which is not built; no reason invented for git being asked rather than a `.git` directory looked for, which no input records; nothing of SOL.0510 and SOL.0930 beyond how a repository of its own is recognised, what `forge` names in the commands of git, the two commits of a release and the choice against a filtered branch; no content of the `.mailmap`.
- made: derived
- evidence: CLAUDE.md, Repository layout gives the entries of the root that carry a rule, `projects/` gitignored but for its README among them; the layout of a project and of a library is `.claude/reference/project-layout.md`; the layout of the engine's root the files of the root; CLAUDE.md, The system's own project the forge's own project as a repository beside the engine and the two commits of a release; `projects/README.md` the one line a clone has on what belongs in the directory and that the forge's own project is brought in with `/import-project`; POS.0550 what a project outside git is and how it comes in, with its reason; SOL.0510 that git is asked whether a directory is the top of a repository and never a `.git` looked for, and the labels of the two repositories under the word `forge`; the project file skeleton its fields; the positions the reasons, POS.1590 why the project file exists, POS.1540 the engine as the public place in one sentence, POS.0760 the three parts of the split, POS.1980 the forge's own project as a repository of its own, who clones it and why, the root renders and the two commits, `forge` in the commands of git and over documents; the two REJ what was rejected; SOL.0500 the gitignore pattern with the one re-included file and the parts the diagram draws; SOL.0930 the project's own README as a render of its own recipe and the choice of a repository of its own against a filtered branch, with the reason. Where no input gives a reason, the page says the reason is not recorded.
- state: regenerate

### docs/about/persistence-in-git.md
- title: Persistence in git
- line: Why are the scripts the only door to a write of git, and why two doors, two speeds?
- kind: explanation
- reader: user, extender, evaluator
- says: The scripts in `scripts/` are the door to a write of git; reading git directly is open, since reading changes nothing. The line between the two is held for Claude by a hook of the harness (glossed once on the page, in the words the inputs carry: Claude Code, the agent the forge runs in, whose hooks and permission rules the engine's settings configure): it allows a reading command, denies every write and names the script to use instead, and puts the few commands that finish the step of a conflict to the principal, which run on his yes; the other shell tool is closed to git whole, so that there is one door; the rule binds the forge, not the principal's own shell. A commit carries the message the principal confirmed and no attribution line; what its subject and its body hold is said in one sentence with a link. Two doors, two speeds: `/save` with the light check, on any branch; `/release` from `main` only with its checks, for the engine the tests first, the documentation offered, the README and release notes, the release message and the major's tag, its closing save without a second light check. In the commands of git the word `forge` names the whole, the engine and the forge's own project cloned beside it, each its own commit (one sentence, link). `/pull` is the door inward: the forge looks at the remote and says the state of the branch against it (up to date, behind, ahead, diverged, no upstream, unreachable, no origin), a state only of an origin it has just seen, because an origin not seen and read as up to date is a map of the wrong state; what it says beside that of GitHub is one sentence with a link; it pulls only a clean repository that is behind, and never merges on its own. After a push a save says how what GitHub ran ended (one clause, the same link). `main` is the released line, branches voluntary, merging git's, made by the integrator on his own clone outside the forge's scripts. Every file has a way of merging, said in one sentence with a link; the files made for a reader are made only on `main` and taken as `ours` at a merge, so whatever makes a derived file or migrates a project (`/release`, `/publish`, `/document`, `/migrate`) runs on `main` only and refuses a repository behind or diverged, since the rebase of a save turns `ours` round and would let an older file win; one whose origin could not be reached is refused too, but for `/publish`, which goes on only on the principal's word, each with its reason. `ours` is a merge driver not built into git: `/setup` registers it once per machine with the git settings it needs, and the status script says when the registration is missing, since an unregistered clone silently falls back to a conflict. The ledger is not in git at all. The commit identity is git's, resolved per host, with a guard. Immutability is a process rule. The scripts are Python, `python` on PATH their one prerequisite, written to run unchanged on Linux and macOS: the engine's tests run in CI on Linux and Windows at every push, the conversions are tested for their failure without the tool alone, the per-prompt hook stays a writing rule until a run says otherwise, and nothing has run on macOS, where the whole set is the writing rule alone; the tests themselves are said in one sentence with a link. One worked example, generic.
- inputs:
  CLAUDE.md#Persistence (git)
  CLAUDE.md#What this workspace is
  .claude/settings.json
  scripts/hook-git.py
  projects/forge/10-intent.md#POS.0550
  projects/forge/10-intent.md#POS.0830
  projects/forge/10-intent.md#POS.0950
  projects/forge/10-intent.md#POS.1100
  projects/forge/10-intent.md#POS.1200
  projects/forge/10-intent.md#POS.1490
  projects/forge/10-intent.md#POS.1560
  projects/forge/10-intent.md#POS.1600
  projects/forge/10-intent.md#POS.1710
  projects/forge/10-intent.md#POS.1740
  projects/forge/10-intent.md#POS.1970
  projects/forge/10-intent.md#POS.1980
  projects/forge/10-intent.md#POS.2070
  projects/forge/40-solution-design.md#SOL.0520
  projects/forge/40-solution-design.md#SOL.0530
  projects/forge/40-solution-design.md#SOL.0740
  projects/forge/10-intent.md#REJ.0160
  projects/forge/10-intent.md#REJ.0170
- links:
  `docs/use/save-your-work.md`: the save.
  `docs/use/release-a-version.md`: the release.
  `docs/use/pull-from-the-remote.md`: the pull.
  `docs/use/work-on-a-branch.md`: branches.
  `docs/use/settle-a-conflict.md`: the step of a conflict, the one place Claude's git asks the principal.
  `docs/about/working-together.md`: the three ways of merging and what the forge promises two people on one project.
  `docs/about/the-ledger.md`: why the ledger is made at read time and kept out of git.
  `docs/about/the-commit-message.md`: what the subject and the body of a commit hold, and why.
  `docs/about/what-the-forge-reads-on-github.md`: what waits on GitHub and how what it ran ended, read and said.
  `docs/about/projects-and-the-engine.md`: why `forge` names the engine and the forge's own project beside it.
  `docs/about/the-tests.md`: the tests that make the portability rule a run.
  `docs/reference/scripts.md`: the scripts themselves.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no host, identity example or incident story; no git command but the finishing commands named in passing; the other shell named as "the other shell tool", no product name; no list of the hook's verbs and flags; no date of a decision or a test; no issue, pull request, discussion or user the intent cites; no claim of a run on macOS; no `/merge`, worktree, merge driver of the forge's own for record files, landing of branch records or blocks of IDs, which the forge does not have; no project named at whose merges a reason was found; no count of tests; nothing of POS.1980 beyond what `forge` names in the commands of git; no reason invented for the commit carrying no attribution line, which no input records.
- made: derived
- evidence: CLAUDE.md, Persistence gives the door, the hook that denies every write, names the script and puts the finishing commands of a conflict to the principal, the conflict left standing, the integrator's merge with git itself outside the scripts, the main-only rule of whatever makes a derived file or migrates a project and, in Portability, the tests in CI and what of the rest is a writing rule; the settings and the hook's header the two shells and the hook's three answers; SOL.0520 the wall, why it is a hook and not deny rules, and the commit with no trailer; SOL.0740 the registration of the driver `ours` and what the status script says without it; SOL.0530 the order of a release with the tests first and its save without a second light check; POS.1710 why derived files are made on main and the refusals; POS.1200 that the door is a wall of the harness and that the rule binds the forge and not the principal; POS.0830 the portability rule, the runs in CI on Linux and Windows and that nothing has run on macOS; POS.1100 the two doors; POS.1600 the ledger out of git with its reason; POS.1970 and POS.2070 what is said of GitHub beside the state and after a push, in one sentence each; POS.1490 the states against the origin and why a state is said only of an origin just seen; POS.1560 the three ways of merging, in one sentence; POS.1740 that a migration refuses as well; POS.1980 the two commits under the word `forge`; the other positions the reasons; the two REJ what was rejected. The gloss of the harness is the writer's join of CLAUDE.md, What this workspace is, which names Claude Code as what the forge runs in and the hooks among its mechanisms, with the settings that configure the hooks and the permission rules and the positions that say what the harness enforces; no file says it in one sentence. Where no input gives a reason, the page says the reason is not recorded.
- state: regenerate

### docs/about/working-together.md
- title: Working together on one project
- line: What does the forge promise when two people, or two branches, work on one project, and how does each kind of file merge?
- kind: explanation
- reader: user, extender, evaluator
- says: A concept page. What it is: every file of a project has one of three ways of merging, and the forge tells git which through the project's `.gitattributes`. Text: the artefacts, the recipes, the work specifications, the threads, the project file, and the record files (the histories, the decisions, the resource indexes, the documentation map), merged by git, what git leaves in conflict settled by a person. Derived: the ledger, never in git and made at read time; the documents for a reader (the renders, the README, the release notes, CONTRIBUTING, the documentation, the state render, the published companions), made only on `main`, taken as `ours` at a merge and made again, the published files binary; the three root files anchored with a leading slash in the attributes, since a bare name matches at every depth and, where the file system ignores case, in every case. Immutable and unique: reviews, challenges, research, sources and closed threads, which never conflict, a report's name unique across branches. What the forge promises: one person on one project saves and pulls; with two people or two branches, derived state never conflicts, a conflict in a record file is two tails appended after one last line and settled by keeping both, a conflict in an artefact is the same item or sentence changed on both sides and settled by a person with Claude's help in the step of a conflict; IDs stay one sequence and a number taken twice is settled after the merge; a version given twice is found by git as a conflict of the two history tails, the header's version line merging silently when both sides wrote the same number, and is settled in the same step. How it works with several people: one integrator and contributors; a contributor works on a branch and saves it; the integrator, typically the principal, merges it, on the server where the merge request has no conflict, on his own clone with git itself, outside the forge's scripts, through the step of a conflict where it has, since the server merges with no attribute of the forge's; the save rebases one's own commits onto the remote only where both sides moved on, so that the integrator's merge of a branch and a contributor's merge of the upstream keep their merge commit and nothing of the other side is replayed. Two windows of one person on one project are not solved: the person arranges it through git, a branch or a second clone. Why: the ledger and the record files are the files present on both sides of a merge, and the ledger made at read time and the threads as files take most of it away; two people on one project are the exception and the exception is handled with git; why no merge driver of the forge's own for the record files, no union merge and no merge command of the forge. One worked example: a generic contributor's branch merged by the integrator.
- inputs:
  CLAUDE.md#Persistence (git)
  templates/gitattributes
  projects/forge/10-intent.md#POS.1560
  projects/forge/10-intent.md#POS.1690
  projects/forge/10-intent.md#POS.1700
  projects/forge/10-intent.md#POS.1750
  projects/forge/10-intent.md#POS.1770
  projects/forge/10-intent.md#POS.1790
  projects/forge/40-solution-design.md#SOL.0730
  projects/forge/40-solution-design.md#SOL.0780
  projects/forge/40-solution-design.md#SOL.0840
  projects/forge/10-intent.md#REJ.0280
  projects/forge/10-intent.md#REJ.0340
  projects/forge/10-intent.md#REJ.0350
- links:
  `docs/use/settle-a-conflict.md`: the step of a conflict, done.
  `docs/about/persistence-in-git.md`: the doors to git and why the files for a reader are made on `main` only.
  `docs/use/work-on-a-branch.md`: switching a repository to a branch.
  `docs/use/save-your-work.md`: the save, which pushes a merge made by hand as it stands.
  `docs/about/the-ledger.md`: why the ledger is made at read time.
  `docs/about/stable-ids.md`: how an item number taken twice is settled.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no project named but `forge`, no merge evidenced on a real project named; no fixture, test, plan row, brief version, decision, challenge, pull request, contributor or date the positions and the design cite; no account or hosting address; no GitHub issue or pull request of the forge project; nothing of the rejected mechanisms beyond the reasons they were let go; no attribute or driver that the attributes template does not carry; no claim that the ledger reports a version given twice; no git command the integrator types, which no file gives; no reason invented for the two windows being left to git, which no input records; no script, module or function name from the design items.
- made: derived
- evidence: POS.1560 gives the three ways and the reason; POS.1690 that every project carries the attributes and why; SOL.0730 the attributes themselves, which paths are taken as `ours` and which are binary, the engine's own list and why the three root files are anchored with a leading slash; SOL.0780 that the save rebases only where both sides moved on and pushes a branch merely ahead as it stands, with the reason; POS.1750 the promise, and that the server merges with no attribute of the forge's; POS.1770 the integrator and the contributors; POS.1790 how a number and a version taken twice are settled; SOL.0840 that git itself shows a version given twice as a conflict of the two history tails, the version line merging silently where the numbers are the same; POS.1700 the two windows; CLAUDE.md, Persistence the record files as text with two tails kept, the integrator's merge with git itself outside the scripts and the step of a conflict as the operating layer has them; the attributes template which paths carry `ours` and `binary`; REJ.0280, REJ.0340 and REJ.0350 what was let go and why. Where the operating layer and the intent differ, the operating layer's wording stands.
- state: regenerate

### docs/about/the-commit-message.md
- title: The commit message
- line: What do the subject and the body of a commit hold, and why is nothing else in the first line?
- kind: explanation
- reader: user, extender, evaluator
- says: A concept page. What it is: a commit message is a subject and, where the subject does not say all, a body. How it works: the subject says the one thing the commit does, one clause in the imperative, opening in lower case, with no full stop, short enough that a list of commits does not cut it, about 72 characters; the body follows a blank line, sentences wrapped at about 72 columns, a paragraph for each thing it says: what changed and why with the items and their versions, what was built and what the tests said, where the matter came from. No prefix names the repository, and no type or scope sorts the commit; the one fixed opening is the release's, `release <intent version>:`, by which the releases crossed are read off a pull, a library's carrying no version. `/save` and `/release` draft the message from the records of the histories and the principal confirms it word for word; with `forge` one message serves both commits; given none, the save script makes one of the same shape from the files. Nothing checks the shape, and a commit made before keeps its message. Why: each, as the positions give it: the first line had come to hold the whole round, so that every list of commits showed a cut sentence or a wall of text; the rule names the kind of content each part holds; why no type; why no check; why no prefix; why a message with a body reaches the script through a file. One worked example: a generic message, subject and body.
- inputs:
  projects/forge/10-intent.md#POS.2050
  projects/forge/10-intent.md#REJ.0570
  projects/forge/10-intent.md#REJ.0580
  projects/forge/40-solution-design.md#SOL.0990
  .claude/skills/save/SKILL.md
- links:
  `docs/use/save-your-work.md`: the save that drafts the message and commits.
  `docs/use/release-a-version.md`: the release, whose subject opens with its version.
  `docs/about/versioning-and-history.md`: the records the message is drafted from.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no commit of any repository quoted, the design's example among them; no count of commits; no discussion, date or person the positions cite; nothing of the save skill beyond its step on the message.
- made: derived
- evidence: POS.2050 gives the two parts, what is not in the subject, the drafting and confirming and the reason; SOL.0990 the notation, the release's subject, the file through which a message with a body is given and its choices; the two REJ why no type and no check; the save skill's step on the message the wording of the operating layer.
- state: keep

### docs/about/what-the-forge-reads-on-github.md
- title: What the forge reads on GitHub, and what it posts
- line: What waits on GitHub outside git, how did what GitHub ran end, and why does the forge read it and post nothing but a reply?
- kind: explanation
- reader: user, extender, evaluator
- says: A concept page. What it is: beside the state of a branch, the forge reads from GitHub, where a repository has an origin there, what git does not carry: what waits and how what GitHub ran on a commit ended. How it works, what waits: the open pull requests, the open issues and the open discussions nobody of the repository has answered, each with its number, title, author and date, a pull request with the count of files it changes and the state of what ran on it; the counts of the pull requests and of the issues are the true ones, and where there is more than it lists or reads, it says how much it leaves out; an issue stays listed until it is closed by hand on GitHub. The map of `/forge` and `/pull` say it as a fact, with one offer: look at it before anything is written. How it works, what GitHub ran: after every push, a save's and a release's alike, the forge waits for what runs on the pushed commit (the tests in CI, a deployment, whatever a repository has set up) and says passing or failing, a failed job with its workflow, the step it stopped at and what says why; the map and `/pull` say the same of the origin's head; a failing run is said again at every map until it is green, refuses no save, is fixed only as a round of its own, and a release does not start from a failing head but on the principal's word. What it posts: one issue or discussion is taken up through one command, read, and on the principal's word registered as a source, a thread opened from it and a reply posted, the text shown whole first, one reply one word, under the login he is signed in with, the forge keeping no credential; it edits, closes, deletes and merges nothing and reaches no repository but one cloned here. Whatever keeps it from reading, one line says so and why, and nothing is blocked; a project on another host gets that line. Why: each, as the positions give it: a contribution seen the morning it arrives costs nothing and one seen after a week costs renumbered items and a conflict; a run nobody reads tests nothing, and a run left red hides the next real failure; a way composed anew each time is a second description of one mechanism; an act that leaves the forge is safe to run only through a door that can do nothing else. Why through GitHub's own tool: the login and the token are its own. One worked example: the lines as a generic map shows them, with placeholders.
- inputs:
  projects/forge/10-intent.md#POS.1970
  projects/forge/10-intent.md#POS.2060
  projects/forge/10-intent.md#POS.2070
  projects/forge/40-solution-design.md#SOL.0910
  projects/forge/40-solution-design.md#SOL.1000
  projects/forge/40-solution-design.md#SOL.1010
  scripts/forge-status.py
- links:
  `docs/use/take-up-what-a-visitor-wrote.md`: `/github`, done.
  `docs/use/see-where-a-project-stands.md`: the map that says what waits.
  `docs/use/pull-from-the-remote.md`: the pull, which says the same.
  `docs/use/save-your-work.md`: the save, which reads the result after its push.
  `docs/use/release-a-version.md`: the release, which does not start from a failing head.
  `docs/about/the-tests.md`: the tests that run in CI.
  `docs/about/persistence-in-git.md`: the state of a branch against its origin.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no issue, pull request, discussion, number, login, address, commit or date of the forge project; no function or module name; no limit of a request beyond that what is left out is said; no claim of a reading on a host other than GitHub; no reason invented where none is recorded.
- made: derived
- evidence: POS.1970 gives what waits, that it is read only and why; POS.2070 the result of what GitHub ran, when it is read, what a failing run stops and why; POS.2060 the one command, what it may post and why; SOL.0910 the lines and the choice of GitHub's tool; SOL.1010 what is read of a run and the waiting; SOL.1000 what the posting refuses and the choice of a script of two operations; the status script's header the lines as printed.
- state: regenerate

### docs/about/upgrades-and-migration.md
- title: Upgrades and migration
- line: How does a project follow a new release of the engine, and why does a change of the shape of files come with a migration?
- kind: explanation
- reader: user, extender, evaluator
- says: A concept page. What it is: an upgrade is a fast-forward pull of the engine; a project records no engine version, and the checks measure it against the current conventions; the release notes say in Action required what to do. Artefacts do not expire with the conventions: a finished or dormant project that no longer conforms is a fact to report, never a defect to chase, and bringing it current is the principal's decision per project. How it works: an upgrade of a few lines is brought in by Claude on the user's word after the checks have named it; a release that changes the shape of files comes with a migration, one command with a script for every deterministic step and Claude for what needs judgement. The script recognises a project's shape as a set of marks, one per step, never by an engine version, and runs only the steps missing; it commits nothing and can be undone before the save. A migration runs once per project, on one clone, on `main`, and everyone else pulls; a project outside git is migrated the same, its way back the backup taken before, a run that stops midway finished by running it again, the marks being its memory. Until a project is migrated nothing writes into it, since the engine cannot write two shapes. What needs no migration: a file made from a template keeps of the template's comments only the one line that names it, so that a change of a template's wording changes no file of any project; a file made before that rule may keep the comment it was born with, nothing reading it and no check reporting it, and its owner may have it replaced by the line, nobody being made to (one sentence on the command, link); a document written before the one mark of blocking of an open question may be brought to it the same way (one sentence, link). Why: an upgrade that rewrites files of every project, in every clone, must come out the same everywhere, which a hand migration cannot promise; why a project records no engine version is not recorded. One worked example: a generic project going from the old shape to the new.
- inputs:
  projects/forge/10-intent.md#POS.0940
  projects/forge/10-intent.md#POS.0820
  projects/forge/10-intent.md#POS.1740
  projects/forge/10-intent.md#POS.2030
  projects/forge/40-solution-design.md#SOL.0800
  CLAUDE.md#Persistence (git)
  templates/project.md
  scripts/forge-migrate.py
- links:
  `docs/use/upgrade-the-engine.md`: the steps after a pull of the engine.
  `docs/use/migrate-a-project.md`: running `/migrate`, and its two further forms.
  `docs/about/projects-and-the-engine.md`: why the engine does not know the projects.
  `docs/about/the-ledger.md`: what the first migration made of the hand-kept ledger.
  `docs/about/open-questions.md`: the one mark of blocking.
  `docs/reference/templates.md`: the templates and the line that names one in a file made from it.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no version numbers or names of releases; no conversion to one sentence per line, no refusal over unmerged branches, which are not built; no git command for the way back; no thread, challenge or date the positions cite; no project other than `forge` named; no reason invented for the missing engine version; no source of the forge project named; no letter of the script's steps; no count of files a change of a comment once touched.
- made: derived
- evidence: POS.0940 the upgrade path and the narrowing to a migration for a shape change, the rule that a project records no engine version with no reason given; POS.0820 that artefacts do not expire and that a project of the old shape is read, not written; POS.1740 the one command, once per project on one clone, a project outside git, and the reason; SOL.0800 the shape as marks, the steps that are missing run alone, the undo and the refusals; POS.2030 that a template's comment stays in the template, the one line a file keeps, why, and what holds for a file made before; CLAUDE.md, Persistence that whatever migrates a project runs on `main` only and that nothing writes into a project until it is migrated; the project file skeleton what a project without the file is; the script's header the marks, the dry run, `--apply`, `--undo`, the refusals, a project outside git and the step for the comments.
- state: regenerate

### docs/about/how-the-rules-are-held.md
- title: How the rules are held
- line: How does the forge keep its rules in force across a long conversation and inside a subagent?
- kind: explanation
- reader: extender, evaluator
- says: One always-on core, `CLAUDE.md`, loaded into every session and subagent; everything else a file read when its situation arises, the table of commands, the table of ID prefixes, the layout of the engine's root and the layout of a project and of a library among them, which the core names and no longer carries. One mechanism lives in one place and is cited by path everywhere else. A rule that must hold through a long conversation is repeated at every prompt by a hook; what the hook prints (the one-item rule with the verdict line, the pointer to the walkthrough's shape, and lines of conduct: the forge's scripts used, found through their index, `.claude/reference/scripts.md`, read once in a conversation before anything else is done, the forge's skill run at once wherever one covers what is asked, asking before a command of one's own, nothing changed that was not agreed, and every question that asks the principal to decide closed with the verdict line). Why the scripts are found through one page made from the scripts themselves: what a script is for is written once, in its own header, and gathered into a page nobody keeps by hand, because a list kept by hand goes stale, a tool named nowhere in what the model has read is almost never used, and a file pointed at in words is opened only if the model decides to, so the hook's pointer is an order and not an offer; the page is read on demand and adds nothing to what is always loaded; whether the page once read is acted on late in a long conversation is judged by behaviour; an isolated subagent is not reached by the hook. The harness (glossed once on the page, in the words the inputs carry: Claude Code, the agent the forge runs in, whose hooks and permission rules the engine's settings configure) enforces what it can: deny rules keep Claude from two sensitive paths and keep the other shell tool from git; a second hook holds the line between reading git and writing it (one sentence, link); the protection is the harness's permission system and not a sandbox of the operating system. A command that changes files the moment it runs starts on the principal's word and never on Claude's judgement: he invokes it by slash, or asks in words and Claude invokes the skill itself, never its steps replayed by hand; the guard is conduct, the step-by-step method and the wall on git, and no command carries a field of the harness that blocks the model from it, since that field did not make Claude wait for the word but made him mimic the command outside the skill where the principal could not see it. A subagent may take the session's copy of a file for the file on disk, so every isolated subagent reads its inputs from disk, and generated files are scanned mechanically. One model for the whole forge, with the exceptions the position names by kind: the headless conversions behind `/publish`, the writer of a mirrored page of the documentation, and the light check. The forge's behaviour never lives in the assistant's memory. The forge explains itself through one door, `/man`, a reader with no text of its own: it reads the definitions and the documentation in the run and never answers from memory, and a need said in free words gets the way the forge has for it; there is no second help command, because a second name for a question is one more thing to learn. One worked example, generic.
- inputs:
  CLAUDE.md#What this workspace is
  CLAUDE.md#Prime directives
  CLAUDE.md#Working methods
  CLAUDE.md#Isolated reviewers
  CLAUDE.md#Commands
  CLAUDE.md#ID scheme
  CLAUDE.md#Repository layout
  .claude/settings.json
  scripts/hook-walkthrough.py
  scripts/hook-git.py
  projects/forge/10-intent.md#POS.0930
  projects/forge/10-intent.md#POS.0950
  projects/forge/10-intent.md#POS.1030
  projects/forge/10-intent.md#POS.1070
  projects/forge/10-intent.md#POS.1090
  projects/forge/10-intent.md#POS.1170
  projects/forge/10-intent.md#POS.1190
  projects/forge/10-intent.md#REJ.0500
  projects/forge/10-intent.md#POS.1200
  projects/forge/10-intent.md#POS.2100
  projects/forge/40-solution-design.md#The instruction layer
  projects/forge/40-solution-design.md#SOL.0110
  projects/forge/40-solution-design.md#SOL.0520
  projects/forge/40-solution-design.md#SOL.1050
- links:
  `docs/extend/what-it-is-made-of.md`: the files of the operating layer.
  `docs/reference/scripts.md`: the index of the scripts, made from their headers.
  `docs/about/persistence-in-git.md`: the hook that holds the line between reading and writing git.
  `docs/about/working-methods.md`: the step-by-step method the guard rests on.
  `docs/use/look-up-a-command.md`: the manual, `/man`, as you use it.
  `docs/reference/configuration.md`: the settings, exactly.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no claim that a hook or a deny rule guarantees behaviour; no incident story or date; no thread of the forge project; nothing of the hooks' docstrings beyond what the walkthrough hook prints and what the git hook answers; no count of the hook's lines and no date from its header; no list of the git hook's verbs; no list of the guarded commands beyond the criterion; no trial of the manual or count of trial questions; no span of dates the design gives for the dropped field; nothing of REJ.0500 beyond the help command it rejects; no claim that web access is approved by the user per domain, or any rule on web access, since the settings carry none: the page says what the settings file holds and nothing the position or the design say beyond it; no run record or source of the forge project named; nothing of the Commands, ID scheme and Repository layout sections beyond that each names a file read on demand; no count of lines of the core; no name of a model; no research note, thread or test the position and the design cite for the index of the scripts; nothing of the alternatives SOL.1050 weighed beyond that the listing is not carried in the core.
- made: derived
- evidence: prime directive 10 and the Walkthrough method give the one-place rule and the hook with its lines of conduct; CLAUDE.md, Commands, ID scheme and Repository layout each name the file of `.claude/reference/` that is read when a command, a prefix, a file of the engine or a file of a project is looked for; POS.2100 why a script is found through one page made from the headers, the hook's pointer as an order, and that it is judged by behaviour; SOL.1050 that the hook points at the index, that the core carries nothing of it and that an isolated agent is not reached by the hook; CLAUDE.md, Isolated reviewers that every isolated subagent reads its inputs from disk because its copy of the core may be older; the settings the two deny rules on sensitive paths, the deny rule on git in the other shell tool and the two hooks; the walkthrough hook's header and its `LINES` what it prints; the git hook's header that it holds the line, in one sentence; the positions the reasons, POS.1090 the criterion of a guarded command, that the guard is conduct and the wall on git, and why the harness field was dropped; POS.1170 why a rule is repeated at every prompt, and the pattern of one always-on sentence with a pointer to a file read when its situation arises; SOL.0110 that no command carries the field and every skill is model-invocable; SOL.0520 that the protection is the permission system and not a sandbox, and why; POS.1190 the manual as a reader that answers a need from the documentation and the definitions read in the run; REJ.0500 why there is no second help command; the design's group how the core, the instance file, the hook and the walkthrough skill are realised. The sentence of POS.1090 and of SOL.0520 on web access is not carried, since the settings file, the operating layer, holds no such rule. The gloss of the harness is the writer's join of CLAUDE.md, What this workspace is, which names Claude Code as what the forge runs in and the hooks among its mechanisms, with the settings and the positions that say what the harness enforces; no file says it in one sentence.
- state: regenerate

### docs/about/languages.md
- title: Languages
- line: Which language does each kind of document carry, and why only one output language per project?
- kind: explanation
- reader: user, evaluator
- says: The forge dictates one output language per project: the artefacts in the language the project file declares, English when absent, and the documentation's pages with them, written in the project's language as its artefacts are; records, state, research and recipes always English, because they are read by Claude, the reviewers and the checks and never handed to the recipients, and one operating language lets them read every project the same way; English the notation throughout, ID prefixes, status words, front-matter keys and the fixed labels of a story among it, and the names of the forge's own things (a thread, a hook, a state word, a render, a branch), which a conversation in another language keeps untranslated, because a translated name is a second word for one thing and hides which mechanism is meant; the verb of a requirement follows the language of the artefact, shall and shall not in English and the language's own verb of obligation elsewhere, the forge naming no word of another language; the briefs the one exception, kept in whatever language they are written in; a work specification follows the artefacts and its file the language its Making section says; a render in any language, or languages, its recipe declares, the first primary and the rest its translations, said in one sentence with a link; the README English only, a translation a render. The conversation language is an instance fact, never shown outward; the README and the other outward-facing renders state only the output-language rule. Translate on write. One worked example, generic.
- inputs:
  CLAUDE.md#Prime directives
  .claude/skills/docs-contract/SKILL.md#What must never reach a page or the map
  projects/forge/10-intent.md#POS.0060
  projects/forge/10-intent.md#POS.0250
  projects/forge/10-intent.md#POS.1450
  projects/forge/10-intent.md#POS.2010
- links:
  `docs/start/setup.md`: where the conversation language is set.
  `docs/about/renders-and-recipes.md`: a recipe in several languages.
  `docs/about/the-documentation.md`: the pages, generated in the project's language.
  `docs/about/the-assignment.md`: the obligation of a requirement and why its verb follows the artefact's language.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no language value of an instance; no example project; nothing of the prime directives but directive 6; nothing of POS.1450 but the language of the pages and of the README; nothing of the contract but the language of a page; nothing of POS.0250 beyond the verb following the artefact's language; nothing of POS.2010 beyond the labels of a story staying English; no language, project or date the positions cite as the case that changed a rule.
- made: derived
- evidence: prime directive 6 gives the rule, the project file as its source, the documentation in the project's language, the records, state, research and recipes in English and why, English as the notation and translate on write; the contract that a page is in the project's language; POS.0060 the reason for one operating language of the records, the briefs' exception, the work specification and its file, the languages of a render, that the verb of a requirement follows the language of the artefact and that the conversation language is never presented outward; POS.0250 the obligation in the indicative with shall in English and the language's own verb elsewhere; POS.2010 the fixed English labels of a story; POS.1450 that the pages are written in the project's language and the README stays English. Where no input gives a reason, the briefs' exception among them, the page says the reason is not recorded.
- state: keep

### docs/about/where-it-is-going.md
- title: Where the forge is going
- line: In which direction is the forge developed, and what is deliberately not promised?
- kind: explanation
- reader: user, extender, evaluator
- says: Direction without destination: the chain is extended downward as far as the principal needs a thought taken; the BRD and the user stories exist, integration is intended, a strategy layer possible; nothing further approved for construction, the mechanics of a layer designed when it is taken up. A new kind of artefact is added by one command and a new reviewer by another; a user is to be able to add one of his own at his own place, which is open. A model of another family is reached today for research; reviewers on that link, a challenger and a critic lens, are intended and not built. The chain never spans two principals. Developed at its owner's discretion and pace; feedback and ideas are wanted most.
- inputs:
  projects/forge/10-intent.md#POS.0700
  projects/forge/10-intent.md#POS.0780
  projects/forge/10-intent.md#POS.0800
  projects/forge/10-intent.md#POS.1430
  projects/forge/10-intent.md#POS.1440
  projects/forge/10-intent.md#POS.1990
  projects/forge/10-intent.md#POS.2080
- links:
  `docs/about/the-document-chain.md`: how a layer is added.
  `docs/extend/add-a-reviewer.md`: the command that adds a reviewer.
  `docs/about/another-model-family.md`: the link to another model family as it stands.
  `docs/about/projects-and-the-engine.md`: the engine and the projects as they are today.
  `docs/extend/how-a-change-is-made.md`: how a change reaches the forge.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no thread quoted; no date; no version; no company rollout; no name; no vendor, product or model family of the planned reviewers; no challenge number; no pull request or user the intent cites; no direction presented as still to come that the operating layer already has, the forge's own project as a repository of its own among them.
- made: derived
- evidence: positions only; POS.1990 that the user stories exist; POS.0800 the reviewers on the link intended and not built. Where no input gives a reason, the page says the reason is not recorded.
- state: keep

### docs/about/the-tests.md
- title: The tests
- line: What do the engine's tests cover, what is the fixture they run on, and why are they in proportion rather than complete?
- kind: explanation
- reader: extender, evaluator
- says: A concept page. What it is: the engine's scripts have tests, in `tests/` at the engine root beside the scripts they test, run by pytest from the engine root; `/test` is the one door and `python -m pytest` the command it runs; pytest is the one thing a contributor installs beyond `python`, and a user of the engine never runs them and installs nothing for them. In proportion: enough to catch what a change of a script breaks, never a suite for its own sake, no coverage figure as a target. How it works: what is tested, in the order it was built, the deterministic cores first (the front-matter, the records of a history, the reader of the documentation map, the git hook's judgement over a command, the ledger made from the documents, the light check as a program), then the git scripts on the fixture (status, save, branch, pull, the step of a conflict standing and finished, a standing rebase refused, the derived file taken as ours with the registration and in conflict without it, a merge by hand pushed as it stands, and what the word `forge` names in the commands of git, the engine and the forge's own project beside it, on a throwaway engine), while what calls pandoc, markitdown or the model is tested for its failure without the tool alone, naming the tool; not tested, the skills, the agents, the text of the core and the run of the screenplay script. The fixture, `tests/fixture`: a synthetic thought project of the current shape with a made-up subject, one of each kind of document the scripts read, marked as a fixture in its project file, never a copy of a real project and never under `projects/`; a test works on a copy of it in a temporary directory, as a repository with a bare origin beside it where it needs git, and the fixture itself is never changed; it conforms to the light check, so a template it no longer follows turns a test red, which is the signal wanted. What the tests share (a script loaded without its main, a script run as the forge runs it, the copy of the fixture, git with an empty global configuration, the copy as a repository and a second clone, a throwaway engine with a bare origin) lives in one file beside them. A script takes a project by its slug or by the path of its directory, so that a copy in a temporary directory is reached by a path, visible in the command. CI runs the same suite at every push and pull request, on Linux and Windows, Python 3.8 and the newest, macOS not until someone asks for it; the git tests run with an empty global configuration and no system one, the identity set in the throwaway repository alone, so that the user's guard, stanzas and registration change nothing and CI without them sees the same. A release of the engine runs the tests before any check or agent and a red test stops it; a save never runs them, every push running them in CI, and how a run ended is read after the push (one clause, link). Why: a tree of scripts without one test is the first thing a contributor looks for and the first thing a change breaks; real content does not belong in the public engine and a fixture under the gitignored projects directory would reach neither a contributor nor CI; the portability rule becomes a run instead of a writing rule, and a test that depends on the machine it runs on tests the machine; a path is an argument everyone sees, where an environment variable or a branch in the scripts for a test project would be a setting hidden from the command. One worked example: a generic test over the copy of the fixture, in words.
- inputs:
  projects/forge/10-intent.md#POS.1930
  projects/forge/10-intent.md#POS.1940
  projects/forge/10-intent.md#POS.1950
  projects/forge/10-intent.md#POS.1960
  projects/forge/10-intent.md#REJ.0510
  projects/forge/10-intent.md#REJ.0520
  projects/forge/10-intent.md#REJ.0530
  projects/forge/40-solution-design.md#SOL.0900
  projects/forge/40-solution-design.md#SOL.0830
  pytest.ini
  .github/workflows/tests.yml
  .claude/skills/release/SKILL.md
  templates/project.md
- links:
  `docs/about/what-the-forge-reads-on-github.md`: how the result of a run is read after every push.
  `docs/use/run-the-tests.md`: running `/test`.
  `docs/extend/add-a-script.md`: changing a script with its test.
  `docs/about/persistence-in-git.md`: the portability rule the tests make a run.
  `docs/use/release-a-version.md`: the release that runs the tests first.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no count of tests or lines as a fact; no thread, brief, decision or date the positions and the design cite; no content of a test file; no real project or the fixture of the cutover named; no account or address of the CI; no slug from the scripts' examples; no story of the cut of the forge's own project beyond that the tests cover what `forge` names before it and after it.
- made: derived
- evidence: POS.1930 gives the tests, the one door, the one runner a contributor installs, the proportion, what is tested in which order and the reason; POS.1940 the fixture, how a test uses it and the reason; POS.1950 the slug or the path and the reason; POS.1960 the CI on Linux and Windows, that a test reads nothing of the machine's git configuration and the reason; the three REJ what was weighed against the path and the fixture; SOL.0900 where the tests lie, the runner and the command, what the tests share, the throwaway engine among it, the files one per concern, the test of the word `forge`, the CI workflow and the isolation of git in the git tests; the release skill that the tests run before any check or agent and that a red one stops the release; SOL.0830 what the fixture holds and that a test never touches it; `pytest.ini` the test path and the import path; the workflow the matrix and the install; the project file skeleton the fixture flag. The order is the writer's, what, how, why.
- state: regenerate

### docs/about/the-security-policy-and-the-code-of-conduct.md
- title: The security policy and the code of conduct
- line: What are the two fixed files of the root, what does the security policy promise, and why is neither a render?
- kind: explanation
- reader: user, extender, evaluator
- says: A concept page. What it is: beside the renders of the root stand two files that are no render and derive from nothing in the chain: `SECURITY.md`, the security policy, the principal's own text, and `CODE_OF_CONDUCT.md`, the code of conduct, the Contributor Covenant 3.0 word for word under its own licence, named in the README beside the engine's licence, its reporting sentence pointing at the private way the contributing file names, its suggested remedies kept. How it works, the policy by kind: a problem is reported through GitHub's private vulnerability reporting, a setting of the repository switched on before the file points at it, with the private way of the contributing file as the fallback and never a public issue; the forge promises an acknowledgement within seven days, a fix or a decision at the principal's pace told to the reporter first, credit in the advisory unless declined, and nothing else, no bounty, no safe harbour, no form; supported is the latest release on `main` only, a fix the next release; what the forge does on the machine is said by kind, instruction files, no server, the user's permissions, programs from PATH, nothing sent but what the user sends, data that may carry instructions, permissions a guard and not a sandbox, the specifics left to the documentation pages a release regenerates, so that the file stays true without a recipe; in scope is a script, a hook, a file of the engine or a piece of data making the forge write, run, send or publish what its rules do not say, out of scope Claude Code and the tools the scripts call, the user's permission mode and the content of his projects. Neither file is a render; neither has a companion, a row or a check, as holds for the principal's own files; a change to either is the principal's word. Why: a policy whose threat model is derived from the design stays true only when re-rendered, and a release re-renders the documentation, not a policy; a standard adopted is worth exactly its unchanged text. One worked example: the shape of a report a visitor would send, in words.
- inputs:
  projects/forge/10-intent.md#POS.1920
  CLAUDE.md#Repository layout
- links:
  `docs/extend/how-a-change-is-made.md`: the contributing file a visitor reads, which points at both.
  `docs/about/renders-and-recipes.md`: what a render is and what the principal's own files beside the forge's are.
  `docs/reference/repository-layout.md`: where the two files stand among the root's files.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no address, profile or account; no research or decision date the position cites; no text of either file quoted; no name of a person; no claim about the repository's settings beyond what the position says; no reason invented for the exact promises of the policy or for the private channel, which no input records.
- made: derived
- evidence: POS.1920 gives both files, what the policy promises and holds by kind, what the code of conduct is, that neither is a render nor has a companion, a row or a check, and the reason; CLAUDE.md, Repository layout the two files among the root's files, each as no render. The example is the writer's shape from the policy's scope, taken from no report.
- state: regenerate

## extend

### docs/extend/what-it-is-made-of.md
- title: What the forge is made of
- line: Which files make up the operating layer, what is each, and when is it loaded?
- kind: how-to
- reader: extender
- says: Opens with a table (path, what it is, loaded when): `CLAUDE.md`, the always-on core; `.claude/reference/`, what is read on demand: the table of commands, the table of ID prefixes, the layout of the engine's root and the layout of a project and of a library, which the core names, and the index of the scripts, made from the scripts' headers and pointed at by the per-prompt hook; `.claude/skills/<name>/SKILL.md`, one per command, with the `/forge` state files and the `/recipe` genre files as supporting files, and the skills that are not commands (the three reviewer contracts, the documentation contract, the walkthrough skill); `.claude/agents/`, one file per lens, persona and check, and the documentation's planner and writer; `.claude/settings.json`, the two hooks and the deny rules (the two sensitive paths and git in the other shell tool); `templates/`, the skeletons, the player page's skeleton among them, a skeleton named `<type>-definition.md` being that of one member of a type the forge can be extended by, and a file made from a skeleton keeping of its comments only the one line that names it; `scripts/`, Python with the shared modules beside them, the two hooks among the scripts, each with its help in its header; `tests/`, the engine's tests with their fixture, `pytest.ini` how they run, the CI workflow that runs them at every push; `.gitattributes`, the engine's own ways of merging its derived files; `.mailmap`, git's own mapping of the author's names in the history to one handle; `tmp/`, the engine's working folder, in git with its own README and ignore file, its contents never, no source of truth and read by no check, ledger or history, kept for inspection and emptied by hand; `projects/`, gitignored but for its own README, where every project is a repository of its own, the forge's own project `projects/forge` among them, cloned beside the engine by whoever develops it and needed by no user; `docs/`, the generated documentation, with `docs/videos/` and `docs/articles/` the public folders, not the documentation's; at the root beside the renders the two fixed files, the security policy and the code of conduct, no render and the principal's word. Then one line of flow. Then the ideas that carry it. One worked example: one command traced through the layer.
- inputs:
  .claude/reference/repository-layout.md
  CLAUDE.md#Repository layout
  CLAUDE.md#Templates
  CLAUDE.md#Portability
  CLAUDE.md#The system's own project
  tmp/README.md
  projects/README.md
  scripts/hook-walkthrough.py
  projects/forge/10-intent.md#POS.1900
  projects/forge/10-intent.md#POS.1920
  projects/forge/10-intent.md#POS.1980
  projects/forge/40-solution-design.md#SOL.1050
  projects/forge/40-solution-design.md#How the parts work together
  projects/forge/40-solution-design.md#The instruction layer
  projects/forge/40-solution-design.md#The commands
  projects/forge/40-solution-design.md#SOL.0300
  projects/forge/40-solution-design.md#SOL.0330
  projects/forge/40-solution-design.md#SOL.0460
  projects/forge/40-solution-design.md#SOL.0500
  projects/forge/40-solution-design.md#SOL.0900
  projects/forge/40-solution-design.md#Across the parts
  .claude/settings.json
- links:
  `docs/reference/repository-layout.md`: the layout block.
  `docs/reference/templates.md`: every skeleton.
  `docs/about/how-the-rules-are-held.md`: why the core is small and the rest on demand.
  `docs/about/the-tests.md`: what the tests cover and what the fixture is.
  `docs/about/the-security-policy-and-the-code-of-conduct.md`: the two fixed files of the root.
  `docs/about/projects-and-the-engine.md`: why every project, the forge's own among them, is a repository of its own.
  `docs/extend/how-a-change-is-made.md`: changing any of it.
  `docs/about/the-documentation.md`: what `docs/` and the map are.
  `docs/about/the-public-folders.md`: the two folders under `docs/` that are not the documentation's.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no listing of individual commands or agents; no file of an instance; no repository address, the forge's own project's included; no count of pages, tests or date of a run; no thread named in the layout comments; no script, command or template the design names that does not exist on disk (a record driver, a merge command, a fixture script, ID reservations); no position the design's head lists as answered by no part; no file found in `tmp/` named; no name or e-mail of the mailmap's content; nothing of the cut of the forge's own project as a story; no count of lines of the core.
- made: derived
- evidence: the layout of the engine's root gives the files and directories of the root with what each is for, `.claude/` with its skills, agents, reference files and settings, the scripts listed in their index made from their headers, the scripts, the tests, the CI workflow, the mailmap and `docs/` with its two public folders; CLAUDE.md, Repository layout the entries of the root that carry a rule, the two fixed files, `tmp/` and `projects/` gitignored but for its README; Templates the `<type>-definition.md` rule and the one line a file made from a skeleton keeps; Portability the shared modules and the tests in CI; The system's own project and POS.1980 that `projects/forge` is a repository of its own beside the engine, cloned by whoever develops it and needed by no user; `tmp/README.md` and POS.1900 what the working folder holds and that nothing in it is a source of truth; `projects/README.md` the one line a clone has on what belongs in the directory; POS.1920 the two fixed files as no render; `.claude/settings.json` the two deny rules on sensitive paths, the deny rule on git in the other shell tool and the two hooks; the design's head the ideas and its groups what each kind of file is and when the harness loads it; SOL.0300 and SOL.0330 the reviewer files; SOL.0460 the documentation contract, the two agents and the three scripts with when each is loaded; SOL.0500 the engine as what a user clones and the gitignore pattern with the one re-included file; SOL.0900 the tests, the fixture, `pytest.ini` and the workflow; SOL.1050 and the walkthrough hook's header that the index of the scripts is made from the headers and read when the hook points at it, never named by the core. The table and the line of flow are the writer's join.
- state: regenerate

### docs/extend/how-a-change-is-made.md
- title: Make a change to the forge
- line: How is a change of the forge's behaviour made, proved, recorded and released?
- kind: how-to
- reader: extender
- says: A change of how the forge behaves goes through the chain before it is built: a position in the forge intent through `/forge intent forge`; the item of the solution design through `/forge solution-design forge`; then the operating layer. The intent and the design live in the forge's own project, `projects/forge`, a repository of its own that whoever develops the engine clones beside it with `/import-project`, its address in the engine's `projects/README.md`; the engine's files live in the engine. Where a change of the operating layer needs a test, the order is: the brief first, in the principal's words, then the build and its test, then the rounds of the intent and the design right after it, never across a release. A script is changed with its test in `tests/`, run by `/test` or `python -m pytest`. Proved by `/test` for a script, `/check engine` and, before a major or after a round on the operating layer, `/check single-source-of-truth`; recorded in the history companions, each record written in the same step as the change through the record script, `scripts/forge-record.py`, never by an edit; released by `/release forge`, which runs the tests first and saves the engine and the project as two commits; a process change is complete only once the intent is updated and the README re-rendered. A change that alters no behaviour is made directly. The README, the release notes and CONTRIBUTING are renders: a change goes into their recipes; the README and the release notes are regenerated by every release, CONTRIBUTING on `/render contributing` and not by a release; the pages of `docs/` are generated the same way and a fix of a page goes into the file the page mirrors (one sentence, link). A visitor's way to send feedback, an idea or a change is `CONTRIBUTING.md`, the channels by kind; a pull request carries one matter and what it needs, a second matter going in a second pull request; for a change of behaviour it carries the position with its record, the item of the design where the change solves something, the change itself and a description in plain words of what it changes and why, item by item, and of what was run, a script's test among it, and a pull request without that description is sent back to be described; where the change touches both repositories it is two pull requests, one on the engine with the change itself and one on the forge's own project with the position and the design item, each naming the other, merged both or neither in one sitting, the project first and the engine second and no release between them, since git merges no two repositories as one; for a change of more than a few lines a branch first, `python scripts/forge-branch.py forge <name>`, saved there and sent as a pull request from the branch, so that the fork's `main` stays clean for the upgrades; everything that enters the forge's own project is English, a brief included; in a clone the user decides everything, what is merged into the public engine its author decides. One worked example: one invented change traced through.
- inputs:
  CLAUDE.md#The system's own project
  CLAUDE.md#Versioning & status
  projects/README.md
  projects/forge/10-intent.md#POS.0720
  projects/forge/10-intent.md#POS.0900
  projects/forge/10-intent.md#POS.1440
  projects/forge/10-intent.md#POS.1780
  projects/forge/10-intent.md#POS.1930
  projects/forge/10-intent.md#POS.1980
  .claude/agents/check-engine.md
  .claude/agents/check-single-source-of-truth.md
  .claude/skills/release/SKILL.md
  .claude/skills/test/SKILL.md
  .claude/skills/import-project/SKILL.md
  projects/forge/recipes/contributing.md#Instructions
  projects/forge/40-solution-design.md#SOL.0450
  projects/forge/40-solution-design.md#SOL.0930
  .claude/skills/render/SKILL.md
- links:
  `docs/use/forge-the-intent.md`: iterating an intent.
  `docs/use/bring-in-an-existing-project.md`: cloning the forge's own project beside the engine with `/import-project`.
  `docs/use/check-conformance.md`: running the checks.
  `docs/use/run-the-tests.md`: running the tests.
  `docs/use/release-a-version.md`: the release.
  `docs/use/work-on-a-branch.md`: the branch a larger change is made on.
  `docs/use/render-an-output.md`: regenerating a render such as CONTRIBUTING from its recipe.
  `docs/use/generate-the-documentation.md`: regenerating the pages.
  `docs/extend/change-a-documentation-page.md`: how a fix of a page is made through the file the page mirrors.
  `docs/about/versioning-and-history.md`: the history companion a change is recorded in, and why a record is appended by a script.
  `docs/about/projects-and-the-engine.md`: why the forge's own project is a repository of its own beside the engine.
  `docs/about/the-security-policy-and-the-code-of-conduct.md`: the two fixed files the contributing file points at.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no channel URL, account, profile or name; no address of the forge's own project's repository on the page, which `projects/README.md` carries; no pull-request mechanics beyond what the recipe gives; no claim that the release regenerates the documentation on its own; no brief, plan, fixture, release number or date of the forge project; no count of tests; nothing of the cut of the forge's own project as a story; no pull request of the forge project cited as the case behind a rule; no option of the record script.
- made: derived
- evidence: CLAUDE.md, The system's own project, gives the completeness rule and that the project is a repository of its own cloned beside the engine by whoever develops it; CLAUDE.md, Versioning & status that every versioned document keeps its history in a companion and that a record is written in the same step as the change through `scripts/forge-record.py`, never by an edit; `projects/README.md` that the project is brought in with `/import-project` and that the file carries the address; the import skill the command; the positions intent-first, the open rule, POS.1440 that a pull request describes what it changes and why and what was run, or is sent back, and carries one matter, POS.1780 the order of a change that needs a test, POS.1930 that a script is changed with its test and a pull request carries it, POS.1980 who clones the project and that a release lands in two commits; the contributing recipe's Instructions the line between the two kinds of change, who decides what, the channels by kind, the clone of the project beside the engine, what a pull request carries and its description, the two pull requests and how they are merged, the branch for a larger change, the English of the forge's own project, the sentence on tests, the fix of a page through the file it mirrors and the two fixed files pointed at; SOL.0450 that CONTRIBUTING is a render of its recipe made on `/render contributing` and not by a release; SOL.0930 the two pull requests and the two commits of a release; the two check agents what proves a change; the test skill and the release skill that the tests run by `/test` and first at a release; the release skill what a release re-renders and that `forge` saves both repositories; the render skill the command that regenerates a render.
- state: regenerate

### docs/extend/add-an-artefact.md
- title: Add an artefact
- line: How is a new kind of artefact added to the chain with `/new-artefact`?
- kind: how-to
- reader: extender
- says: An add page: `/new-artefact <name>` leads to everything a kind needs and decides nothing: a position in the forge intent first, which lives in the forge's own project cloned beside the engine; the definition in the seven blocks from `templates/artefact-definition.md` and its template `templates/<name>.md`; the row of a new prefix in the table of prefixes, `.claude/reference/id-prefixes.md`; the reviewers; the item of the solution design; a challenger of the kind's own is added through `/new-reviewer challenger <persona>`. Where the kind needs a trial on real work before its position can hold, the order changes: the brief first, then the pair with its reviewers, the trial, then the position and the item of the design, the brief the authority until then. The rosters need nothing: `/forge`, `/man` and the README read the definitions from disk. Prove it: `/check engine`; the first artefact of the kind through `/forge <name>` on real work is the trial. Recorded and released as any change. One worked example with `<name>`.
- inputs:
  .claude/skills/new-artefact/SKILL.md
  templates/artefact-definition.md
  projects/forge/10-intent.md#POS.1980
- links:
  `docs/extend/how-a-change-is-made.md`: proving, recording and releasing the change.
  `docs/about/elicitation.md`: the seven blocks and the Map.
  `docs/about/where-it-is-going.md`: the layers the forge's owner intends to add.
  `docs/extend/add-a-reviewer.md`: the command that adds the persona or the check a kind may need.
  `docs/reference/id-scheme.md`: the table of prefixes a new prefix gets its row in.
  `docs/reference/templates.md`: the skeletons a definition and a persona start from.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no planned artefact named as if being added; no brief of the forge project; no kind of the forge named as the example of the trial order; nothing of POS.1980 beyond that the forge's own project is cloned beside the engine by whoever develops it; no address of its repository.
- made: mirrored
- state: keep

### docs/extend/add-a-reviewer.md
- title: Add a reviewer
- line: How is a lens, a persona or a check added to the forge with `/new-reviewer`?
- kind: how-to
- reader: extender
- says: An add page: `/new-reviewer <critic | challenger | check> <name>` leads to everything a reviewer needs and decides nothing. Before you start: the decision is written into the forge intent, so the forge's own project is cloned beside the engine. The files: the agent file `.claude/agents/<kind>-<name>.md` from the template `templates/<kind>-definition.md`, its front-matter and its Lens section alone; beside it, each on the principal's word, what was found around it, the Lens of a neighbour, what a save or a release runs, the Instruments of the definition of the artefact it serves, and the solution design where it names the reviewer. Steps: Claude reads every reviewer on disk, of all three kinds, and raises an overlap as a question, since a reviewer is born only where what it finds genuinely differs; with a few sentences of what you want it is handed over, without them it is found by interview: why it is wanted and what went unseen without it, what it reads and takes as given, what it finds that no other finds, what it leaves alone, the rules it rests on, cited where they are owned, its neighbours, its Lens part by part, its name, description and tools, where it is offered, where its decision stands; then the decision is written into the intent, before the file is born, then the agent file, the template's comments deleted. No Lens is copied. It stops at a kind other than the three and at a reviewer that exists, which is changed in its own file. The rosters need nothing: `/critique`, `/challenge`, `/check`, `/man` and the README read the agent files. Prove it: `/check engine`, offered; `/check single-source-of-truth`, on your word, long; the first run on real work through the command of the kind. Recorded and released as any change. One worked example with `<kind>` and `<name>`.
- inputs:
  .claude/skills/new-reviewer/SKILL.md
  projects/forge/10-intent.md#POS.1980
- links:
  `docs/extend/how-a-change-is-made.md`: proving, recording and releasing the change.
  `docs/extend/add-a-critic-lens.md`: what a lens file holds.
  `docs/extend/add-a-challenger-persona.md`: what a persona file holds.
  `docs/extend/add-a-check.md`: what a check file holds.
  `docs/about/isolated-reviewers.md`: the three kinds of reviewer and what they share.
  `docs/reference/templates.md`: the templates a reviewer's file starts from.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no existing reviewer's Lens copied as content; no planned reviewer named; nothing of the skill as an instruction to Claude; no reasons; nothing of POS.1980 beyond that the forge's own project is cloned beside the engine by whoever develops it; no address of its repository.
- made: mirrored
- state: keep

### docs/extend/add-a-critic-lens.md
- title: Add a critic lens
- line: What does a new critic lens consist of, as one agent file?
- kind: how-to
- reader: extender
- says: An add page: `/new-reviewer critic <lens>` adds it (its course is the page on adding a reviewer, one sentence and the link); this page gives what is the lens's own. A lens is one agent file `.claude/agents/critic-<lens>.md` from `templates/critic-definition.md`: front-matter (name, description, tools, `model: inherit`, `skills: critic-contract`) and a Lens section in four parts. Nothing the contract owns is restated. The description is the roster line; a description carrying a colon followed by a space is quoted whole or the agent does not register. Only by the principal's decision and only where what it finds genuinely differs. Prove it: `/check engine`; a run on a project. Recorded and released as any change. One worked example with `<lens>`.
- inputs:
  templates/critic-definition.md
  .claude/skills/critic-contract/SKILL.md
  .claude/skills/critique/SKILL.md
  CLAUDE.md#Isolated reviewers
  .claude/agents/check-engine.md
- links:
  `docs/extend/how-a-change-is-made.md`: proving, recording and releasing the change.
  `docs/extend/add-a-reviewer.md`: the command that adds it and everything that stands around the file.
  `docs/about/the-critic.md`: what the contract owns.
  `docs/reference/critic-lenses.md`: the lenses that exist.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no contract text copied; no existing lens's angles copied as content.
- made: mirrored
- state: regenerate

### docs/extend/add-a-challenger-persona.md
- title: Add a challenger persona
- line: What does a new challenger persona consist of, as one agent file?
- kind: how-to
- reader: extender
- says: An add page: `/new-reviewer challenger <persona>` adds it (its course is the page on adding a reviewer, one sentence and the link); this page gives what is the persona's own. A persona is one agent file `.claude/agents/challenger-<persona>.md` from `templates/challenger-definition.md`: front-matter (name, description, tools including web search, `model: inherit`, `skills: challenger-contract`) and a Lens section in two parts. Nothing of the contract restated. Only by the principal's decision. The roster is scanned from the files. Prove it: `/check engine`; a run on a target. Recorded and released as any change. One worked example with `<persona>`.
- inputs:
  templates/challenger-definition.md
  .claude/skills/challenger-contract/SKILL.md
  .claude/skills/challenge/SKILL.md
  CLAUDE.md#Isolated reviewers
  .claude/agents/check-engine.md
- links:
  `docs/extend/how-a-change-is-made.md`: proving, recording and releasing the change.
  `docs/extend/add-a-reviewer.md`: the command that adds it and everything that stands around the file.
  `docs/about/the-challenger.md`: what the contract owns.
  `docs/reference/challenger-personas.md`: the personas that exist and what each hunts.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no contract text copied; no existing persona's angles copied as content.
- made: mirrored
- state: regenerate

### docs/extend/add-a-check.md
- title: Add a check
- line: What does a new check consist of, as one agent file?
- kind: how-to
- reader: extender
- says: An add page: `/new-reviewer check <name>` adds it (its course is the page on adding a reviewer, one sentence and the link); this page gives what is the check's own. A check is one agent file `.claude/agents/check-<name>.md` from `templates/check-definition.md`: front-matter (name, description with when it fits, read-only tools, `model: inherit`, `skills: check-contract`) and a Lens section in three parts. One concern per check. It writes nothing: the `/check` procedure files its report. Whether a save or a release runs it is the caller's definition to say. Prove it: `/check engine`; a run on a project. Recorded and released as any change. One worked example with `<name>`.
- inputs:
  templates/check-definition.md
  .claude/skills/check-contract/SKILL.md
  .claude/skills/check/SKILL.md
  CLAUDE.md#Isolated reviewers
  .claude/agents/check-engine.md
- links:
  `docs/extend/how-a-change-is-made.md`: proving, recording and releasing the change.
  `docs/extend/add-a-reviewer.md`: the command that adds it and everything that stands around the file.
  `docs/about/the-check.md`: what the contract owns.
  `docs/reference/checks.md`: the checks that exist.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no contract text copied; no existing check's clauses copied as content.
- made: mirrored
- state: regenerate

### docs/extend/add-a-recipe-genre.md
- title: Add a recipe genre
- line: How is a new genre of `/recipe` added as two files?
- kind: how-to
- reader: extender
- says: An add page: a genre is two files: `.claude/skills/recipe/genres/<genre>.md`, a definition with a one-line description, the skeleton and output, a role and a numbered elicitation checklist, and `templates/recipe-<genre>.md`, the skeleton that extends the base recipe shape, with a `## Format` section where the render has a file beside it and `languages:` where the genre allows translations. Every genre runs in the same frame: the checklist closes with the language question and the recipe is composed from the skeleton. The dispatcher never changes; bare `/recipe` scans the directory, and `/man recipe` prints each genre's description and its elicitation checklist in full. Prove it: a composition on a project through `/recipe <genre>`, then `/render <recipe>` of what it composed. Recorded and released as any change. One worked example with `<genre>`.
- inputs:
  .claude/skills/recipe/SKILL.md
  .claude/skills/recipe/genres/presentation.md
  templates/recipe.md
  templates/recipe-presentation.md
  .claude/skills/man/SKILL.md
- links:
  `docs/extend/how-a-change-is-made.md`: proving, recording and releasing the change.
  `docs/reference/recipe-genres.md`: the genres that exist.
  `docs/about/renders-and-recipes.md`: what a recipe is.
  `docs/use/compose-a-recipe.md`: the composition that proves a genre.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no checklist copied as content; no genre named as planned; no check named as the proof, since no check verifies a genre file.
- made: derived
- evidence: the `/recipe` skill says a genre is two files, that the dispatcher never changes and gives the shared frame with the language question and the offer of `/render` after a recipe is written; the presentation genre file and its skeleton are the model of the two shapes; `templates/recipe.md` owns the base shape, `languages:` among it; the `/man` skill's command page prints the roster a command dispatches over, for a genre its elicitation checklist in full. The proof is the writer's join of the skill's offer of `/render` with a composition; no check of the engine names the genre files.
- state: keep

### docs/extend/add-a-command.md
- title: Add a command
- line: How is a new command added as a skill, and how does a command that writes wait for the principal's word?
- kind: how-to
- reader: extender
- says: An add page: a command is a skill `.claude/skills/<name>/SKILL.md`: front-matter with `description` and a quoted `argument-hint`; a body that says what the command does and cites every mechanism of another by path; supporting files beside it where it dispatches over a roster. No command carries a field of the harness that blocks the model from it: every skill is model-invocable, and a command that writes, scaffolds, commits or regenerates starts only on the principal's word, invoked as a skill through the harness's Skill tool, never replayed from its definition by hand; the guard is conduct, the step-by-step method and the wall on git. A row in the table of commands, `.claude/reference/commands.md`, the command with its arguments and its purpose in a line. Named so that it does not collide with a built-in of Claude Code. Prove it: `/check engine`; `/check single-source-of-truth`. Recorded and released as any change. One worked example with `<name>`.
- inputs:
  .claude/reference/commands.md
  .claude/skills/ledger/SKILL.md
  .claude/skills/end/SKILL.md
  .claude/agents/check-engine.md
  .claude/agents/check-single-source-of-truth.md
  projects/forge/10-intent.md#POS.1090
  projects/forge/10-intent.md#POS.1070
  projects/forge/10-intent.md#POS.1050
  projects/forge/10-intent.md#POS.1190
  projects/forge/40-solution-design.md#SOL.0100
  projects/forge/40-solution-design.md#SOL.0110
- links:
  `docs/extend/how-a-change-is-made.md`: the chain the change goes through.
  `docs/about/how-the-rules-are-held.md`: why the guard is conduct and not a field of the harness.
  `docs/reference/commands.md`: the commands that exist today.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no skill body copied; no harness detail beyond what the solution design states; nothing of POS.1050 beyond the naming rule; no span of dates the design gives for the dropped field; nothing of POS.1090 on web access; no row of the table copied beyond one as the model of its shape.
- made: derived
- evidence: SOL.0100 gives the skill shape and the quoted hint; SOL.0110 that no command carries the harness field, that every skill is model-invocable and that a guarded command starts on the principal's word through the Skill tool; POS.1090 the criterion of a guarded command, the guard as conduct and the wall on git, and why the field was dropped; POS.1070 citation over restatement; the table of commands its shape, a command with its arguments and its purpose in a line; the `ledger` and `end` skills the smallest models; the `check-engine` agent that the table of commands is verified against the skills, the `check-single-source-of-truth` agent that a restatement is a finding; POS.1050 and POS.1190 the naming rule.
- state: regenerate

### docs/extend/add-a-script.md
- title: Add a script
- line: How is a new script written so that it is portable, documented in its docstring, tested with its change and the one owner of its facts?
- kind: how-to
- reader: extender
- says: An add page: a script is Python 3.8 or newer, run as `python scripts/<name>.py`, with its help in its module docstring, its header, which owns its facts and which the commands cite. The header of a command has one shape: it opens `<name>.py - <what it is for>`, the first sentence naming the jobs the script does and not its way, since that sentence is the script's row in the index of the scripts; then `SYNOPSIS` with every option the parser takes, `WHAT IT DOES` opening with the line `Writes:` (what the script writes, or `nothing`), `WHAT IT NEEDS`, and `EXAMPLES` last, any further section between them; an example names no project of an instance; the parser is made by the shared module's parser so that `--help` prints the header; the header of a module is free. Rules: nothing Windows-only, `pathlib`, `subprocess` with argument lists, external tools resolved from PATH and never installed, colour only on a terminal, examples free of platform paths, no URL and no identity; a script that takes a project takes it by its slug or by the path of its directory through the one resolver of the shared module, so that a copy in a temporary directory is reached by a path. The scripts are written to run unchanged on Linux and macOS, and the tests run in CI on Linux and Windows at every push; nothing has run on macOS, so a new script is written to the rule. What several scripts share lives in one module beside them, five today: `forge_repos.py`, `forge_tools.py`, `forge_docs.py`, `docs_map.py`, `forge_check.py`, each with the scripts it serves in one clause. A script's working files go to the engine's working folder `tmp/`, never to the system's temporary directory. A new script, or a changed first sentence, is written into the index of the scripts in the same round by `python scripts/forge-scripts.py --write`, never by hand; `python scripts/forge-scripts.py` lists the scripts and names every header out of shape, and `python scripts/forge-scripts.py <name>` prints one header; its governing rule stands in `CLAUDE.md` where it has one. A script is changed with its test: one test file per concern in `tests/`, run by `/test`, using what the tests share (a script with a hyphen in its name loaded as a module without its main, a script run as the forge runs it, a copy of the fixture, git with an empty global configuration, the copy as a repository with a bare origin and a second clone); a script that calls an external tool is tested for its failure without the tool, naming the tool and how it is installed; never a test on a live repository. Prove it: `/test`, among whose tests one fails where the index and the headers differ and one holds the shape of the headers; `/check engine`, which verifies that every file in `scripts/` has its row in the index or stands among its modules and that nothing named there is missing on disk. Recorded and released as any change, the release running the tests first. One worked example: a generic header and the test that goes with it, in words.
- inputs:
  CLAUDE.md#Portability
  .claude/reference/repository-layout.md
  .claude/reference/scripts.md
  scripts/forge-scripts.py
  scripts/forge-status.py
  scripts/forge_repos.py
  .claude/agents/check-engine.md
  .claude/skills/test/SKILL.md
  pytest.ini
  projects/forge/10-intent.md#POS.0830
  projects/forge/10-intent.md#POS.1900
  projects/forge/10-intent.md#POS.1930
  projects/forge/10-intent.md#POS.1950
  projects/forge/40-solution-design.md#SOL.0620
  projects/forge/40-solution-design.md#SOL.0890
  projects/forge/40-solution-design.md#SOL.0900
  projects/forge/40-solution-design.md#SOL.1050
- links:
  `docs/extend/how-a-change-is-made.md`: proving, recording and releasing the change.
  `docs/use/run-the-tests.md`: running the tests.
  `docs/about/the-tests.md`: what the tests cover and what the fixture is.
  `docs/reference/scripts.md`: the scripts that exist, the index made from their headers.
  `docs/about/how-the-rules-are-held.md`: why a script is found through one page made from the headers.
  `docs/about/persistence-in-git.md`: why the scripts are the only door.
  `docs/extend/add-an-engine.md`: a row of the engine script, which needs no script of its own.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no claim of a run on macOS and none on Linux beyond what CLAUDE.md, Portability, and POS.0830 say; no issue, pull request or user the intent cites for the run on Linux; no instance path; no mention of PowerShell; no script body; nothing of SOL.0620 beyond how the scripts are written and what they share; no date; no count of tests or cases; no content of a test file beyond the names of what the tests share; no sections of a header beyond those the design names and `forge-scripts.py`'s header checks; no thread, research note or date the design cites for the shape of the headers; no name of a test file.
- made: derived
- evidence: CLAUDE.md, Portability gives the writing rules, the five shared modules and the tests in CI; the layout of the engine's root the comment on `scripts/`, which names the index made from the headers, and `tests/`; `forge-scripts.py`'s header the shape it checks, the `--write` form, the bare listing that names headers out of shape and the one-header form; the index page itself that it is made by the script and never edited by hand; SOL.1050 that the index is written again in the round that adds a script or changes a first sentence and that a test fails where page and headers differ; POS.0830 the reason and that nothing has run on macOS; SOL.0620 how the scripts are written, the shape of a command's header with its first sentence, its four sections and the `Writes:` line, the parser that prints the header, that the shape is held by a test, which scripts each module serves and the slug or the path through one resolver; POS.1950 the slug or the path with its reason; POS.1900 and SOL.0890 that `tmp/` is the one working folder and why it is chosen over the system's temporary directory; POS.1930 that a script is changed with its test, what is tested for a tool it calls and never a live repository; SOL.0900 what the tests share, one file per concern and the release's step; `pytest.ini` the test path and the import path; the test skill the command; `forge-status.py` the smallest model of a docstring, `forge_repos.py` of a shared module and the one resolver; the `check-engine` agent's clause that scripts on disk are verified against the index of the scripts, a script's governing rule standing in CLAUDE.md where it has one.
- state: regenerate

### docs/extend/add-an-engine.md
- title: Add an engine
- line: How is a model of another family added as one row of the engine table, and how is the row proved?
- kind: how-to
- reader: extender
- says: An add page. An engine is one row of the engine table of `scripts/forge-engine.py` and its pair in `COMMANDS`: one function that builds the engine's command line and one that reads its envelope. The row holds the engine's command-line tool in its one-shot, non-interactive shape (the prompt, the packet folder added as the workspace, the JSON envelope asked for, a time limit, and where it has them the model, the effort, a schema, the sandbox and the flag that approves every tool call); the fields of its envelope the script reads (a status that says success, a non-empty response, the usage) and whether the model is in it; a version floor where a bug is known. The script writes a per-run profile in the engine's own settings shape with the web allowed and the forge's tree, the shell and every write denied; the settings path of the profile is written for the first engine and moves into its row when a second engine comes. The forge names engines and tiers, never models or versions, so that a name always means the newest of its kind; it carries no key or account: the login is the user's, made once in the engine's own tool, and how the tool is installed and signed in is the tool's own documentation's. The row's name is what `/research --deep --engine <name>` takes. Prove it: a trial of the engine alone with `--no-profile` on a scratch packet under `tmp/research/`, which is a trial and never a research; then a run with the profile, `python scripts/forge-engine.py <name> --packet tmp/research/<run>/<card> --out tmp/research/<run>/<card>/<name>.md --allow-all --sandbox`, with a check that the profile's deny rules hold; then `/research --deep --engine <name> <topic>` on a real question. Recorded and released as any change. One worked example with `<name>`.
- inputs:
  scripts/forge-engine.py
  .claude/skills/research/SKILL.md
  projects/forge/10-intent.md#POS.1880
  projects/forge/40-solution-design.md#SOL.0870
- links:
  `docs/extend/how-a-change-is-made.md`: proving, recording and releasing the change.
  `docs/about/another-model-family.md`: what the link to another engine is and why it is a command-line tool.
  `docs/reference/scripts.md`: the engine script, its flags and exit codes.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no script body beyond the names the header and the design give (`ENGINES`, `COMMANDS`); no row invented beyond the one the header shows; no flag of another vendor's tool; no vendor, product or model family named beyond the row `antigravity` and its tool `agy`; no date or probe; no path of the user's settings file or of the profile; no packet path of the forge project's research; no check named as the proof, since no check verifies a row of the table.
- made: derived
- evidence: the script's header gives the table (one row each, a new engine a row and its pair in `COMMANDS`), the shape of the one row, the envelope's fields, the version floor, the profile and the flags with `--no-profile` as a trial; SOL.0870 that the pair is one function building the command and one reading the envelope, that the profile's settings path is written for the first engine and moves into its row with a second, and the price of one settings shape per engine; the research skill that `<name>` is a row of the table and that the forge names engines, never models, and the run form of step 3 with `--allow-all --sandbox`; POS.1880 the login, no key and no configuration, the installation as the tool's own documentation's, and that the forge names engines and tiers, never versions, with the reason. The order of the proof is the writer's join of the header's trial form and the skill's run form; no check of the engine names the table.
- state: regenerate

### docs/extend/change-a-documentation-page.md
- title: Change a documentation page
- line: How do you change what a page says, which pages exist, or what the check refuses, without editing a page?
- kind: how-to
- reader: extender
- says: A page is never edited by hand, because the next run of `/document` writes it again from its owners and the mend is gone; what is wrong is mended in the file that owns the matter and the page regenerated. Finding the owner: the page's front-matter lists its inputs. To change what a page says: change the owning file and run `/document`, which remakes only the pages whose inputs, entry or generating rule changed. To change the shape every page has, or what kind of content a page of each kind carries: the writer's definition and the documentation contract are hashed with the inputs, their whitespace normalised so that a re-wrap regenerates nothing. To change which pages exist or who reads it: the map is written by the planner from the target at every run, the readers and the outline are the planner's definition and a position of the forge intent. A fact a page needs and no file owns is reported under Unowned; the readme skeleton's "Pinned facts (not rendered)" is that home. What a run cannot place, an unowned fact, a disagreement of the map and an owner, a reason a page wants and no file records, is filed by the run as a check's report in `reviews/` and settled by walkthrough, the mend landing in the owner. What the check refuses. An agent's definition is loaded once per session. One worked example: one invented fix traced through.
- inputs:
  .claude/skills/document/SKILL.md
  .claude/skills/docs-contract/SKILL.md
  .claude/agents/docs-planner.md
  .claude/agents/docs-writer.md
  scripts/docs-state.py
  scripts/docs-check.py
  templates/recipe-readme.md#Pinned facts (not rendered)
  projects/forge/10-intent.md#POS.1450
- links:
  `docs/use/generate-the-documentation.md`: running the command.
  `docs/reference/documentation-map.md`: the fields of an entry and of a page's front-matter.
  `docs/extend/how-a-change-is-made.md`: the chain a change of the forge goes through.
  `docs/use/check-conformance.md`: how a report's findings are settled by walkthrough.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no model name; no agent text as an instruction to Claude; no address; no page named as an example that may not exist; no instance fact; nothing of the check script's `--file` mode; nothing of POS.1450 beyond why a page is never mended by hand and what the run files.
- made: derived
- evidence: the `/document` skill gives "mended in the file that owns the matter", the state computed from the inputs, the twice-failing page, the report of the run filed in `reviews/` and the harness note; the contract what must never reach a page and the kinds of a page; the writer the page's front-matter; the planner that the map is written from the target at every run and Unowned; the state script's docstring the parts and the generator hashed with its whitespace normalised; the check script's docstring what it looks for; the readme skeleton's comment the home of pinned facts; POS.1450 why a page is never mended by hand and that what a run cannot place is a finding of the run.
- state: regenerate

## reference

### docs/reference/commands.md
- title: Commands
- line: Every command with its signature, purpose and arguments.
- kind: reference
- reader: user, extender, evaluator
- says: A roster page: one overview table first (command, purpose, arguments, the skill file), then one entry per command in the order of the table of commands, `.claude/reference/commands.md`: the row's signature and purpose, the skill's `description` and `argument-hint`; `/new-reviewer` with its three kinds, `/github` with its two forms (bare, a number), `/save` with `-F`, `/thread` with its three forms (bare, a text, an ID), `/work`, `/research` with its two depths and `--engine`, `/release` with `--auto`, `/pull`, `/end`, `/history`, `/test` with its pytest arguments, `/migrate` with `--comments` and `--blocker`, and `/man` and `/manual` with their three arguments (a command, a method, a question in free words) included. One line below the table: a command that writes starts on the principal's word, as every command's page says.
- inputs:
  .claude/reference/commands.md
  .claude/skills/setup/SKILL.md
  .claude/skills/new-project/SKILL.md
  .claude/skills/new-artefact/SKILL.md
  .claude/skills/new-reviewer/SKILL.md
  .claude/skills/github/SKILL.md
  .claude/skills/import-project/SKILL.md
  .claude/skills/forge/SKILL.md
  .claude/skills/ingest/SKILL.md
  .claude/skills/render/SKILL.md
  .claude/skills/publish/SKILL.md
  .claude/skills/document/SKILL.md
  .claude/skills/recipe/SKILL.md
  .claude/skills/thread/SKILL.md
  .claude/skills/work/SKILL.md
  .claude/skills/critique/SKILL.md
  .claude/skills/challenge/SKILL.md
  .claude/skills/research/SKILL.md
  .claude/skills/ledger/SKILL.md
  .claude/skills/history/SKILL.md
  .claude/skills/check/SKILL.md
  .claude/skills/test/SKILL.md
  .claude/skills/save/SKILL.md
  .claude/skills/release/SKILL.md
  .claude/skills/pull/SKILL.md
  .claude/skills/end/SKILL.md
  .claude/skills/spinoff/SKILL.md
  .claude/skills/migrate/SKILL.md
  .claude/skills/man/SKILL.md
  .claude/skills/manual/SKILL.md
- links:
  `docs/use/look-up-a-command.md`: the same, printed in the session by `/man`, which also answers a need said in free words.
  `docs/extend/add-a-command.md`: adding a command of one's own, and how a command that writes waits for the principal's word.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no procedure of any command; no explanation; no column that no owner states, a guard field among them.
- made: mirrored
- state: regenerate

### docs/reference/artefacts.md
- title: Artefacts
- line: The artefacts of today's chain, one row per definition, with template, inputs, prefixes and command.
- kind: reference
- reader: user, extender, evaluator
- says: A roster page: one overview table first, then one row per definition in `.claude/skills/forge/states/` in the order of the file numbers (brief, intent, assignment, BRD, user stories, solution design): the artefact's file, its `description`, its template, its inputs (Target and Inputs blocks, the BRD's roster of areas as the definition names it, a library document of the instance cited by path; the stories' parent the BRD or, for a small change on the principal's word, the intent), the prefixes of its items, and the command that works it. One line below: a layer a project does not have is not missing.
- inputs:
  .claude/skills/forge/states/brief.md
  .claude/skills/forge/states/intent.md
  .claude/skills/forge/states/assignment.md
  .claude/skills/forge/states/brd.md
  .claude/skills/forge/states/user-stories.md
  .claude/skills/forge/states/solution-design.md
  .claude/reference/id-prefixes.md
  .claude/skills/forge/SKILL.md
- links:
  `docs/about/the-document-chain.md`: why the listing of that directory is the one list.
  `docs/about/the-brd.md`: what the BRD holds and why.
  `docs/about/the-user-stories.md`: what the stories hold and why.
  `docs/reference/id-scheme.md`: the table of prefixes, each with what it means and where its items live.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no Aim, Partner, Map or Course text; no explanation; no library path or company of an instance; no thread number from a definition's Inputs; nothing of the `/forge` skill beyond the command that works an artefact and that a layer a project does not have is not reported as missing.
- made: mirrored
- state: keep

### docs/reference/critic-lenses.md
- title: Critic lenses
- line: The critic lenses of today and what each reads and goes after.
- kind: reference
- reader: user, extender
- says: A roster page: one overview table first (name, what it is for, when it fits, where it lives, the fit taken from the `description` as the roster says it), then one entry per `.claude/agents/critic-*.md`: the lens name, its `description`, and its Lens section, as `/man critique` prints them.
- inputs:
  .claude/agents/critic-clarity.md
  .claude/agents/critic-essence.md
  .claude/skills/critique/SKILL.md
- links:
  `docs/use/critique-the-documents.md`: running a lens.
  `docs/extend/add-a-critic-lens.md`: adding a lens.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no contract text; no explanation; nothing of the critique skill beyond that the roster is the scan of the files and the fit is each description's.
- made: mirrored
- state: keep

### docs/reference/challenger-personas.md
- title: Challenger personas
- line: The challenger personas of today and what each hunts.
- kind: reference
- reader: user, extender
- says: A roster page: one overview table first (name, what it is for, when it fits, where it lives, the fit taken from the `description` as the roster says it), then one entry per `.claude/agents/challenger-*.md` (`architect`, `business-analyst`, `cto`): the persona name, its `description`, and its Lens section, as `/man challenge` prints them.
- inputs:
  .claude/agents/challenger-cto.md
  .claude/agents/challenger-architect.md
  .claude/agents/challenger-business-analyst.md
  .claude/skills/challenge/SKILL.md
- links:
  `docs/use/challenge-the-thinking.md`: running a persona.
  `docs/extend/add-a-challenger-persona.md`: adding a persona.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no contract text; no explanation; nothing of the challenge skill beyond that the roster is the scan of the files and the fit is each description's.
- made: mirrored
- state: keep

### docs/reference/checks.md
- title: Checks
- line: The checks of today, what each verifies, its cost, and which a save and a release run.
- kind: reference
- reader: user, extender
- says: A roster page: one overview table first (name, what it is for, when it fits where the `description` says it, where it lives), then one entry per `.claude/agents/check-*.md` (`boundary`, `brd`, `engine`, `history`, `light`, `project`, `single-source-of-truth`, `user-stories`): the check name, its `description`, and its Lens section (what it reads, what it verifies with the owner of each rule, its cost), as `/man check` prints them, with the model its front-matter names, `inherit` being the session's; one line on which a save and a release run, from the two skills.
- inputs:
  .claude/agents/check-light.md
  .claude/agents/check-project.md
  .claude/agents/check-engine.md
  .claude/agents/check-history.md
  .claude/agents/check-boundary.md
  .claude/agents/check-single-source-of-truth.md
  .claude/agents/check-brd.md
  .claude/agents/check-user-stories.md
  .claude/skills/save/SKILL.md
  .claude/skills/release/SKILL.md
- links:
  `docs/use/check-conformance.md`: running a check.
  `docs/extend/add-a-check.md`: adding a check.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no contract text; no explanation; nothing of the save and release skills beyond which checks each runs; no position or thread ID from a Lens.
- made: mirrored
- state: regenerate

### docs/reference/recipe-genres.md
- title: Recipe genres
- line: The genres of `/recipe` with their skeletons, outputs and checklists in full.
- kind: reference
- reader: user, extender
- says: A roster page: one overview table first (name, what it is for, where it lives; no column for when it fits, which the genre files do not state), then one entry per `.claude/skills/recipe/genres/*.md` (`presentation`, `readme`, `release-notes`, `screenplay`, `user-stories-export`): the genre, its `description`, its skeleton and output, and its elicitation checklist in full, as `/man recipe` prints them; the shared closing once.
- inputs:
  .claude/skills/recipe/genres/presentation.md
  .claude/skills/recipe/genres/readme.md
  .claude/skills/recipe/genres/release-notes.md
  .claude/skills/recipe/genres/screenplay.md
  .claude/skills/recipe/genres/user-stories-export.md
  .claude/skills/recipe/SKILL.md
- links:
  `docs/use/compose-a-recipe.md`: composing through a genre.
  `docs/use/make-a-video-from-a-recipe.md`: the screenplay genre from recipe to played file.
  `docs/use/write-user-stories.md`: the stories the export genre renders.
  `docs/extend/add-a-recipe-genre.md`: adding a genre.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no skeleton reproduced; no explanation; not the parenthesis of the release-notes genre that the forge's own recipe reads the intent alone; no product name of a wiki or a tracker; no source file of the forge project named.
- made: mirrored
- state: regenerate

### docs/reference/id-scheme.md
- title: ID scheme
- line: The format, the numbering rules and the prefix table, exactly.
- kind: reference
- reader: user, extender, evaluator
- says: The format `PREFIX.NNNN` with prefixes of two or three letters, the fifth digit beyond 9999 and the numeric sort, the rule that IDs are global and stable with its one exception (two items with one number, the younger renumbered with a record), the numbering rules, as the ID scheme of `CLAUDE.md` has them; then the prefix table with meaning and where each lives (threads in `threads/`, one file per thread; BR, UC, DEP and NFR in the BRD; US in the user stories), as the table of `.claude/reference/id-prefixes.md` has it, every row, and that `/new-artefact` writes the row of a new prefix there.
- inputs:
  CLAUDE.md#ID scheme
  .claude/reference/id-prefixes.md
- links:
  `docs/about/stable-ids.md`: why IDs are never renumbered, and how the one exception is settled.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no explanation; no example from a project; no position ID from the text (the bracketed IDs are left out).
- made: mirrored
- state: keep

### docs/reference/versioning-and-front-matter.md
- title: Versioning and front-matter
- line: The version scheme and the header fields of an artefact, a brief, a recipe, a work specification and an index, exactly.
- kind: reference
- reader: user, extender, evaluator
- says: The version scheme; the rule that a header carries nothing that changes with a round, the date and the last change computed from the history; the header fields of an artefact (`version`, `status`, `project`, `audience`; a BRD and the user stories add `parent:`), of a brief (`project`, `title`, `author`, `version`, `status`), of a recipe (`version` and no status, an integer only on the principal's word, optional `output:` and `languages:`), of a work specification (`file:`), of a resource index (`directory`); the status rule; the companion's file name, as `CLAUDE.md` and the templates have them.
- inputs:
  CLAUDE.md#Versioning & status
  templates/intent.md
  templates/brief.md
  templates/brd.md
  templates/user-stories.md
  templates/recipe.md
  templates/work.md
  templates/index.md
- links:
  `docs/reference/history-companion.md`: the record's shape, and the archive of a history written before the log.
  `docs/about/versioning-and-history.md`: why.
  `docs/reference/research-bundle.md`: the front-matter of a research note and plan, which carry no version.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no explanation; no example values from a project; no author value.
- made: mirrored
- state: regenerate

### docs/reference/history-companion.md
- title: History companion
- line: The shape of `<file>.history.md`, record by record, exactly.
- kind: reference
- reader: user, extender
- says: The shape of `<file>.history.md` as `templates/history.md` owns it: the front-matter, the record line with its fields in order, the five kinds, what the subject may be, when a field is left out, `Was` last, the two records at a document's birth; the records of state (the mining of a brief, a finding or a challenge settled, a work product's state) and that they do not raise the version; that `rejected`, `parked` and `obsolete` are a decision's verdict, never a record; that a record is appended at the end of the file through `python scripts/forge-record.py`, never by an edit, as `CLAUDE.md` has it; and the archive beside it, `<file>.history.archive.md`, a history table from before the log, immutable, as the layout of a project has it.
- inputs:
  templates/history.md
  CLAUDE.md#Versioning & status
  .claude/reference/project-layout.md
- links:
  `docs/reference/versioning-and-front-matter.md`: the fields the companion feeds.
  `docs/use/read-the-history-of-an-item.md`: reading one item's records by command.
  `docs/reference/scripts.md`: the record script, its two forms and what it refuses.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no record from a project; no explanation; nothing of the layout beyond the two file names of a history and its archive with their comments; no option of the record script.
- made: mirrored
- state: regenerate

### docs/reference/requirement-style.md
- title: Requirement style and Story style
- line: The rule set of the items of an assignment, the stricter one of a BRD, and the Story style of the user stories, exactly.
- kind: reference
- reader: user, extender
- says: The rule set as the Requirement style of the assignment's definition has it, the obligation in the indicative with shall and shall not in English and the language's own verb elsewhere among it; then the rules the BRD's definition makes stricter for its items, as that Requirement style has them; then the Story style of the user stories' definition, rule by rule, as it has them, the mark of blocking of an open question among both.
- inputs:
  .claude/skills/forge/states/assignment.md#Requirement style
  .claude/skills/forge/states/brd.md#Requirement style
  .claude/skills/forge/states/user-stories.md#Story style
- links:
  `docs/about/the-assignment.md`: why the items of an assignment are written so.
  `docs/about/the-brd.md`: why the items of a BRD are written so.
  `docs/about/the-user-stories.md`: why a story is shaped so.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no example item beyond the generic use-case step the BRD's style quotes and the generic criterion the Story style quotes; no explanation; no position ID from the text.
- made: mirrored
- state: keep

### docs/reference/document-kinds.md
- title: Document kinds
- line: The table of document kinds, verbatim, with the files that have no kind and the wrapping rule.
- kind: reference
- reader: user, extender, evaluator
- says: The table of document kinds of `CLAUDE.md`, verbatim, six columns and every row, the ledger, the project file, the thread, the map, the work kind and the research with its bundle among them; one line each on the three files that have no kind and are read as no document (a file of `tmp/`, the player page of `docs/videos/`, the principal's own file in `renders/` or `published/`), and on the wrapping rule.
- inputs:
  CLAUDE.md#Document kinds
- links:
  `docs/about/documents-and-records.md`: why the kinds exist.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no explanation; no position ID from the table's cells or the text (the bracketed IDs are left out).
- made: mirrored
- state: keep

### docs/reference/ledger.md
- title: Ledger
- line: The ledger's header, tables, columns, state words and reports, exactly, with where each column is read from.
- kind: reference
- reader: user, extender
- says: The ledger as `templates/ledger.md` owns it: the header (the slug and the day it was made, the kind and the language echoed from the project file); every table with its columns (Briefs, Documents, Renders, Published, Work, Sources, Dependencies, Research, Findings, Challenges) and, for each, which header, record, field or report its columns are read from, a research bundle read by its head; the state words of briefs, published files, work products, findings and challenges; the row of the documentation index in Renders; the rule of Waiting on principal, the open threads first, those something waits on, then by priority, then the open questions, the unowned and the blocking first; the Reports section with its three reports and the `unparsed:` header line; which tables a library keeps; `ledger.archive.md` read for items without a newer record. That it is made by `python scripts/forge-ledger.py <slug>`, or by the path of a project's directory, and never kept in git.
- inputs:
  templates/ledger.md
  CLAUDE.md#Ledger
  scripts/forge-ledger.py
- links:
  `docs/use/see-where-a-project-stands.md`: reading the ledger through `/ledger`.
  `docs/about/the-ledger.md`: why the ledger is made from the records.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no row from a project; no explanation; no slug from the script's examples.
- made: mirrored
- state: regenerate

### docs/reference/render-provenance.md
- title: Render provenance
- line: The provenance block every render opens with, the definition of stale, the published companion, and where the files land.
- kind: reference
- reader: user, extender
- says: The YAML front-matter every render opens with, verbatim as `/render` step 5 gives it, with `language:` and `translated_from:` for a render in several languages, and the one definition of a stale render; the file places (`renders/<recipe>.md`, `renders/<recipe>.<lang>.md`, or the recipe's `output:`, a leading slash the engine root), the plain file beside the render or in the engine's `docs/videos/` for a screenplay's player file, a picture at `renders/<recipe>.png` beside a render that carries the provenance and a link to it; the `published/` place and the companion `published/<recipe>.md` with its fields as `/publish` step 6 gives them; the state `current | stale` the ledger computes for a published file.
- inputs:
  .claude/skills/render/SKILL.md
  .claude/skills/publish/SKILL.md
  templates/recipe.md
  templates/ledger.md#Published
- links:
  `docs/use/render-an-output.md`: the command.
  `docs/use/publish-a-designed-file.md`: the command that writes the companion.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no explanation; no example from a project; nothing of the scan a render passes; nothing of the recipe skeleton beyond the two optional header fields and the formats its Format section names.
- made: mirrored
- state: keep

### docs/reference/research-bundle.md
- title: Research note and bundle
- line: The places, the front-matter and the sections of a research note, of a research bundle and of its plan, exactly.
- kind: reference
- reader: user, extender
- says: Where a research lands, as the research skill's Target has it: a bundle `research/YYYY-MM-DD-<topic>/` with `00-plan.md` at its head and one note per card per engine, `<card>.<engine>.md`, one entry in `research/00-INDEX.md` for the bundle; a research of one card on one engine a single note `research/YYYY-MM-DD-<topic>.md`; immutable from the filing of the synthesis; English. The plan's front-matter (`date`, `project`, `topic`, `status` draft then immutable, `engines`, `derived_from`) and its sections in order (Summary; Plan with Purpose, Perspectives, Assumptions, Left out, Cards, Agents, the second engine's review; Deviations from the plan; Synthesis with Completeness card by card, Answers side by side, Unexpected gathered, Not found gathered, Claude's view; Notes), and the six fields of a card. The note's front-matter (`date`, `project`, `topic`, `status`, `engine`, `model`, `usage`, `run`, `derived_from`) and its sections in order (In short, Question, Key findings with their epistemic status words, Unexpected, Not found, Options, Relevance to this project, Sources with the fields of a source, Opened and not used, Search record). The research entry of the resource index. The working files of a run under `tmp/research/<run>/`, which are no source of truth.
- inputs:
  .claude/skills/research/SKILL.md#Target
  templates/research-plan.md
  templates/research.md
  templates/index.md
- links:
  `docs/use/research-a-topic.md`: the command that makes them.
  `docs/about/the-research.md`: why a plan comes first and what the sections are for.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no explanation; no note, bundle or topic of a project; no skeleton reproduced whole; no position ID from the comments; no vendor or model family beyond the engine words the skeletons show.
- made: mirrored
- state: keep

### docs/reference/documentation-map.md
- title: Documentation map
- line: The fields of the map, of a writer's task, of a page's front-matter and of the index, exactly.
- kind: reference
- reader: extender
- says: The shape of the map `docs-map.md` as its skeleton, the planner, the writer and the scripts own it: the front-matter (`target`, `owner`; the previous map taken from git, never named in the header); the heading; the `## Paths` section, which comes first; one section per section of the outline, in each one entry with the fields in order (`title`, `line`, `kind`, `reader`, `says`, `inputs` with a part named after `#`, a section by its heading, an item by its ID or a block by its bold label, `links`, `must-not`, `made`, `evidence`, `state`); then Unowned and Did not fit. The task file. The page's front-matter and shape. The index: derived from the map, with the intent's version.
- inputs:
  templates/docs-map.md
  .claude/agents/docs-planner.md#The map
  .claude/agents/docs-writer.md#The shape
  scripts/docs_map.py
  scripts/docs-state.py
  scripts/docs-index.py
- links:
  `docs/about/the-documentation.md`: what the map and the pages are for.
  `docs/extend/change-a-documentation-page.md`: changing a page through its owners.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no entry of the engine's map quoted; no explanation; no model name; nothing of the agents' conduct beyond the shapes.
- made: mirrored
- state: regenerate

### docs/reference/verdict-words.md
- title: Verdict words
- line: The words and letters the principal types in a walkthrough or at a step that needs his word, exactly.
- kind: reference
- reader: user
- says: The words and what each does, as the walkthrough skill owns them: the verdict line `(a)ccept / (m)odify / (q)uestion / (r)eject / (p)ark` and the single letters `a`, `m`, `q`, `r`, `p` as a whole message; that every step needing the principal's consent and every question of Claude's that asks him to decide closes with the same line, with Claude's recommendation as what `accept` means, a yes that carries a question being `question`, and only a question for information Claude lacks closing without it; `obsolete`; `write`; `??`; a closing word such as "done" for a thought sent in pieces; that no other word of the forge has a letter and every command is typed in full.
- inputs:
  .claude/skills/walkthrough/SKILL.md
  CLAUDE.md#Working methods
- links:
  `docs/use/walk-through-a-list.md`: the procedure the words belong to.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no explanation; no reason; nothing of the Working methods beyond `??`, `write`, the verdict line of Step by step and the closing word of In pieces.
- made: mirrored
- state: keep

### docs/reference/repository-layout.md
- title: Repository layout
- line: The layout of the engine root, a thought project and a library, file by file.
- kind: reference
- reader: user, extender, evaluator
- says: Two blocks, each in full and each comment kept as a fact. First the root of the engine, file by file, as `.claude/reference/repository-layout.md` has it: the core and the instance file, the renders of the root, the two fixed files (the security policy, the code of conduct), `docs/` with `docs/videos/` and `docs/articles/`, the logo, the licence, `.gitattributes`, `.gitignore`, `.mailmap`, `scripts/` with the scripts and their shared modules, each script listed not here but in the index of the scripts made from their headers (one clause, link), `tests/` with its fixture, `pytest.ini`, the CI workflow, `tmp/`, `.claude/` with its skills, agents, reference files (the table of commands, the table of prefixes, the index of the scripts, the two layouts) and settings, `templates/` and `projects/`; the entries of the root that carry a rule as `CLAUDE.md`, Repository layout, has them: the two fixed files, `tmp/` the working folder, `templates/`, and `projects/`, gitignored but for its README, every project a repository of its own and the forge's own project among them. Then the layout of a project as `.claude/reference/project-layout.md` has it: a thought project with its own repository, its project file, `.gitattributes`, `.gitignore` from its template, the trunk and the layers, `threads/`, the briefs, the history companion and its archive, `decisions.md`, the ledger and `ledger.archive.md`, the resource indexes and bundles, the recipes, the two every thought project carries among them, the renders per language, the plain files, a picture, `renders/state.md`, the published files and their companions, the principal's own files in `renders/` and `published/`, `work/`, the reports of the reviewers and the checks, and research as single notes or bundles with their plan; and a library.
- inputs:
  .claude/reference/repository-layout.md
  .claude/reference/project-layout.md
  CLAUDE.md#Repository layout
- links:
  `docs/about/projects-and-the-engine.md`: why projects are repositories of their own, the forge's own among them.
  `docs/reference/scripts.md`: every script with what it is for, the index the layout points at.
  `docs/about/the-security-policy-and-the-code-of-conduct.md`: the two fixed files of the root, explained.
  `docs/about/the-tests.md`: the tests and their fixture, explained.
  `docs/extend/what-it-is-made-of.md`: the same files as a table, each with when it is loaded.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no explanation; no value of an instance file; no name or e-mail of the mailmap's content; no position, design ID or thread number from the comments; no brief named from the comments; no list of the scripts, which the layout leaves to the index.
- made: mirrored
- state: regenerate

### docs/reference/scripts.md
- title: Scripts
- line: Every script with its synopsis, options, forms and what it needs.
- kind: reference
- reader: user, extender
- says: A roster page: one overview table first, as the index of the scripts (`.claude/reference/scripts.md`) has it, one row per command with its name and the first sentence of its header, and below it the shared modules by name; one sentence that the index is made from the headers by `python scripts/forge-scripts.py --write` and never edited by hand, that `python scripts/forge-scripts.py <name>` prints one script's whole header without running it, and that a script is run as `python scripts/<name>.py`; then one entry per file in `scripts/` from its module docstring: what it does, its synopsis and options, its forms, what it needs installed, where its output lands, and the command it serves only where its own docstring names one; that every script that takes a project takes it by its slug or by the path of its directory, and that in the git scripts the word `forge` names the whole, the engine and the forge's own project where it is cloned beside it; for `forge-save.py` the rebase only where the histories diverged, a branch merely ahead pushed as it stands, the conflict left standing, the refusal of a standing rebase or merge the message through `-m` or from a file through `-F`, both refused at once, and the one the script makes of the files, and, with `forge`, two commits with one message and the tag on both under one name; for `forge-ci.py` how what GitHub ran on the origin's head ended, `--wait` and `--limit`, and that it ends green whatever the jobs did; for `forge-github.py` its two operations, `read` with `-o` and `reply` with `-F` and `--dry-run`, `--project`, and what it refuses; for `forge-statusline.py` the two lines it prints, `--on`, `--replace`, `--off` and `--settings`; for `forge-status.py` the registration of the merge driver `ours`, a rebase or merge in progress, a repository-local identity reported as a fact and, with `--remote`, the state against the origin, no upstream and unreachable among its words, the `github:` lines of what waits on GitHub through `gh`, or the line saying it could not read and why, and the `ci:` lines of how what GitHub ran ended; for `forge-pull.py` the look before the pull, the fast-forward alone, the refusals and a repository it could not reach said and left; for `forge-clone.py` the facts it reports and the hint it prints where git resolves no identity; for `forge-branch.py` that `forge` switches both repositories together; for `forge-config.py` its bare form, `--register` with `--zdiff3`, `--guard` with `--unset-identity`, `--identity` with `--replace`, and git 2.36 or newer; for `forge-check.py` the mechanical clauses of the light check run as a program, `light <slug>` with `--out`, its report in the check contract's shape with a section of what it leaves to reading; for `forge-ledger.py` the ledger it writes and its `--out` form; for `forge-record.py` its two forms, `history` for one record appended to a document's companion and `decision` for one decision appended to `decisions.md`, each at the end of the file and nowhere else, the author read from the instance file, what it refuses, `--instance` and `--dry-run`; for `forge-migrate.py` the dry run, `--apply` and `--undo`, the marks, the refusals, a project outside git and the two steps `--comments` and `--blocker`; for `forge-history.py` what it gathers for one item and `--full`; for `forge-report.py` the name it completes; for `forge-engine.py` the engine table with its one row, a new engine being a row and its pair in `COMMANDS`, the packet folder, the per-run profile, the verified read-only folder, the envelope, the flags (`--model`, `--effort`, `--timeout`, `--schema`, `--allow-all`, `--sandbox`, `--no-profile`, `--prompt`) and the exit codes; for `forge-cite.py` the four states of a URL, `--out`, `--timeout`, `--independence` and the exit codes; for `forge-scripts.py` its three forms (bare, a name, `--write`), that it reads the scripts' text and runs none, the shape of a header it names as out of shape, and its exit codes; for `doc2md.py` the formats it converts, the web address it downloads into the engine's `tmp/` with `--name`, following no link, and the tool it needs; for `md2pptx.py` and `md2docx.py` the two engines; for `md2video.py` the two formats, the pace, `--frame`, the section and the name of a player file, where the file lands and that it renews the player page under `docs/videos/`; for `hook-walkthrough.py` and `hook-git.py` the hook each is and what it answers, the walkthrough hook's line that points at the index of the scripts among what it prints, the git hook's `--judge` form and that its cases are a test of the suite; for the three documentation scripts their place in the run of `/document`, `docs-state.py`'s `--previous` form and the generator hashed with its whitespace normalised, `docs-index.py`'s section on the articles, and `docs-check.py`'s one-file scan; the five shared modules (`forge_repos.py`, `forge_tools.py`, `forge_docs.py`, `docs_map.py`, `forge_check.py`) each in one line. Below, the portability rule in one line, with the tests in CI on Linux and Windows, which scripts are a writing rule, and that nothing has run on macOS.
- inputs:
  .claude/reference/scripts.md
  scripts/forge-scripts.py
  scripts/forge-save.py
  scripts/forge-pull.py
  scripts/forge-status.py
  scripts/forge-ci.py
  scripts/forge-github.py
  scripts/forge-statusline.py
  scripts/forge-clone.py
  scripts/forge-branch.py
  scripts/forge-config.py
  scripts/forge-history.py
  scripts/forge-report.py
  scripts/forge-record.py
  scripts/forge-ledger.py
  scripts/forge-migrate.py
  scripts/forge-check.py
  scripts/forge_check.py
  scripts/forge-engine.py
  scripts/forge-cite.py
  scripts/forge_repos.py
  scripts/forge_docs.py
  scripts/doc2md.py
  scripts/md2pptx.py
  scripts/md2docx.py
  scripts/md2video.py
  scripts/forge_tools.py
  scripts/hook-walkthrough.py
  scripts/hook-git.py
  scripts/docs-state.py
  scripts/docs-index.py
  scripts/docs-check.py
  scripts/docs_map.py
  CLAUDE.md#Portability
  projects/forge/10-intent.md#POS.0830
- links:
  `docs/start/install.md`: installing what the scripts need.
  `docs/use/generate-the-documentation.md`: the run the documentation scripts serve.
  `docs/use/render-an-output.md`: the render that runs the conversions and the one-file scan.
  `docs/use/make-a-video-from-a-recipe.md`: the job `md2video.py` serves.
  `docs/use/read-the-history-of-an-item.md`: the command behind the history script.
  `docs/use/migrate-a-project.md`: the command behind the migration script.
  `docs/use/settle-a-conflict.md`: the step the save script leaves standing.
  `docs/use/research-a-topic.md`: the command behind the engine and the citation scripts.
  `docs/use/take-up-what-a-visitor-wrote.md`: the command behind the GitHub script.
  `docs/use/switch-on-the-status-line.md`: the status line and how it is switched on.
  `docs/use/run-the-tests.md`: the tests the scripts are changed with.
  `docs/about/versioning-and-history.md`: why a record is appended by a script and never by an edit.
  `docs/extend/add-a-script.md`: writing a script of one's own, its header and its row in the index.
  `docs/extend/add-an-engine.md`: adding a row to the engine table.
  `docs/use/register-a-source.md`: the command behind the conversion of a file or a web page.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: nothing below a docstring; no design or position ID from the index's rows (the bracketed IDs are left out); no column and no sentence on which command runs a script where the script's own docstring names none; no example path, slug, branch, report name, person's name or address of a docstring: each is replaced by `<slug>`, `<path>`, `<branch>`, `<name>` and `<email>` (`forge`, `main`, `my-idea`, `github.com` as a host placeholder and `example.com` may stand); no date, probe, thread number, plan row, design, research or brief name from a docstring; no explanation; no version tag from an example; no vendor, product or model family beyond the row `antigravity`, its tool `agy` and the rows the header names as to be added; no issue, pull request or user the intent cites for the run on Linux; nothing of POS.0830 beyond the platforms; no count of tests or cases; no letter of the migration script's steps beyond what its synopsis needs.
- made: mirrored
- state: regenerate

### docs/reference/templates.md
- title: Templates
- line: Every skeleton in `templates/`, what it is the skeleton of, and which procedure creates from it.
- kind: reference
- reader: extender
- says: A roster page: one overview table first (name, what it is for, which procedure creates from it, where it lives; no column for when it fits, which no owner states), then one entry per file in `templates/`: what it is the skeleton of, which command or procedure creates from it as its owner says it (`CLAUDE.local.md` by `/setup`; the artefacts of the chain, the intent, the assignment, the BRD, the user stories and the solution design among them, at their first version through `/forge <state>`; the artefact's definition by `/new-artefact`; the critic's, the challenger's and the check's by `/new-reviewer`; the work specification by `/work`; a thread by `/thread`; the rest as their own comment or the new-project skill names it), and its fields or sections in one line; the `<type>-definition.md` naming rule; the rule of the comments: a file made from a skeleton keeps of its comments the one line that names it, `<!-- Shape: templates/<name>.md -->`, where the skeleton has it, and none of the others; the project file's skeleton, what a project without the file is and the fixture flag it may carry; the thread's skeleton with the fields of its header and the three parts of its body; the attributes template a project's `.gitattributes` is copied from, with the three root files anchored by a leading slash; the ignore template a project's `.gitignore` is copied from as it stands (the ledger, the lock files of an open Office document, the noise of the operating systems); the BRD's skeleton with its `parent:`; the user stories' skeleton with its `parent:` and the parts of a story; the item of an open question as each skeleton has it; the export recipe's skeleton for the stories; the research note's and the research plan's skeletons; the map's skeleton; the work specification's skeleton with the `output:` line of its Making; the base recipe's skeleton with its Format section and the formats it names; the screenplay recipe's skeleton; the player page's skeleton, from which the script writes the served page; the readme skeleton's "Pinned facts (not rendered)" section; the fields of a resource index entry and of a bundle index; the decision's Verdict line.
- inputs:
  templates/CLAUDE.local.md
  templates/project.md
  templates/gitattributes
  templates/gitignore
  templates/brief.md
  templates/intent.md
  templates/thread.md
  templates/assignment.md
  templates/brd.md
  templates/user-stories.md
  templates/solution-design.md
  templates/work.md
  templates/ledger.md
  templates/decisions.md
  templates/history.md
  templates/index.md
  templates/index-bundle.md
  templates/research.md
  templates/research-plan.md
  templates/recipe.md
  templates/recipe-readme.md
  templates/recipe-release-notes.md
  templates/recipe-presentation.md
  templates/recipe-screenplay.md
  templates/recipe-user-stories-export.md
  templates/html-player.html
  templates/docs-map.md
  templates/artefact-definition.md
  templates/critic-definition.md
  templates/challenger-definition.md
  templates/check-definition.md
  .claude/skills/new-project/SKILL.md
  .claude/skills/setup/SKILL.md
  .claude/skills/forge/SKILL.md
  .claude/skills/new-artefact/SKILL.md
  .claude/skills/new-reviewer/SKILL.md
  .claude/skills/work/SKILL.md
  .claude/skills/thread/SKILL.md
  CLAUDE.md#What this workspace is
  CLAUDE.md#Document chain
  CLAUDE.md#Isolated reviewers
  CLAUDE.md#Templates
- links:
  `docs/about/open-questions.md`: how an open question is written, skeleton by skeleton.
  `docs/extend/what-it-is-made-of.md`: where the templates sit in the whole.
  `docs/reference/documentation-map.md`: the map's fields in full.
  `docs/reference/research-bundle.md`: the research note and plan in full.
  `docs/about/the-work-product.md`: the kind the work skeleton serves.
  `docs/about/the-user-stories.md`: the kind the stories' skeleton and the export skeleton serve.
  `docs/about/upgrades-and-migration.md`: why a file keeps only the line that names its template, and what holds for a file made before that rule.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no skeleton reproduced whole; no explanation; not the readme skeleton's fixed closing sentence; nothing of the player page's styles or code beyond its head comment; no position, design or decision ID from the comments; no standard named in the BRD skeleton's comments beyond the public one it names; no pull request the attributes template cites; no creating command stated where none of the inputs names one; nothing of the skills beyond which file each makes from which skeleton; no claim that every skeleton carries the line that names it, since some carry none.
- made: mirrored
- state: regenerate

### docs/reference/configuration.md
- title: Configuration
- line: The files that configure an instance and a project, and what each holds, field by field.
- kind: reference
- reader: user, extender
- says: `.claude/settings.json` (shared: `attribution` with an empty commit trailer and `sessionUrl` false; the deny rules for the two sensitive paths and for git in the other shell tool; the `UserPromptSubmit` hook running `scripts/hook-walkthrough.py` and the `PreToolUse` hook on the Bash tool running `scripts/hook-git.py`, both through `python`); `.claude/settings.local.json` (gitignored, the session model, created by `/setup`, and the `statusLine` key where the forge's status line is switched on); `CLAUDE.local.md` (gitignored: the principal by role, the conversation language and the author handle); the `.gitignore` of the engine (the instance files, `projects/*` whole but for the directory's own README, the noise of macOS, Linux and Windows, the Office lock files, the caches of Python's tools); the `.gitignore` of a project, copied from its template (the ledger, the lock files of an open Office document, the noise of the operating systems); the `.gitattributes` of the engine, its own list of the derived files at its root taken as `ours` at a merge, the three root files anchored with a leading slash, and the template a project's own is copied from (which files are taken as `ours`, the root files anchored, and which are binary); a project's file `project.md` (slug, kind, language, the fixture flag of a test fixture); `pytest.ini`, how the tests run (the test path, the scripts on the import path); the configuration outside the engine as `/setup` writes it through `scripts/forge-config.py`: the identity per host as two stanzas and an identity file beside the global file, the guard, and the registration of the merge driver `ours` with the git settings it needs, each key named.
- inputs:
  .claude/settings.json
  .gitignore
  .gitattributes
  templates/gitattributes
  templates/gitignore
  templates/project.md
  templates/CLAUDE.local.md
  pytest.ini
  .claude/skills/setup/SKILL.md
  scripts/forge-config.py
  scripts/forge-statusline.py
  projects/forge/40-solution-design.md#SOL.1030
  CLAUDE.md#What this workspace is
- links:
  `docs/start/setup.md`: the command that fills the instance files.
  `docs/about/how-the-rules-are-held.md`: why the deny rules and the hooks exist.
  `docs/about/persistence-in-git.md`: what the merge driver `ours` and the git hook are for.
  `docs/about/working-together.md`: what the attributes do at a merge.
  `docs/about/projects-and-the-engine.md`: why `projects/` is gitignored but for its README.
  `docs/about/the-tests.md`: what the test configuration serves.
  `docs/reference/glossary.md`: every term of the forge in one line.
- must-not: no value of an instance; no host, name or e-mail but placeholders; no path of a machine's global git configuration file; no explanation beyond one clause per item; nothing of the `.gitignore`'s entry for a local launcher; no mention of PowerShell beyond the deny rule's shell name; no position, design or decision ID from the comments; no merge driver of the forge's own for record files, which the forge does not have; no pull request the attributes cite; nothing of the mailmap, which carries values.
- made: mirrored
- state: regenerate

### docs/reference/glossary.md
- title: Glossary
- line: Every term of the forge in one line, with the file that defines it.
- kind: reference
- reader: user, extender, evaluator
- says: The terms in one line each, with the file that defines each: principal, recipients, Claude as cognitive extension, Claude Code, document, artefact, brief, intent, position, fact, thread, thread file, priority of a thread, rejected direction, assignment, BRD, business requirement, use case, dependency, non-functional requirement, parent of an item, roster of areas, touched area, provenance map, user story, acceptance criterion, edge case, Reference of a story, Story style, the cut, the export of the stories, solution design, layer, definition, template, the line that names a template, Map, elicitation, walkthrough, verdict, round, write, history companion, record, record of state, archive, ledger, made at read time, Waiting on principal, Reports, decision, Verdict line, source, bundle, growing bundle, extract, research, research note, research bundle, plan, card, perspective, disconfirming query, stop rule, quick and deep, synthesis, citation check, independence of engines, engine in its two senses (the forge's engine, what a user clones, the core and no project; another engine of a model family, a row of the engine table), engine and tier against model and version, second engine, packet, run folder, profile, envelope, working folder, resource index, Role, project file, kind, recipe, render, plain file, published file, published companion, the principal's own file, format file, picture, genre, screenplay, player page, public folder, primary render, translation, provenance, stale, state render, work product, specification, critic, lens, challenger, persona, check, finding, challenge, the documentation run's report, contract, Lens section, subagent, isolated subagent, isolation, project, thought project, library, dependency, project outside git, the forge's own project, `forge` as the word of the commands of git and of the commands over documents, integrator, contributor, instance, instance fact, session model, save, release, `--auto`, pull, migration, shape of a project, major, tag, branch, way of merging, derived file, merge driver `ours`, step of a conflict, the hook's ask, registration of the merge driver, what waits on GitHub, what GitHub ran on a commit, taking up an issue or a discussion, the state against the origin with unreachable and no upstream, subject and body of a commit, open question, the mark of blocking, status line, public folder of articles, article, immutable, mined, documentation, documentation map, page, index, mirrored, derived, how-to, explanation, reference, pinned fact, Unowned, reference file read on demand, the header of a script, the index of the scripts, web page as a source, guarded command, manual, working method, prime directive, obligation in the indicative, prefix of two or three letters, test, fixture, CI, the security policy, the code of conduct, the fixed files of the root. Two words the owners use and no file defines, session and harness, get no line of their own: a reference states what its owners state, and a page that needs one of the two glosses it there.
- inputs:
  CLAUDE.md
  .claude/reference/id-prefixes.md
  projects/forge/10-intent.md#POS.0120
  projects/forge/10-intent.md#POS.0220
  projects/forge/10-intent.md#POS.0230
  projects/forge/10-intent.md#POS.0250
  projects/forge/10-intent.md#POS.0300
  projects/forge/10-intent.md#POS.0590
  projects/forge/10-intent.md#POS.0790
  projects/forge/10-intent.md#POS.0950
  projects/forge/10-intent.md#POS.1090
  projects/forge/10-intent.md#POS.1100
  projects/forge/10-intent.md#POS.1190
  projects/forge/10-intent.md#POS.1450
  projects/forge/10-intent.md#POS.1520
  projects/forge/10-intent.md#POS.1530
  projects/forge/10-intent.md#POS.1540
  projects/forge/10-intent.md#POS.1550
  projects/forge/10-intent.md#POS.1560
  projects/forge/10-intent.md#POS.1590
  projects/forge/10-intent.md#POS.1600
  projects/forge/10-intent.md#POS.1610
  projects/forge/10-intent.md#POS.1680
  projects/forge/10-intent.md#POS.1740
  projects/forge/10-intent.md#POS.1770
  projects/forge/10-intent.md#POS.1800
  projects/forge/10-intent.md#POS.1830
  projects/forge/10-intent.md#POS.1860
  projects/forge/10-intent.md#POS.1870
  projects/forge/10-intent.md#POS.1880
  projects/forge/10-intent.md#POS.1890
  projects/forge/10-intent.md#POS.1900
  projects/forge/10-intent.md#POS.1910
  projects/forge/10-intent.md#POS.1920
  projects/forge/10-intent.md#POS.1930
  projects/forge/10-intent.md#POS.1940
  projects/forge/10-intent.md#POS.1960
  projects/forge/10-intent.md#POS.1970
  projects/forge/10-intent.md#POS.1980
  projects/forge/10-intent.md#POS.1490
  projects/forge/10-intent.md#POS.1990
  projects/forge/10-intent.md#POS.2010
  projects/forge/10-intent.md#POS.2040
  projects/forge/10-intent.md#POS.2050
  projects/forge/10-intent.md#POS.2060
  projects/forge/10-intent.md#POS.2070
  projects/forge/10-intent.md#POS.2090
  projects/forge/10-intent.md#POS.2100
  projects/forge/10-intent.md#POS.1040
  projects/forge/10-intent.md#Elicitation
  projects/forge/40-solution-design.md#SOL.0500
  projects/forge/40-solution-design.md#SOL.0620
  .claude/reference/scripts.md
  .claude/skills/forge/states/brief.md
  .claude/skills/forge/states/intent.md
  .claude/skills/forge/states/assignment.md
  .claude/skills/forge/states/brd.md
  .claude/skills/forge/states/user-stories.md
  .claude/skills/forge/states/solution-design.md
  .claude/skills/walkthrough/SKILL.md
  .claude/skills/thread/SKILL.md
  .claude/skills/ingest/SKILL.md
  .claude/skills/research/SKILL.md
  .claude/skills/render/SKILL.md
  .claude/skills/publish/SKILL.md
  .claude/skills/document/SKILL.md
  .claude/skills/release/SKILL.md
  .claude/skills/pull/SKILL.md
  .claude/skills/setup/SKILL.md
  .claude/skills/work/SKILL.md
  .claude/skills/migrate/SKILL.md
  .claude/skills/man/SKILL.md
  .claude/skills/test/SKILL.md
  .claude/skills/critic-contract/SKILL.md
  .claude/skills/challenger-contract/SKILL.md
  .claude/skills/check-contract/SKILL.md
  .claude/skills/docs-contract/SKILL.md
  .claude/agents/docs-planner.md
  .claude/agents/docs-writer.md
  templates/ledger.md
  templates/history.md
  templates/decisions.md
  templates/project.md
  templates/thread.md
  templates/recipe.md
  templates/brd.md
  templates/user-stories.md
  templates/research.md
  templates/research-plan.md
  templates/recipe-readme.md#Pinned facts (not rendered)
  scripts/forge-engine.py
  scripts/forge-cite.py
  scripts/forge-status.py
  scripts/md2video.py
  tmp/README.md
- links:
  `docs/about/what-it-is-and-is-not.md`: the forge in prose.
- must-not: no term invented; no definition longer than a sentence; no name, handle or instance value; no address; no term of a mechanism the forge does not have (landing, `+` token, a merge driver of the forge's own for record files, `/merge`, worktree, ID blocks, a second help command); no vendor, product or model family beyond the row `antigravity`; no library path or company of an instance; no product name of a wiki or a tracker; no count of tests; no pull request, discussion or user the positions cite; no line for session or for harness and no definition drawn from the use of a word where no file defines it; no position, design or thread ID in a line: the defining file is named by its path and section.
- made: derived
- evidence: each term is defined where a file first defines it: the roles, Claude Code, the document kinds and the files that have none, the chain, the reviewers and what holds for every isolated subagent (isolation: the first paragraph of Isolated reviewers, what every isolated subagent sees, reads and lets through), the ledger, persistence (the door, the hook's ask, the step of a conflict, a project of its own, `forge` as the engine and the project beside it), the line that names a template (Templates) and the reference files read on demand (Commands, ID scheme, Repository layout) in CLAUDE.md (whole, since the terms span its sections); the prefixes in the table of `.claude/reference/id-prefixes.md`; the forge's engine as what a user clones, the core and no project, in SOL.0500 and CLAUDE.md, The system's own project; the forge's own project and `forge` as the whole in the commands of git and the project in the commands over documents in POS.1980 and CLAUDE.md, The system's own project; the artefacts in their definitions; the thread, the thread file and the priority of a thread in the thread skill, its template, POS.0120 and POS.1680; position, fact, rejection in POS.0120 and POS.0230; the BRD, its four prefixes, the parent, the roster of areas, the touched areas and the provenance map in POS.1800, POS.1830, the BRD's definition and its skeleton; the user story, the acceptance criterion, the edge case, the Reference, the Story style, the cut and the export in POS.1990, POS.2010, the stories' definition and its skeleton; the obligation in the indicative in POS.0250 and the assignment's definition; the prefix of two or three letters in POS.0220; elicitation, Map, definition in the Elicitation group; walkthrough, verdict, round, write in the walkthrough skill; growing bundle in the ingest skill; research note, research bundle, plan, card, perspective, disconfirming query, stop rule, quick and deep, synthesis in the research skill, POS.1860 and the two research skeletons; citation check in POS.1890 and `forge-cite.py`'s header; independence, second engine, packet, run folder, profile, envelope in POS.1870, POS.1880 and `forge-engine.py`'s header, engine and tier against model and version in POS.1880; working folder in POS.1900 and `tmp/README.md`; render, provenance, stale, primary render, translation in the render skill and POS.1550; the plain file, the published file and the picture in POS.0590, the render skill and the recipe skeleton's Format section; published companion in the publish skill; the principal's own file in POS.1910 and CLAUDE.md, Document kinds; the work product and its specification in POS.1520 and the work skill; screenplay, player page, public folder in POS.1530 and POS.1540, the format file of a screenplay render as a video or the player's events in `md2video.py`'s header and POS.1550; way of merging and derived file in POS.1560; integrator and contributor in POS.1770; the merge driver `ours` and its registration in the setup skill; what waits on GitHub in POS.1970 and `forge-status.py`'s header; what GitHub ran on a commit in POS.2070; taking up an issue or a discussion in POS.2060; the states against the origin in POS.1490 and the pull skill; subject and body in POS.2050; open question and its mark in POS.2040; the status line in POS.2090; the header of a script in SOL.0620 and CLAUDE.md, Portability; the index of the scripts in POS.2100 and the index page's own opening; a web page as a source in POS.1040 and the ingest skill; the public folder of articles and an article in POS.1540; `--auto` and the order of a release in POS.1100 and the release skill; the migration and the shape of a project in the migrate skill, the project file skeleton and POS.1740; the project file, kind and the fixture flag in POS.1590 and its skeleton; made at read time, record of state, Waiting on principal, Reports and the archive in POS.1600, POS.1610 and the ledger and history skeletons; the Verdict line in the decisions skeleton; lens, persona, check, finding, challenge, contract, Lens section in the three contracts; the documentation run's report in the `/document` skill and POS.1450; subagent, how-to, explanation, reference, mirrored, derived in the docs contract; the ledger's state words in its template; instance, instance fact in POS.0950; the session model in the setup skill; major in POS.0300; guarded command in POS.1090; manual in POS.1190 and the `/man` skill; documentation, map, page, index, Unowned in POS.1450, the `/document` skill and the two agents; pinned fact in the readme skeleton's section; test, fixture and CI in POS.1930, POS.1940, POS.1960 and the test skill; the security policy, the code of conduct and the fixed files of the root in POS.1920. Session and harness: no file defines either in one sentence, so the glossary gives neither a line; the docs contract asks that a page which needs one of them gloss it there. A term no file defines and no page uses is left out.
- state: regenerate

## Unowned

- A one-sentence definition of "session" and of "harness": the docs contract asks that each be glossed once on a page that needs it, the core, the positions and the design use both words, and no file of the engine or of the owning project says what either is. Needed by `docs/reference/glossary.md`, which therefore gives neither a line, and by `docs/about/persistence-in-git.md` and `docs/about/how-the-rules-are-held.md`, whose entries ask for the gloss of the harness as a join of what CLAUDE.md, What this workspace is, and the settings carry, and say in their `evidence` that no file states it.
- A sentence saying what Claude is: the outline asks the first page to say that Claude is an AI assistant; CLAUDE.md, What this workspace is, says "Claude Code, Anthropic's agent for the command line" and the Essence of the intent "isolated AI reviewers", and no file says in plain words what Claude is. Needed by `docs/start/what-it-is.md`, whose entry asks for the two owners' words joined and nothing beyond them.
- How a merge request's branch is fetched onto the integrator's clone and the merge started there: CLAUDE.md, Persistence says the integrator merges on his own clone with git itself, outside the forge's scripts, and the git hook's header that `git merge <branch>` typed by Claude runs on the principal's ask; no file says the command the integrator types to fetch the branch. Needed by `docs/about/working-together.md` and `docs/use/settle-a-conflict.md`, which say the merge is git's by hand and describe the step of a conflict that follows, and no more.
- A reason for the rule that a project records no engine version: the positions that carry the rule give none. Needed by `docs/about/upgrades-and-migration.md`, whose entry asks the page to say the reason is not recorded.
- A reason for intent-first: the position that owns the rule and the method that names it state the rule and give no reason, and CLAUDE.md, Working methods, gives none. Needed by `docs/about/working-methods.md`, whose entry asks the page to say the reason is not recorded.
- Which command runs each script, as a fact of the script: only `docs-index.py` names its command in its docstring; the skills name the scripts they run, and the index of the scripts says what each script is for, not which command runs it. Needed by `docs/reference/scripts.md`, whose entry therefore asks for no such column and names a command only where a docstring does.
- When each template and each recipe genre fits, as a column of a roster: no template and no genre file states it. Needed by `docs/reference/templates.md` and `docs/reference/recipe-genres.md`, whose entries ask for no such column.

## Did not fit

- This run: the task named no open finding of the last documentation report that concerns the map. What changed in the owners since the previous map, each with the entries brought to it: the layout of a project and of a library left CLAUDE.md, Repository layout, for `.claude/reference/project-layout.md`, which CLAUDE.md now names; the entries that read the project's layout name the new file (`docs/reference/repository-layout.md`, its second block; `docs/reference/history-companion.md`; `docs/about/projects-and-the-engine.md`; `docs/use/share-material-through-a-library.md`), and those that need only the entries of the root carrying a rule keep `CLAUDE.md#Repository layout`. The scripts are found through an index made from their headers, `.claude/reference/scripts.md`, by the new script `forge-scripts.py`, the per-prompt hook pointing at it and the layout of the root no longer listing the scripts: `docs/reference/scripts.md` opens with that index as its overview table and gains the new script, `docs/extend/add-a-script.md` takes the shape of a header and the writing of the index from SOL.0620, SOL.1050 and the script's header, `docs/about/how-the-rules-are-held.md` the hook's new line and the reason from POS.2100, `docs/extend/what-it-is-made-of.md` the index among the reference files, and the glossary the header, the index and a web page as a source. `/ingest` takes a web address (POS.1040, the ingest skill, `doc2md.py`'s header): `docs/use/register-a-source.md`, `docs/about/sources-and-research.md` with the reason for one form and for the cut, `docs/reference/scripts.md`. POS.0220 now renumbers a clashing finding or challenge wherever the ledger reads its state, its `closed` record and Verdict line among them: `docs/about/stable-ids.md`. The `/recipe` synopsis takes a genre or a recipe, as the table of commands has it: `docs/use/compose-a-recipe.md`. SOL.0460 now has the paths of a page's links computed by the state script: one clause on `docs/about/the-documentation.md`. No page is new and none is removed: each change has a home among the existing pages, and the index of the scripts is mirrored by the scripts' reference page rather than given a second page of its own.
- Of the previous run and carried as it stood: the open findings that run named, and what it did with each. FND.4960, claims without an input: an input added where an owner carries the claim (`docs/about/the-check.md`, `docs/about/persistence-in-git.md`, `docs/use/settle-a-conflict.md`, `docs/use/work-on-a-branch.md`, `docs/about/the-tests.md`, `docs/start/install.md`, `docs/about/renders-and-recipes.md`, `docs/start/what-it-is.md`, `docs/about/the-brd.md`), the claim cut or brought to the owner's wording elsewhere (`docs/about/where-it-is-going.md`, `docs/use/upgrade-the-engine.md`, `docs/about/sources-and-research.md`, `docs/about/versioning-and-history.md`, `docs/about/the-challenger.md`, `docs/reference/scripts.md`, the link of `docs/about/the-brief.md`, `docs/about/working-together.md`, `docs/about/projects-and-the-engine.md`). FND.4970: the facts with an owner today are asked for again from it (the document skills, the publish page); the others stay cut. FND.4990: the owner is the readme recipe's Instructions, now an input of `docs/start/what-it-is.md`. FND.3630 (DEC.0540): the entry of `docs/reference/templates.md` names the owners of the creating command among its inputs, and the column on when a member fits is dropped from it and from the genres. FND.4910: SOL.0030 and SOL.0510 agree with the operating layer now; SOL.0010 still says the core carries the list of commands. FND.4980 and FND.3940 stay under Unowned. FND.5010: the owners' wording, nothing of the map's. FND.3160: the entries of the BRD say the roster is a library document of the instance and no more. FND.3100: what a project's planner reads is the planner's definition, named as an input. The findings of an unrecorded reason stay as they are: no owner gained the reason, and the entries ask the page to say so.
- New in the previous run, each with its page: `/github` and what the forge reads on GitHub (`docs/use/take-up-what-a-visitor-wrote.md`, `docs/about/what-the-forge-reads-on-github.md`); the status line (`docs/use/switch-on-the-status-line.md`); the one way of an open question and `/migrate --blocker` (`docs/about/open-questions.md`); the subject and the body of a commit (`docs/about/the-commit-message.md`); the folder of articles, whose position left the screenplay's page for one of its own with the folder of videos (`docs/about/the-public-folders.md`); `/new-reviewer` (`docs/extend/add-a-reviewer.md`), the three add pages keeping what is one kind's own.
- Disagreements found in the previous run and not re-verified in this one, the operating layer taken on the pages: SOL.0510 marks the state `unreachable` "Not built" while the scripts' headers and the skills carry it; SOL.0900 says of the tests of the word `forge` that the tag goes on the engine alone, where POS.1980, SOL.0510 and the header of `forge-save.py` put it on both; SOL.0170 puts the row of a new prefix into CLAUDE.md where the skill names `.claude/reference/id-prefixes.md`; SOL.0180 and an example of the header of `forge-pull.py` say that `forge` is the engine only where the skill and the header's text name both repositories; SOL.0460 says the index reads `docs/` without the videos alone, where SOL.1040 and the script's header add the section of articles; SOL.0660 lists the videos by the titles of their cards, where the genre lists them by a name and a section; SOL.0530 omits the state `unreachable` among what a release refuses; the last clause of POS.1450 cites as open what a project's documentation reads, where the planner's definition states it; the planner's definition has the index skipped as no page while POS.1540 lists the articles there, no contradiction but one line for the writer of `docs/about/the-documentation.md`.
- The readme recipe calls the two hooks "written to run unchanged on Linux and macOS, never said as having run there", where CLAUDE.md, Portability, and POS.0830 count the git hook's judgement among what runs in CI; the pages take the latter.
- The template of the map carries no line that names it, so this map carries none of the template's comments and no such line (CLAUDE.md, Templates: the line is kept where the skeleton has it).
- Of an earlier run and still holding: the core was cut: the table of commands, the layout of the engine's root and the table of ID prefixes stand in `.claude/reference/`, and CLAUDE.md names them. Every entry that named CLAUDE.md, Commands, ID scheme or Repository layout for one of the three is brought to the file that carries it today: `docs/reference/commands.md` and `docs/extend/add-a-command.md` read the table of commands; `docs/reference/id-scheme.md`, `docs/reference/artefacts.md` and the glossary the table of prefixes; `docs/reference/repository-layout.md`, `docs/extend/what-it-is-made-of.md`, `docs/extend/add-a-script.md`, `docs/about/projects-and-the-engine.md` and `docs/start/what-it-is.md` the layout of the root. `docs/reference/repository-layout.md` mirrors two owners in two blocks, the root from its reference file and, since this run, the project and the library from theirs. The rules that left the core for their owners are read there: the bundles in the ingest skill, the report's name in the contracts and the report script, the archive of a history written before the log in the layout of a project, a recipe's version in CLAUDE.md, Versioning & status and the recipe skeleton's comment.
- Of an earlier run and still holding: the intent was cut against the design: the mechanism of some twenty-five positions moved into the solution design, the positions keeping what is wanted and why. The entries that took a mechanism from such a position name the design item that carries it today: the hook and the wall on git (SOL.0520), the attributes and the rebase (SOL.0730, SOL.0780), how git shows a version given twice (SOL.0840), the migration's marks (SOL.0800), the engine script and its profile (SOL.0870), the hold and the counts of independence (SOL.0860, SOL.0880), the documentation run (SOL.0460), how a repository is recognised (SOL.0510), the tests' place, runner and CI (SOL.0900), the screenplay script and the player page (SOL.0650, SOL.0660). Their `evidence` says which file gives what.
- Three reasons the previous entries carried are no longer in any input and are cut: why the mining record stands in the intent's history (`docs/about/the-brief.md`), the count of the hook's lines of conduct (`docs/about/working-methods.md`, `docs/about/how-the-rules-are-held.md`, which now name the lines the hook's header names and no count), and that a document's companion written before the log "moves to an archive" as a sentence of the versioning page (the reference page of the history companion carries the archive from the layout).
- Of an earlier run and still holding: the command `/thread` and the rules of a thread in a skill of their own, hence two new pages, `docs/use/set-a-matter-aside.md` and `docs/about/threads.md`, the intent's page keeping one sentence and the link; the check `boundary`; the script `forge-record.py`; the second form of `/migrate` for the templates' comments and the rule that a file keeps only the line that names its template; a picture as a `png` drawn in the render's run. The rule of the comments has its reason on `docs/about/upgrades-and-migration.md`, since it is why a change of a template's wording needs no migration, and its wording on `docs/reference/templates.md`.
- The thread command's synopsis carries `THR.NNNN` as the table of commands has it; the contract bars every ID of the chain on a page, so the entry of `docs/use/set-a-matter-aside.md` allows the placeholder in the synopsis alone and asks for `<ID>` in the example.
- `docs/use/critique-the-documents.md` and `docs/use/challenge-the-thinking.md` say that a script completes the report's dated name, as the two contracts' Output says, and no longer the parts of the name.
- POS.1090 and SOL.0520 still say that web access is approved by the user per domain, and `.claude/settings.json` carries no such rule; the operating layer wins, so the entry of `docs/about/how-the-rules-are-held.md` asks the page to say what the settings hold and forbids the claim on web access. The disagreement stands in the owners.
- The hashing of parts. `CLAUDE.md#Portability` is the block opening with the bold label `**Portability.**`, to the next heading, so it takes the paragraph on what runs on `main` only with it; the entries that need Portability alone name it instead of the whole of Persistence. `CLAUDE.md#Persistence (git)` and `CLAUDE.md#The system's own project` are headings of their own. The module that reads the map does not skip fenced code blocks when it cuts a part by its heading: the three contracts' `#Output` and the writer's `#The shape` end at the first heading inside the fence, which is what the pages that name them need. `projects/forge/recipes/release-notes.md#Template` would be cut at once by the level-one heading the Template carries, so `docs/use/upgrade-the-engine.md` cites the recipe's Instructions. Titled items of the intent and of the design carry the ID and a title in bold and are cited by ID; the bold labels of a definition (`**Inputs.**`, `**Course.**`, `**Target.**`, `**Requirement style.**`, `**Story style.**`) are cited by their label. The methods of CLAUDE.md, Working methods, and the prime directives are list items, not labelled blocks, so an entry that needs one of them names the whole section.
- The address of the forge's own project's repository stands in `projects/README.md`, in the readme recipe's Instructions and in the contributing recipe. The contract allows no address but the target's public home, so no page carries it: `docs/extend/how-a-change-is-made.md` says the address is in `projects/README.md`, and the other entries that touch the project say it is public under the same account as the engine and named `forge`, and forbid the address. The start pages carry the course page of the teaching videos and the install lines of Claude Code, which the pinned facts name; every other page is forbidden them.
- The reasons earlier documentation reports list as wanted stay unrecorded where the owners still give none; the entries that read those owners ask the page to say so and forbid an invented reason: why `/setup` is not elicitation, why the design is read without the principal in the room, the order of the three readers and the run asking nothing, `Reference` as the one part of every story and the approval as the instance's act, the two windows left to git, the commit without an attribution line, git asked rather than a `.git` directory looked for, the forge running in Claude Code, the archive kept immutable, the exact promises of the security policy, a paid subscription.
- The sum `/test` prints is given in the test skill with a real count; the pages take the shape of the line with placeholder numbers and forbid the count, as they forbid the counts of tests, cases and lines the positions and the design carry.
- The `.mailmap` carries a name and an e-mail. No entry names it as an input; `docs/extend/what-it-is-made-of.md` and `docs/reference/repository-layout.md` list it as the layout does and forbid its content; `docs/reference/configuration.md` leaves it out as a file of values.
- The position on the two fixed files names GitHub's private vulnerability reporting and "the profile CONTRIBUTING names" as the fallback; the contributing recipe carries that profile as an address. `docs/about/the-security-policy-and-the-code-of-conduct.md` names the mechanism as the position does and forbids the address; the two files themselves are the principal's own text and the covenant's, not among what the planner reads, and no entry names them as an input.
- `docs/use/run-the-tests.md` is a job of `use/` for the extender first, since a user of the engine never runs the tests; the command has a page because it is a command of the table. `docs/start/what-it-is.md` is an explanation in a section the outline marks how-to; kept in `start/` with `kind: explanation`.
- "Engine" has two senses on disk, the forge's engine and another engine of a model family, and the conversion scripts use the word a third way, for pandoc and claude. The glossary gives the senses apart; the pages on the second engine say "a second engine" or "another engine" at their first use. The positions and the engine script's header name vendors, model families and a settings path; the pages name the row `antigravity` and its tool `agy` as the operating layer has them and forbid the rest.
- The owners carry what no page may carry, and every entry that reads such an owner forbids it in `must-not`: the name and handle of the first principal and the licence holder in the intent, the `author` field of the briefs, the author line and the addresses of the recipes, the example slugs, paths, names and addresses of the scripts' docstrings, the dates, trials, pull requests, issues, discussions, challenges, decisions, plan rows and run records the positions and the design cite, the library paths, the company and the group's standard the BRD's position names, the language of the case that changed the verb rule, and the story of the cut of the forge's own project.
- `use/` never names a subagent or a model; `docs/use/research-a-topic.md` and `docs/use/generate-the-documentation.md` say that Claude states the models and the number of runs before it dispatches, as the skills' steps and CLAUDE.md, Step by step, say; `docs/start/setup.md` names the session model the setup skill writes, since the setup is the one place the person meets it.
- The release-notes recipe of the forge reads the design's history beside the intent's, where the genre file says the forge reads the intent alone; the pages leave the parenthesis out.
- The `/man` skill reads the documentation's index, a derived file the planner does not read and no entry names as an input; `docs/use/look-up-a-command.md` and `docs/about/the-documentation.md` say that the manual reads the index, from the skill.
- What was read and how, in this run. It worked from the previous map, which was the map on disk as taken from git, edited in place entry by entry rather than written anew, and from the histories of the intent and the design since the previous run, whose date was taken from the header of the index `docs/README.md` (read for that line alone, never as an owner). Read whole: CLAUDE.md, the four files of `.claude/reference/` and the new index of the scripts, the ingest skill, the documentation skill, the agent `check-engine`, the map's skeleton; by their header: `forge-scripts.py`, `doc2md.py`, `hook-walkthrough.py`; in part: the intent (its headings, POS.0220, POS.0830 with POS.2100, POS.1040), the solution design (SOL.0460, SOL.0620 with SOL.1050), the two histories from 2026-11-29 on; and of the previous map every entry this run changed, the Unowned and this section. Every other entry is carried as it stood; a change of its owners since the previous map that this run did not see shows as a writer's report.
- What was read and how, in the previous run, carried as it stood. That run worked from its previous map and the histories of the intent and the design since it, and read what had changed. Read whole: CLAUDE.md, the three files of `.claude/reference/`, the settings, the skills `forge` with the definitions of the BRD and the user stories, `thread`, `man`, `migrate`, `test`, `setup`, `new-artefact`, `new-reviewer`, `github`, `save`, `release`, `check`, `critique`, `document`, `pull`, `publish`, `work`, the challenger contract and the documentation contract, the agents `check-engine`, `check-light` and `docs-writer`, the templates of the map, the work specification, the user stories, the export recipe, the ledger and the ignore file, the engine's `.gitignore`, the CI workflow, `projects/README.md`, the readme and the contributing recipe, the four reports the task named and the previous map. Read by their help header: `forge-save`, `forge-status`, `forge-pull`, `forge-ci`, `forge-github`, `forge-statusline`, `forge-migrate`, `forge-ledger`, `forge_repos`, `hook-walkthrough`, `docs_map`, `docs-state`, `docs-index`, `docs-check`. Read in part: the intent (the Essence, the collaboration model to the working methods, the user stories to the ledger, the review to the status line, the newest rejections), the solution design (its head, the instruction layer, the commands, the rendering from the screenplay on, the persistence, across the parts and the open questions), the decisions the task named. Not read in this run and carried from the previous map, their paths verified on disk: the other skills, agents, templates, genre files, scripts' headers and recipes, the briefs, the threads and the research index; an entry that mirrors one of them is carried as it stood, and a change in one of them since the previous map would show as a writer's report, not here.
- `tmp/` holds working files of other runs; none was read beyond the previous map the task named. The renders, the README, `CONTRIBUTING.md`, `RELEASE-NOTES.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, `docs/`, the bodies of the tests and `LICENSE` were not read; `CLAUDE.local.md` and `.claude/settings.local.json` were not read.
