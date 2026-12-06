---
date: 2026-12-06
project: forge
check: engine
target: engine root
reviewer: check engine (isolated context)
---

# Check (engine) — the engine — 2026-12-06

1 finding

## Findings
### FND.5490 — low — The header of the `/research` skill says every research runs on two model families into a bundle with a synthesis, which its own body, the table of commands and the intent make one of three cases
- **Where:** C:\pche\_dev\forge-of-thought\.claude\skills\research\SKILL.md:2 (description: "Research a topic from a plan the principal confirms first, on two model families, into a bundle of notes with a synthesis"), against the same file :8-20 (`--deep` on the session model alone; the second engine only with `--engine <name>`; `--quick` one card, "no second engine, no synthesis, the note filed as a single note"), C:\pche\_dev\forge-of-thought\.claude\reference\commands.md:26 ("research a topic from a plan the principal confirms first, quick or deep; indexed") and C:\pche\_dev\forge-of-thought\projects\forge\10-intent.md:1605-1611 (POS.1860, the two depths) and :1635-1638 (POS.1870: "The second engine is asked for by name, not the default of `--deep` ... a research on the session model alone stays a deep research"). The description is what `/man research` prints as the command's purpose (C:\pche\_dev\forge-of-thought\.claude\skills\man\SKILL.md:29).
- **Rule:** the table of commands and the skills say the same command (this check's Lens, point 1); POS.1860 and POS.1870 of the forge intent, honoured by the core documents (Lens, point 2).
- **Fix:** immediate fix: word the description as the table's row has it, quick or deep, a second model family where `--engine` names one, a note or a bundle with a synthesis.
