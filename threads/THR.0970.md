---
id: THR.0970
concerns: intent
origin: the principal
owner: PCHe
priority: high
status: closed
---

The status line trial (`tmp/statusline-forge.py`, switched on in
`.claude/settings.local.json`) shows too much and is to be cleaned
up, and whether it ships with the forge is to be decided. It prints
three lines: the session (model, effort, context, prompt cache, rate
limits, cost and time), git (the engine, the forge's own project,
the other projects with unsaved changes) and the forge (intent and
design versions, briefs waiting, open threads, open findings,
CLAUDE.md size). Today it was given the project slug last named in
`/forge`, read from the session's transcript, and the session name,
so that several terminals on one project can be told apart; the tab
titles stay the terminal's, renamed by hand. Two things close the
thread: what the status line shows after the cleanup, and whether it
ships with the forge as an optional piece each user switches on, never
required, or stays the principal's own trial. Opened 2026-11-29.

2026-11-29, closed: the status line was cut to two lines, where the
session is and what is unsaved, with the thread taken up or the
count of the open ones, and it ships with the forge as an optional
default each user switches on for himself, never over his own
unasked; decided in POS.2090, realised in SOL.1030 by
`scripts/forge-statusline.py`.

<!-- Shape: templates/thread.md -->
