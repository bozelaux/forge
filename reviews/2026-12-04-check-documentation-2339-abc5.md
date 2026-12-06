---
date: 2026-12-04
project: forge
check: documentation
target: the engine (docs/ at the engine root, the map projects/forge/docs-map.md)
reviewer: the documentation run
---

# Check (documentation) — the engine — 2026-12-04

5 findings, new; 2 still open. The run of the release of 7.30: 115
entries, none new, 66 regenerated, 49 kept, none removed; 34 mirrored
pages written on Sonnet, 32 derived on the session model, Opus 5.5.
The check of the pages found one failure: `docs/use/render-an-output.md`
named a natural language in its worked example, taken for an instance
fact; it was regenerated once and passed. `docs/use/save-your-work.md`
passed the check but was written a second time on the session's
reading: its worked example invented items `SC.0010` to `SC.0030` as
success criteria of the intent, a prefix the forge does not have and a
kind of item the intent does not hold. The second check: 116 files, no
failure. The planner brought the map up to date in place and read
again only the owners changed since the map of 2026-11-29, as it
reported; the four layout entries name
`.claude/reference/project-layout.md`, read again by the run. What the
run read again on disk is said in each finding; the rest stands as the
agents reported it.

## Findings

### FND.5420 — medium — Facts the map wants and no owner states
- **Where:** the planner's Unowned list, not read again by the run:
  what a session and the harness are; what Claude is; how the
  integrator fetches the branch of a merge request; why a project
  records no engine version (raised before, still Unowned); the
  reason for intent-first; which command runs each script; when each
  template and each genre fits. Writers glossed the harness, the light
  check and the integrator from their own join of CLAUDE.md and
  `.claude/settings.json` (`docs/about/persistence-in-git.md`,
  `docs/about/how-the-rules-are-held.md`).
- **Rule:** POS.1450: a fact without an owner waits for the principal
  to give it a home.
- **Fix:** Each fact given a home in one sentence, or left out of the
  entries that want it.

### FND.5430 — medium — Owners that disagree, or a map entry short of an owner
- **Where:** as reported, not read again: the hook wording of the
  readme recipe against CLAUDE.md, Portability; where the address of
  the forge's own repository lives (no owner the map can cite); the
  `THR.NNNN` placeholder; REJ.0160, whose reason counts a ledger input
  that "moves at every operation", while the ledger is out of git
  (POS.1600; `docs/about/persistence-in-git.md` keeps the other two
  reasons); the glossary entry without `.claude/reference/project-layout.md`
  among its inputs, so the history archive is defined nowhere the page
  reads and a thought project and a library rest on the templates
  (`docs/reference/glossary.md`).
- **Rule:** POS.0120: where an item and what realises it say different
  things, that is a finding; `templates/docs-map.md`, the inputs of an
  entry.
- **Fix:** REJ.0160 and the readme recipe brought to the operating
  layer's wording; the glossary entry takes the project layout among
  its inputs; the repository address given an owner.

### FND.5440 — medium — Pages whose writer reports an inference or a claim no input carries
- **Where:** as reported, not read again: `docs/start/setup.md` (a role
  "the founder" and a status-line description from no input);
  `docs/use/end-a-session.md` (stale used without its definition, the
  render skill's step not among the inputs); `docs/about/the-check.md`
  (a model claim on the light check, a sentence that the documentation
  run files as a check report); `docs/reference/templates.md` (the
  Shape line of the definition skeletons); `docs/about/threads.md` (a
  "Waiting list" no input names); `docs/use/settle-a-conflict.md` (git's
  `--ours` and `--theirs` added); `docs/use/share-material-through-a-library.md`
  (the form of citing a library document inferred);
  `docs/start/install.md` (two `--version` commands of its own, and the
  symlink line with a Linux and macOS path against the entry's
  must-not); `docs/reference/scripts.md` (the rebase mark of the status
  script taken from the code, not the header);
  `docs/about/projects-and-the-engine.md` (what `/new-project` writes
  taken from the layout).
- **Rule:** The documentation contract: a page says what its inputs
  carry.
- **Fix:** The entries name the missing input or cut the claim at the
  next run; the symlink line judged by the principal against the
  must-not.

### FND.5450 — medium — A writer of a roster did not read its inputs again
- **Where:** `docs/reference/glossary.md`: its writer started from the
  page it replaced and read again only CLAUDE.md, the new inputs and
  five other files of about ninety-five, as it reported; a line drifted
  in an input not read is not caught.
- **Rule:** `.claude/agents/docs-writer.md`: the page is made from its
  inputs as they stand on disk (FND.5000, parked).
- **Fix:** Taken up with FND.5000 when the writer's definition is next
  changed.

### FND.5460 — low — Reason not recorded: new places
- **Where:** why a work product is two files
  (`docs/about/the-work-product.md`); why one concern per check, why a
  check reads a rule at its owner, why a report holds findings only
  (`docs/about/the-check.md`); why regression comes first and why few
  sharp findings (`docs/about/the-critic.md`); why "mandate" and the
  priority tags were rejected (`docs/about/the-assignment.md`); why a
  bundle gathers related files (`docs/about/sources-and-research.md`);
  why the forge runs in Claude Code and why Claude proposes and the
  principal decides (`docs/start/what-it-is.md`); why the reviewers on
  the link are not built (`docs/about/another-model-family.md`); why a
  commit carries no attribution line, why the rule binds the forge and
  not the principal, why portability is proved by a run
  (`docs/about/persistence-in-git.md`); why the skills, the agents and
  CLAUDE.md are not tested, why a save runs no tests, why macOS is left
  out (`docs/about/the-tests.md`); the private channel and the promises
  of the security policy (its page); why the readers come in their
  order and why a documentation run asks nothing
  (`docs/about/the-documentation.md`); why a failing run refuses no
  save (`docs/about/what-the-forge-reads-on-github.md`); why the status
  must agree with the number and why a record of state raises no
  version (`docs/about/versioning-and-history.md`); why a plugin as the
  only shape was rejected and why git is asked where a repository's top
  lies (`docs/about/projects-and-the-engine.md`).
- **Rule:** The documentation contract: a page says that a reason is
  not recorded rather than inventing one.
- **Fix:** The principal's reasons, one sentence each, in the owners
  named.

## Still open
- FND.5310: the planner read again only the owners changed since the
  last map, which is that finding's fix; the owners unread at
  2026-11-29 were not read now either.
- FND.5320: a writer left an empty `tmp/docs-tasks/.scratch-unused`,
  another a file in its own scratch folder outside the repository.

## Not raised
- FND.3920 (web access per domain), and the reasons earlier reports
  list as wanted: nothing new of them. The other open findings of
  earlier documentation reports: not touched by this run.
