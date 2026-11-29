---
bundle: github-issues
project: forge
date: 2026-10-21
origin: the issues of the engine's GitHub repository, downloaded with their comments through the GitHub API
---

# Index — bundle `github-issues`

<!-- Catalogue of one bundle (sources/<slug>/): the rules are
CLAUDE.md's (Document chain, External inputs). This skeleton is the one owner of the
bundle index (POS.1070): the header and the opening paragraph are its
own, the per-file entry is the sources entry of templates/index.md,
cited and not copied. The opening paragraph says whether the bundle
arrived whole or grows (POS.0180). -->

The issues and the discussions visitors open on the engine's GitHub
repository, one file per issue or discussion with the comments it
carried when it was downloaded. A growing bundle: a new issue or
discussion is added as its own file and entry when the principal
ingests it, each file immutable from its registration (POS.0180).

### `issue-3-repo-detection.md`
- **What:** GitHub issue #3, "Repository detection tests for `<path>/.git` instead of asking git": the scripts test `projects/<slug>/.git` and assume the project directory is the top of its repository, so a project that is a subdirectory of a larger repository (reached through a symlink in the reporter's case) is reported as "not under git" by every script, the ledger's `tracked` guard included; nine sites listed with lines on `main` at `c0b0f3c`; a helper `repo_root` asking `git rev-parse --show-toplevel` proposed, with the project directory and its repository kept apart. With the principal's reply of 2026-10-21: accepted for work, intent first; the engine-root exclusion of the helper holds only while the engine is the top of its own repository; `.gitignore` and `.gitattributes` may stay in the project directory.
- **Origin:** https://github.com/pche-broken-artist/forge-of-thought/issues/3, opened by a contributor on 2026-10-21; downloaded with its one comment on 2026-10-21.
- **Date:** 2026-10-21, from the content
- **Form:** text
- **Role:** the report from which the thread on a project inside a larger repository was opened; the author's layout, the nine sites and his proposed helper, with the principal's reply of 2026-10-21.
- **Use for:** the layout that fails today and why; the list of detection sites in the scripts; the proposed helper and the two remarks on it.

### `discussion-6-record-of-what-was-sent.md`
- **What:** GitHub discussion #6 (Ideas), "A record of what was sent out, pinned to the exact version": a project-level record of what the principal sent out of the forge, which file, made from what, to whom, by which channel and when, each entry pinned to the commit that holds the file, since a render is overwritten by the next `/render` and a commit hash or a hand-set tag says nothing of where the file went; a sketch of `sent.md` in the project root, append-only, one line per sending, written on the principal's word only, born at the first sending; two open questions, whether a sending also sets a tag and whether an entry belongs in the ledger.
- **Origin:** https://github.com/pche-broken-artist/forge-of-thought/discussions/6, opened by a visitor on 2026-11-02; downloaded without comments on 2026-11-08.
- **Date:** 2026-11-02, from the content
- **Form:** text
- **Role:** the request from which the thread on a record of what was sent out of a project is opened; the author's sketch of a `sent.md` and his two questions, a tag and a ledger row.
- **Use for:** what is wanted and why, in the author's words; the sketched shape of the record and its line; the two questions to answer when the thread is settled.

### `issue-14-unreachable-origin.md`
- **What:** GitHub issue #14, "/pull reports "up to date" when git cannot reach the origin (e.g. git's proxy not set), and blames a diverged history when the pull itself fails": behind a corporate proxy that git had not been given, `forge-status.py --remote` printed `remote: up to date` with exit code 0 while a plain `git fetch` failed, and `forge-pull.py` reported the failed pull as a diverged history; reproduced by giving git a dead proxy for one process; two causes named, the discarded result of the fetch in `remote_state()` of `scripts/forge_repos.py` and every non-zero exit of `git pull --ff-only` read as diverged in `scripts/forge-pull.py`; a fix proposed, a state for an origin that could not be reached, with tests on an origin that does not exist, and a pull request offered. With the principal's reply of 2026-11-17: the cause confirmed, the finding wider than reported since the gate of `/release`, `/publish` and `/document`, the migration and the save read the same state; the position in the intent first, then the fix.
- **Origin:** https://github.com/pche-broken-artist/forge-of-thought/issues/14, opened by a visitor on 2026-11-16; downloaded with its one comment on 2026-11-17.
- **Date:** 2026-11-16, from the content
- **Form:** text
- **Role:** the report from which the thread on an unreachable origin read as "up to date" was opened; the reporter's reproduction, the two causes he names and his proposed fix, with the principal's reply of 2026-11-17.
- **Use for:** how the failure shows and how to reproduce it; the two sites in the scripts; the proposed state word and tests; what was promised to the reporter.

### `discussion-10-unassigned-tbc-missing-from-ledger.md`
- **What:** GitHub discussion #10 (Ideas), "BRD questions with unassigned owners are missing from the ledger": in a first BRD made from an intent Claude raised seven open questions (TBC.0010 to TBC.0070), four from open threads of the intent and three found while drafting; six carry `owner: unassigned` and three block estimation, yet none stands under Waiting on principal, where only the four threads show; the cause traced to the rule and the script, the BRD definition giving `unassigned` as an owner while `scripts/forge-ledger.py` and the ledger template take only a TBC whose owner is the principal, and `blocks estimation` read by nothing; with the threads closed the overview could say that nothing waits; two proposals, `owner: unassigned` taken into Waiting on principal, and a separate `Estimation blockers` section for the questions that have an owner but block estimation. With the principal's reply of 2026-11-11: the matter in work, an answer promised with what changes.
- **Origin:** https://github.com/pche-broken-artist/forge-of-thought/discussions/10, opened by a visitor on 2026-11-09; downloaded with its one comment on 2026-11-19.
- **Date:** 2026-11-09, from the content
- **Form:** text
- **Role:** *(inferred)* the report from which the thread on the open questions of a BRD the ledger does not show is opened; the author's case, the places he traced the cause to and his two proposals, with the principal's reply of 2026-11-11.
- **Use for:** how the gap shows in a real BRD; the sites in the definition, the script and the template; the two proposals to judge when the thread is settled; what was promised to the author.

### `discussion-13-fork-cannot-follow-the-engine.md`
- **What:** GitHub discussion #13 (Ideas), "A forked repo cannot follow the original one from the Forge in terminal: "/pull" reads the fork only": CONTRIBUTING sends a contributor to a fork and says that the fork's main stays clean for the upgrades of the engine, while the forge has no way to bring them in; `scripts/forge-pull.py` reads the remote named `origin` and no other, on a fork the fork, which does not move when the engine does, so `/pull` says "up to date" while the engine has gone on, until the fork is synced on GitHub or git is run by hand against a second remote; read from the script and from how a fork works, not from a release missed; the wish, that a fork follows the engine through the forge's own door, or at least that `/pull` says the origin is a fork and cannot tell whether the engine has moved. With the principal's two replies of 2026-11-19: the finding real; bringing the upgrade in not wanted in the forge now, the forge being no wrapper around GitHub, a fork kept current by hand; the smaller half to be considered, not now; CONTRIBUTING corrected and the discussion closed.
- **Origin:** https://github.com/pche-broken-artist/forge-of-thought/discussions/13, opened by a visitor on 2026-11-13; downloaded with its two comments on 2026-11-19.
- **Date:** 2026-11-13, from the content
- **Form:** text
- **Role:** *(inferred)* the report from which the thread on a fork that cannot follow the engine is opened; answered and closed on 2026-11-19.
- **Use for:** how the gap shows on a fork and where the script reads the origin; the two levels of the author's wish; what the principal answered and what he left to be considered.

### `discussion-17-one-tbc-shape-across-the-chain.md`
- **What:** GitHub discussion #17 (Ideas), "Open questions in user stories should be TBC items — and one TBC shape across the chain": an open question is written in different shapes across the chain, and a user story carries its questions as free text, `<question> → <owner>` (POS.2010, `templates/user-stories.md`), so that a question in a story cannot be cited by the item of the parent that takes its answer, cannot be marked as blocking the delivery and is not seen by the ledger, whose Waiting on principal takes no free text without an ID (POS.1620); the reason POS.2010 gives, the shape of the export, is held to bind the render and not the source; a table of the fields a TBC carries in each layer; two proposals, a question of a story as a TBC item inside its story, and one set of fields for a TBC in every layer, `owner`, `closed by` and a single `blocker: yes | no` in place of `blocks estimation` and `Blocks realisation`, what done means staying in each layer's definition; two questions to the maintainer, whether the inline form in stories was a deliberate choice beyond the export format and whether the differences between the layers have a reason not written down.
- **Origin:** https://github.com/pche-broken-artist/forge-of-thought/discussions/17, opened by a visitor on 2026-11-24; downloaded without comments on 2026-11-24.
- **Date:** 2026-11-24, from the content
- **Form:** text
- **Role:** *(inferred)* the proposal that a question of a user story becomes a TBC item and that a TBC carries one set of fields in every layer; the author's case, the table of the fields each layer carries today, his two proposals and his two questions to the maintainer.
- **Use for:** what the author found and why, in his words; the fields each layer carried on 2026-11-24; the two proposals to judge and the two questions to answer when the discussion is answered.

### `discussion-15-commit-message-shape.md`
- **What:** GitHub discussion #15 (Ideas), "Commit messages: Conventional Commits type plus the seven rules of a good commit message": `/save` and `/release` draft a one-line English commit message, the commits of the engine and of the forge's own project with the prefix `forge:`, in practice often a sentence several hundred characters wide that holds the whole round and that `git log --oneline`, GitHub's commit list and most tools cut off after its first words; proposed, every commit message drafted in one shape: a subject `<type>: <description>` with the type from Conventional Commits, the description in lower case, in the imperative and with no full stop, the subject at most 50 characters; a body after a blank line, wrapped at 72 columns, saying what changed and why, after the seven rules of Chris Beams, "How to Write a Git Commit Message"; no scope by default and the prefix `forge:` dropped, the repository already saying what a commit is about; the history companions staying the primary record and the release notes still derived from them; one engine commit shown as it is and in the proposed shape; four questions left to the maintainer, whether anything depends on the prefix, whether the shape is checked anywhere or only drafted, whether a `/release` commit has a type of its own, and whether 50 and 72 are too tight.
- **Origin:** https://github.com/pche-broken-artist/forge-of-thought/discussions/15, opened by a visitor on 2026-11-24; downloaded without comments on 2026-11-24.
- **Date:** 2026-11-24, from the content
- **Form:** text
- **Role:** *(inferred)* the proposal that every commit message of the forge is drafted in one shape, a short subject with a Conventional Commits type and a wrapped body, without the prefix `forge:`; the author's reasons, his example of one commit in both shapes and his four questions to the maintainer.
- **Use for:** what the author proposes and why, in his words; the example of one commit as it is and in the proposed shape; the four questions to answer when the discussion is answered.

### `discussion-19-overview-beside-the-walkthrough.md`
- **What:** GitHub discussion #19 (Ideas), "Change The Conversation Paradigm": a proposal of a working method "Overview" beside the walkthrough, one of the two to be chosen; a list of open items, findings, challenges, threads and TBC items, can today be worked only as a walkthrough (POS.0850), one item per message in Claude's order of weight, while many items cannot be decided by the principal alone, the answer lying with a stakeholder offline, so that the principal needs to see the whole list first and decide what to take up, when and with whom; five requirements, each with why and why it works, headed as found by the forge itself: all open items seen at once, one line each with the file that holds the full text; the items grouped by the person who can answer them; the principal selecting which items are worked now and in what order, a selection being no verdict; every verdict still given in a walkthrough, one item per message; the items not selected staying open, not parked; the answers obtained offline coming back through `/ingest` and then the intent by the principal's explicit act, with provenance.
- **Origin:** https://github.com/pche-broken-artist/forge-of-thought/discussions/19, opened by a visitor on 2026-11-25; downloaded without comments on 2026-11-26.
- **Date:** 2026-11-25, from the content
- **Form:** text
- **Role:** the proposal from which the thread on one head against several is opened; set aside for deeper thought, the principal's word of 2026-11-26.
- **Use for:** the author's premise and his five requirements with their reasons, in his words; what to answer in the discussion when the thread is settled.

### `issue-16-profile-without-login.md`
- **What:** GitHub issue #16, "forge-engine.py: the per-run profile does not carry the antigravity login, so every run stops at "Authentication required"": `/research --deep --engine antigravity`, which runs `scripts/forge-engine.py antigravity` with the per-run profile, ends at every run with `Authentication required` and `Waiting for authentication` and waits until the timeout, the run being non-interactive with stdin closed; a packet of one sentence fails the same way and passes at once with `--no-profile`; the cause as the reporter sees it, `agy` keeping its login in files at the root of `~/.gemini` (`oauth_creds.json`, `jetski-standalone-oauth-token`) while the profile the script builds under `tmp/research/.home/.gemini` holds only `antigravity-cli/` and `config/`; why the check of 2026-10-24 in the script's header found the login, he does not know; two suggestions, the profile reaching the login files without the deny rules opened, and an authentication answer recognised so that a run stops at once with a plain message; seen on macOS 27.2.1 with agy 1.5.4, 1.5.13 and 1.5.16, Forge 7.0 at intent 7.11.
- **Origin:** https://github.com/pche-broken-artist/forge-of-thought/issues/16, opened by a visitor on 2026-11-24; downloaded without comments on 2026-11-26.
- **Date:** 2026-11-24, from the content
- **Form:** text
- **Role:** the report from which the missing login of the per-run profile is worked.
- **Use for:** how the failure shows and how the reporter isolated it; where he found the login files and what the profile holds; his two suggestions; the versions and the system it was seen on.

### `discussion-22-renumbered-finding-closed-record.md`
- **What:** GitHub discussion #22 (Ideas), "A renumbered finding's old `closed` record resolves another finding of the same number": POS.0220 gives the younger of two items with one number a new one, with a `changed` record and its `Was`, and POS.1790 keeps the records of both sides of a merge under their own numbers; together they leave a case open for an item whose state the ledger reads from its newest record (a finding, a challenge, a brief's mining state): the side merged second carries a `closed` record under the old number, which after the merge is the newest one for the other side's finding of that number, so that the ledger shows that finding resolved by a resolution not its own and the renumbered one open; met at the porting of a branch onto `main` (forge intent 7.26), where FND.4390, FND.4410, FND.4440 and FND.4450 read the branch's resolutions, and settled there by restating records, one `closed` record for each renumbered finding under its new number and one for each of `main`'s findings giving back its own resolution; proposed, that POS.0220 say this step itself, so that whoever settles a clash does it as part of the renumbering and not only when a check notices.
- **Origin:** https://github.com/pche-broken-artist/forge-of-thought/discussions/22, opened by a visitor on 2026-11-29; downloaded without comments on 2026-11-29.
- **Date:** 2026-11-29, from the content
- **Form:** text
- **Role:** *(inferred)* the report that a `closed` record left under an old number shadows the state of another finding after a merge, and the proposal that POS.0220 carry the restating of the records of state as a step of the renumbering.
- **Use for:** how the case arises from POS.0220 and POS.1790 together; the four findings it was met on and how it was settled; the step proposed for POS.0220, to judge when the discussion is answered.
