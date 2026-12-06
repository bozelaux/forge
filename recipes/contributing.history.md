---
project: forge
document: recipes/contributing.md
---

# History — recipes/contributing.md

<!-- The history of a versioned document: CLAUDE.md, Versioning &
status. One record per change, one line each, appended at the end,
never rewritten:
- <date> | <version> | <author> | <subject> | <kind> | <reason> | Action: <what the user must do> | Was: <wording that ceased to hold>
Kinds: created | changed | closed | removed | approved. The subject
is an ID, several IDs where the whole line holds for each, or a
place without an ID: a section, the file, or in the forge's own
project the operating layer. Reason is left out on
`created`; `Action` and `Was` only where the record has them, `Was`
always last, paragraphs in it divided by `<br>`; a thread that
closes gets a `closed` record, no `Was` (the rules of a thread:
`.claude/skills/forge/states/intent.md`, Threads and files). At the birth of a
document, one record of the file and one naming every item born
with it. Lines are not wrapped. The author is the handle the
instance file gives its principal (CLAUDE.md, Versioning & status);
where it gives none, a write that would append a record stops before
it writes and offers `/setup`, which adds the line (POS.1050); the
handle is never guessed.
A record of state only carries the current version and does not
raise it (POS.1630). Its shapes: the mining of a brief, in the
intent's history with the brief's file as subject,
`00-brief-<name>.md | changed | mined: pending | partial | mined |
dropped, <note>`; a finding or a challenge settled, `FND.NNNN |
closed | <what fixed it>`, in the history of the artefact whose
version settled it, or of the intent where no version did or the
check was of the engine, resolved for a finding, accepted for a
challenge; a work product's state in its specification's history:
the making's record `<file> | changed | state: current; made <date>
from <the inputs with their versions>`, a write of the specification
after a making `<file> | changed | state: stale`, the principal's
word `<file> | changed | state: by hand`.
`rejected`, `parked` and `obsolete` are a decision's Verdict
(templates/decisions.md), never a record here (POS.1610). -->

- 2026-10-04 | 0.1 | PCHe | recipes/contributing.md | created
- 2026-10-10 | 0.2 | PCHe | Inputs | changed | docs/README.md added, the documentation index for the three readers and where each begins; the documentation exists since 4.62 and the file did not say where a visitor finds his way; the principal's word of 2026-10-10.
- 2026-10-10 | 0.2 | PCHe | Instructions | changed | A section "Find your way" right after the opening: the documentation, the three readers, the two pages for whoever wants to change something; the pages of docs/ named among the generated files, a fix going into the file the page mirrors. The principal's word of 2026-10-10.
- 2026-10-10 | 0.2 | PCHe | Template | changed | The section "Find your way" after the opening; the document section names the pages of docs/. | Was: <Generated files and their recipes.>
- 2026-10-11 | 0.3 | PCHe | Instructions | changed | Who decides what, in one sentence, and what a pull request for a change of behaviour carries and does not carry: the page and CONTRIBUTING listed three things where the process has seven steps, and "the principal" stood for two people (documentation audit F.18). | Was: For a change of behaviour say what the pull request carries: the position in `projects/forge/10-intent.md` saying what is wanted and why, with its record in the history beside it; the item in `projects/forge/40-solution-design.md` where the change solves something; and the change itself.
- 2026-10-11 | 0.3 | PCHe | Template | changed | The placeholder of "A change of how the forge behaves" follows (the same record). | Was: <Why the chain comes first, in two sentences; what the pull request carries; talk first.>
- 2026-10-25 | 0.4 | PCHe | Instructions | changed | Newcomers from the rollout: the steps a first-time contributor on GitHub needs, the principal's word of 2026-10-25: the account, the way to Discussions and Issues, the skeleton of a report and that everything there is public, the pointer to docs/start/, the way to a pull request.
- 2026-10-25 | 0.4 | PCHe | Template | changed | Newcomers from the rollout: the steps a first-time contributor on GitHub needs, the principal's word of 2026-10-25: the section "Before you start", the way into the two channels and the skeleton, the subsection "The way to a pull request".
- 2026-11-01 | 0.5 | PCHe | Instructions | changed | The code of conduct and the security policy exist since 2026-11-01 as the two fixed files of the root (POS.1920): the file points at each in one sentence where the reader needs it, and the Omit line no longer names them. The principal's word of 2026-11-01. | Was: Omit: code of conduct, security policy, commit message rules, branch names, tests and build. The forge has none of them to describe.
- 2026-11-01 | 0.5 | PCHe | Template | changed | The sentence on the code of conduct in "Before you start" and the sentence on a security problem in "Something is broken" (the same record).
- 2026-11-07 | 0.6 | PCHe | Instructions | changed | The sentence on tests: a script is changed with its test, run by /test, the pull request says what was run (POS.1930; brief `tests`) | Was: - Omit: commit message rules, branch names, tests and build. The forge has none of them to describe.
- 2026-11-08 | 0.7 | PCHe | Instructions | changed | Everything that enters the forge's own project is English, a brief included; a brief in another language is translated at the merge, the original kept in git (the brief user-stories of pull request #8, translated 2026-11-08 on the principal's word) | Was: no word on the language of a contribution
- 2026-11-08 | 0.8 | PCHe | Instructions | changed | The forge's own project is a repository of its own beside the engine (POS.1980): the way to a pull request clones it beside the engine through /import-project, and a change of behaviour is two pull requests, one per repository, each naming the other | Was: one fork, one /save, one pull request carrying the position, the design item and the change together
- 2026-11-08 | 0.9 | PCHe | Instructions | changed | A change of more than a few lines is made on a branch, forge-branch, saved and pushed there by /save and sent as a pull request from the branch, so that the fork's main stays clean for the upgrades of the engine; a recommendation, branches staying voluntary (CLAUDE.md, Persistence); the principal's word of 2026-11-08 after the cut of POS.1980 was prepared the same way | Was: the way to a pull request without a word on a branch
- 2026-11-08 | 0.10 | PCHe | Instructions | changed | The integrator's rule for the two pull requests of a change of behaviour: both or neither, in one sitting, the project first and the engine second, no release between them, one declined means both closed with the reason; git merges no two repositories as one and the release is the point of consistency (POS.1980). A single pull request on the engine with the position in its description was proposed and withdrawn the same evening: it would put the implementation before the intent | Was: each naming the other, with no word on how the two are merged
- 2026-11-10 | 0.11 | PCHe | recipes/contributing.md | changed | the pull request for a change of behaviour carries a description of what it changes and why, item by item, and of what was run, or is sent back (POS.1440) | Was: and one line on what you ran
- 2026-11-10 | 0.11 | PCHe | recipes/contributing.md | changed | a change that alters no behaviour carries one sentence saying what it fixes, so that every pull request is described as POS.1440 has it | Was: and is sent as it is.
- 2026-11-10 | 0.11 | PCHe | recipes/contributing.md | changed | a pull request carries one matter and what it needs, said once for both kinds of change (POS.1440)
- 2026-11-19 | 0.12 | PCHe | Instructions | changed | discussion 13: the file promised that the fork's main stays clean for the upgrades of the engine, while the forge brings none into a fork, /pull reading the origin alone; written on 2026-11-08 from how git works and never tried on a fork; the file now says a fork is kept current by hand, Sync fork on GitHub and then /pull | Was: your fork's `main` stays clean for the upgrades of the engine, and the branch goes away with the merge.
- 2026-11-19 | 0.13 | PCHe | Instructions | changed | the way to a pull request cloned the original of the forge's own project, where a contributor cannot push, while a change of behaviour needs a pull request on it; seen while reading the recipe for discussion 13, whose author had forked both by himself; not tried | Was: clone the forge's own project beside your engine, `/import-project https://github.com/pche-broken-artist/forge.git`, since a change of behaviour is recorded there (POS.1980)
- 2026-12-04 | 0.14 | PCHe | Inputs, Instructions | changed | the trees of a project and of a library moved from CLAUDE.md into `.claude/reference/project-layout.md` on 2026-12-04, so the names of the files of the chain stand in that file and the recipe reads them there (THR.0240) | Was: From CLAUDE.md: the names of the files of the chain and where they stand.
