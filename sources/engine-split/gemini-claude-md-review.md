Analyzed SKILL.md:L1-131
Analyzed critic-essence.md:L1-70

Tady je hotová zpráva připravená rovnou ke zkopírování pro Claude — je napsaná v jazyce a pravidlech Forge (`Kind, not count`, `Prime directive 10`, `Intent-first`, `walkthrough`), aby si Claude nálezy sám ověřil proti disku i `projects/forge/10-intent.md` a prošel je s tebou po jedné položce:

````markdown
Mám tu externí review našeho `CLAUDE.md` (aktuálně 606 řádků / ~37 KB v kontextu každého turnu i subagenta). Zatím nic nezapisuj a neměň. Ověř si prosím jednotlivé body proti `CLAUDE.md`, `.claude/`, `scripts/` a (pokud je přítomný) `projects/forge/10-intent.md` a pojďme je projít jako **walkthrough** (po jedné položce podle váhy, s ohledem na *Intent-first*, *Prime directive 10* a *Kind, not count*).

---

# Review: `CLAUDE.md` — Kind-based boundary & single-source-of-truth audit

## Core thesis (Kind, not count)
`CLAUDE.md` claims to be the *universal core*, yet it currently mixes three distinct kinds of content:
1. **Always-on session conduct & core invariants** (needed on every turn) — *belongs in `CLAUDE.md`*.
2. **On-demand reference catalogues & directory trees** — *belongs in `.claude/reference/`* (following the pattern already established for `commands.md` and `id-prefixes.md`).
3. **Skill-owned procedures, reviewer-authoring mechanics, and engine-development rules** — *belongs in the owning `SKILL.md`, `*-contract`, `.claude/rules/`, or `projects/forge/CLAUDE.md`*.

---

## Findings

### 1. [high] [boundary / reference] — Project & library directory trees live in `CLAUDE.md` with rules buried in tree comments
- **Location:** `CLAUDE.md`, `## Repository layout` (lines 292–414) vs. `.claude/reference/repository-layout.md`
- **Issue:** `.claude/reference/repository-layout.md` already exists for the engine root, while 116 lines (20 % of `CLAUDE.md`) hold the ASCII trees of `projects/<slug>/` and `projects/lib-<name>/`. Worse, substantive rules and format edge cases are tucked inside tree comments (`md2video`, `.html-player.js`, `renders/<recipe>.png` (`SOL.0940`), migration relics `<file>.history.archive.md` and `ledger.archive.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, Claude Code `/export` note).
- **Why it matters:** Every turn pays ~120 lines of directory catalogue that is only needed when looking up a path, while splitting repository layout across two files blurs ownership.
- **Suggested fix:** Consolidate the full directory layout (engine root + thought project + library) into `.claude/reference/repository-layout.md`. Keep `CLAUDE.md#Repository layout` as a short signpost (~8 lines) stating only the session invariants (`projects/*` are independent git repos outside the engine repo, `tmp/` is never a source of truth, full layout in `.claude/reference/repository-layout.md`), and move any real rules out of ASCII comments to their owning sections/skills.

### 2. [high] [single-source-of-truth] — Triple duplication across `Prime directives`, `Working methods`, `walkthrough/SKILL.md`, and `hook-walkthrough.py`
- **Location:** `CLAUDE.md`, `## Prime directives` (lines 35–94) & `## Working methods` (lines 95–183); `.claude/skills/walkthrough/SKILL.md`; `scripts/hook-walkthrough.py`
- **Issue:** Several mechanisms are stated in three or four places (violating Prime directive 10):
  - *Write once per round:* explained in Prime directive 9 (lines 70–84), repeated in `Working methods → Walkthrough` (lines 103–104), repeated as its own bullet `One write per round` (lines 151–153), and detailed in `walkthrough/SKILL.md` (lines 88–109).
  - *Walkthrough & verdict line `(a)ccept / (m)odify / (q)uestion / (r)eject / (p)ark`:* stated in `Walkthrough` (lines 100–113), restated in `Step by step` (lines 128–136), owned in full by `.claude/skills/walkthrough/SKILL.md` (lines 41–79), and injected on every prompt by `scripts/hook-walkthrough.py`. Lines 109–113 also describe how the hook is wired in `.claude/settings.json` (an engine wiring detail already owned by `settings.json` and `repository-layout.md`).
  - *Elicitation:* split across Prime directive 1 (lines 36–45), `Elicitation interview` (lines 137–139), and `walkthrough/SKILL.md` (lines 81–86).
- **Why it matters:** Restating the same conduct rules in slightly different words across 150 lines increases drift risk and dilutes attention on the rules that have no hook backing them.
- **Suggested fix:** Keep one crisp statement per rule in `CLAUDE.md`, drop the `hook-walkthrough.py` wiring commentary, merge overlapping bullets (`One write per round` ↔ Prime directive 9; `Elicitation interview` ↔ Prime directive 1 / `Walkthrough`), and let `.claude/skills/walkthrough/SKILL.md` own the mechanics of items, verdicts, and write-up.

### 3. [medium] [single-source-of-truth] — `Document chain` restates procedures owned by `/ingest`, `/render`, `/publish`, `/work`, and `/document`
- **Location:** `CLAUDE.md`, `## Document chain` (lines 235–291)
- **Issue:** Beyond defining the chain and truth boundaries, the section specifies `scripts/doc2md.py` extraction, `sources/<slug>/` bundle mechanics, `00-INDEX.md` skeleton behaviour, the two-step `/render` vs. `/publish` pipeline, GitHub Pages public folders (`docs/videos/`, `docs/articles/` via `## Making` `output:`), and the five-section outline of `/document`. Each of these is already owned by `.claude/skills/ingest/SKILL.md`, `render/SKILL.md`, `publish/SKILL.md`, `work/SKILL.md`, `document/SKILL.md`, and `docs-contract/SKILL.md`.
- **Why it matters:** A session working on an intent or assignment never needs screenplay/GitHub Pages output rules or `doc2md.py` details until the corresponding command runs and loads its skill.
- **Suggested fix:** Narrow `CLAUDE.md#Document chain` to core boundaries: (1) artefact definitions live in `.claude/skills/forge/states/<state>.md`, brief + intent form the trunk, downstream layers are optional; (2) `sources/` are immutable, never enter the intent without the principal's explicit act, and `00-INDEX.md` tracks no state; (3) authorship separates chain artefacts from renders (recipes are iterated, renders are generated and never hand-edited); (4) `docs/` is generated from `docs-map.md`. Cite the owning skills for everything else.

### 4. [medium] [boundary / audience] — Engine-development rules and command preconditions sit in the universal core
- **Location:** `CLAUDE.md`, `## Persistence (git)` (lines 437–462) and `## The system's own project` (lines 587–598)
- **Issue:**
  - `Portability` (lines 437–453) defines how to write Python 3.8+ scripts in `scripts/`, `pathlib` usage, module docstrings, shared helper modules (`forge_repos.py`, etc.), and the CI matrix in `.github/workflows/tests.yml`. Users forging thought projects never edit `scripts/`.
  - Lines 454–460 restate `main`-branch and origin preconditions of `/release`, `/publish`, `/document`, and `/migrate`, which each skill already enforces.
  - `The system's own project` explicitly notes that `projects/forge/` is *"needed by no user (POS.1980)"*, yet explains its two-commit engine release mechanics here.
- **Why it matters:** Engine-maintainer rules pollute every normal thought-project session.
- **Suggested fix:** Move Python/script authoring and engine release rules to `projects/forge/CLAUDE.md` or a path-scoped rule file (e.g. `.claude/rules/` scoped to `scripts/**`, `tests/**`, `.github/**`), or `.claude/reference/`, leaving only a 1–2 line pointer in `CLAUDE.md`. Leave command preconditions to their owning skills.

### 5. [medium] [single-source-of-truth] — `Isolated reviewers` mixes runtime rules with reviewer-authoring architecture
- **Location:** `CLAUDE.md`, `## Isolated reviewers` (lines 551–568)
- **Issue:** Half of the section explains how `.claude/agents/<kind>-<name>.md` files are built from `templates/*-definition.md`, how `skills:` front-matter preloads `*-contract`, and what a `## Lens` section may or may not override. That architecture is owned by `.claude/skills/new-reviewer/SKILL.md` and the three `*-contract/SKILL.md` files (and verified by `check-single-source-of-truth`).
- **Why it matters:** Only `/new-reviewer` and edits to `.claude/agents/` need the file-construction contract; normal sessions only need isolation rules, the three reviewer roles, and invocation rules.
- **Suggested fix:** Keep in `CLAUDE.md#Isolated reviewers`: (1) the universal subagent isolation & no-instance-facts rule, (2) the strict separation of `critic` (document quality), `challenger` (substance), and `check` (conformance), and (3) manual invocation + walkthrough settlement. Point to `*-contract` and `/new-reviewer` for agent/lens file structure.

### 6. [low] [clarity] — Edge-case exceptions, migration relics, and dense multi-clause prose
- **Location:** `CLAUDE.md`, `## Document kinds`, `## Persistence (git)`, `## Versioning & status`, `## ID scheme`
- **Issue:** Rare exceptions (ID collision renumbering under `POS.0220`, 5-digit IDs beyond `9999`, legacy `.archive.md` files) and 60–90-word semicolon-chained sentences make core rules harder to scan reliably under long context.
- **Suggested fix:** Rewrite core invariants as short, atomic sentences/bullets and leave rare mechanical edge cases to `forge-check.py`, `history/SKILL.md`, or `.claude/reference/id-prefixes.md`.

---

## Guardrail to check before proposing edits
Across `scripts/` (`docs_map.py`, `forge-check.py`, `hook-git.py`, etc.), `tests/` (`test_docs_map.py`), `templates/`, and `.claude/` (`check-engine.md`, skills), there are ~60 citations of `CLAUDE.md, <Section>` and `CLAUDE.md#<Heading>`.
Please check these references first so that **top-level `##` headings remain intact as stable signposts** (just as `## Commands` and `## ID scheme` already work today), or flag wherever a reference or `POS` in `projects/forge/10-intent.md` would need updating first.
````