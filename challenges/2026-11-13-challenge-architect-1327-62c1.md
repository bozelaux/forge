---
date: 2026-11-13
project: forge
target: intent v7.4
reviewed: 10-intent.md 7.4 (whole, with the SAD positions POS.2030 to POS.2090, FCT.0010 to FCT.0030 and REJ.0560 read closely); 10-intent.history.md (records of 7.3 and 7.4); 00-brief-sad.md 0.1; threads/THR.0640.md, threads/THR.0860.md; decisions.md (DEC.0440 to DEC.0500); 40-solution-design.md 0.65 (SOL.0940); research/2026-11-10-sad-architecture-content/00-plan.md (synthesis and Claude's view); .claude/skills/forge/states/sad.md (uncommitted, read as the realisation of the positions); the list of earlier files in challenges/
reviewer: challenger persona architect (solution architect, isolated context)
---

# Peer review (architect) — 2026-11-13

## Overall read
The intent describes a mature, self-describing engine. Most of it has already been challenged several times. The new matter in 7.3 and 7.4 is the SAD, a seventh layer of the chain. It came from a brief at 0.1, was mined in one round as an exception to the freeze in DEC.0440, and was built the next day with no trial on real work. That makes it the least-tested part of the intent and the reason for this review. The rest of the intent is not challenged again here: its main open issue, that the intent carries mechanism, already stands as CHL.0640 and CHL.0690 in THR.0640.

What the SAD wants is sound and grounded in the research: an authored inventory of building blocks and interfaces, each classified, citing rather than restating. The weak point is how it relates to the solution design. POS.2060 and POS.2070 make the SAD a sibling that may come first, that the board approves, and that nothing below has to obey. That relation contradicts itself in three places:
- what the approval binds;
- who makes the decisions a pre-design SAD needs;
- which parent the drift guard compares it with.

## Challenges

### CHL.0740 — A SAD made before the design either solves in the intent or binds nothing
- **Severity:** dealbreaker (for the stated purpose of POS.2070, not for the SAD as a whole)
- **Challenge:** POS.2070 exists so that "the architects can judge the impact of a change before it is designed". A pre-design SAD carries its elements in full, and choosing those elements — that interface X will exist, that system Y is changed rather than replaced — is architecture decision-making. POS.2080 forbids the SAD to make decisions of its own. The definition says a decision nobody has made goes up as a thread of the intent. POS.2060 says only what the architects *decide* goes up and binds; the solution design never reads the SAD. That leaves two outcomes, and both fail:
  - (a) Every element choice of a pre-design SAD becomes an intent position or constraint. The intent then holds the solution's inventory, which is the opposite of POS.1390 and of the pressure THR.0640 is meant to relieve.
  - (b) Only the few explicit rulings go up. The rest of what the board approved does not bind: the design is free to diverge, and the SAD "yields" (POS.2070) and is silently rewritten to the new impact.

  Nothing in the intent says that a SAD which yields after approval goes back to its approver. The approval is "the instance's act" outside the forge (POS.2090), so nothing would even notice that the approved version is no longer the current one.
- **Why it matters:** The board believes it approved an impact. What gets built is whatever the design later decided, and the forge's records show approval of a version nobody builds. This is the most likely first real failure once a SAD is used as POS.2070 intends.
- **What would change my mind:** A position saying which of the two holds. Either the approval of a pre-design SAD is lifted into the intent as constraints in full, accepting solution content there by name. Or a SAD that yields after approval is said to need the approver again, and its version shows that.
- **Epistemic status:** my judgement

### CHL.0750 — The cheaper alternatives were never weighed; "artefact or pure render" set up the render to lose
- **Severity:** major
- **Challenge:** The brief's open question was framed as "a layer, a render, or an artefact holding the classified inventory". The round settled it with the argument that classification is a judgement no model supplies. That argument defeats only a render built from layers that hold no classification. Two options already in reach were not recorded as weighed:
  - **(1) A category field on the solution design's parts, with the SAD as a render.** The research's own card 10 reports this shape: the authored part upstream in a specification, the document rendered from it. Its synthesis named it as one of "the two shapes worth carrying into the brief". The mining record does not say it was taken up or rejected.
  - **(2) The pre-design impact as a work product (POS.1520).** This is the "quick look" mechanism POS.1810 already uses for a BRD: the architects' rulings go intent-first, and the classification lands in the design once it exists.

  The chosen shape costs a seventh artefact, a definition, a template, a genre, two prefixes, a calibration of the critic's contract, and a rework pass every time the design changes (POS.2070). Neither the intent nor SOL.0940 states that cost against these alternatives. SOL.0940's "Choice" weighs only reviewers and the genre.
- **Why it matters:** POS.1420 asks each part to say what it was chosen against. Here the core choice, a separate artefact against a field plus a render, has no recorded alternative, and the chosen option is the most expensive one to run and to change.
- **What would change my mind:** A record showing that the field-on-SOL option or the work-product option was weighed and why it lost. The likely reason is that a SAD must exist where no solution design ever will. If so, that should be a stated position, because today the intent says nothing about projects with a SAD but no design.
- **Epistemic status:** my judgement; the card-10 shape is the research's (single-engine, one talk report)

### CHL.0760 — Two parents break the drift guard
- **Severity:** major
- **Challenge:** POS.0410 rests the essence lens on an invariant: "every layer has exactly one parent, so no arrow is ever typed". The SAD has two inputs: the lowest layer above it, and the solution design when one exists. The SAD "stands beside the design, not below it" (mining record), yet it is numbered 50, below 40. Its definition sends `/critique essence` against "the layers the SAD draws on", in the plural. So the one guard the intent sets against drift (POS.0810, POS.1100) has no defined parent for this artefact. Meanwhile the specific drift POS.2070 creates — elements still carried in full after the design now holds them — has no check, because the check is deferred to the first real SAD (THR.0860).
- **Why it matters:** The SAD's main promise is that it restates nothing and cites everything. That holds only if something notices when a citation goes stale or a carried element should have become a citation. As written, nothing is guaranteed to.
- **What would change my mind:** A position saying which layer is the SAD's parent for the essence comparison, and the design either becoming that parent or explicitly not. Alternatively, an amendment to POS.0410's single-parent invariant, with what it then costs.
- **Epistemic status:** my judgement

### CHL.0770 — The single-principal model fits the SAD only when one person owns the whole chain
- **Severity:** major
- **Challenge:** POS.2090 has the SAD worked by "the principal of the project … whoever brought the request", and "cite by ID, never restate" (POS.2030) requires the REQ, BR and SOL IDs to sit in the same project. POS.0700 says the chain never spans two principals. POS.1800 has the analyst run a project of his own, and POS.1810 turns someone else's document into a work product, not an artefact. In common practice the architect who writes a SAD receives the requirements from analysts or a business owner. Under the forge's own rules that architect can make an artefact SAD only by first handing over an intent from the received file, and then cites his own re-derived IDs rather than the analysts' items. The citation discipline, which is the SAD's main benefit, then points at a copy. The intent does not describe this situation.
- **Why it matters:** Of the SAD's three readers in POS.2090, analysts read it "as a source or a confirmation of their own work". That confirmation is only meaningful if the SAD cites their items, which the model does not allow across projects.
- **What would change my mind:** A statement that the SAD is meant only where the principal owns the chain from intent to SAD, with the cross-principal case explicitly left out. Or a position on citing another project's artefacts by ID, extending POS.0970's cross-repository citation beyond libraries.
- **Epistemic status:** my judgement; that architects usually receive rather than own the requirements is common practice, not verified here

### CHL.0780 — Hypotheses written as settled positions, in reverse of the forge's own order of birth
- **Severity:** major
- **Challenge:** POS.1430 and POS.1780 set the order for a kind that needs a trial: the brief, then the pair built and tried on real work, then the position. The BRD (trial of 2026-10-23) and the user stories (trial of 2026-11-02) were born that way, and both trials changed their positions. The SAD went the other way round:
  - positions on 2026-11-12;
  - the kind built on 2026-11-13;
  - "not yet tried on real work" (SOL.0940);
  - the brief left at 0.1.

  POS.2070's rework pass, the four-category axis chosen over card 8's two axes, and the interface shape are all untested. They are written as "Present shape" with nothing in their wording saying they are hypotheses. DEC.0490 justifies the exception by the risk of losing the round. That justifies writing it down. It does not justify writing it as settled positions rather than as a brief or a thread.
- **Why it matters:** The forge's own history shows what follows: positions that a trial rewrites, history records explaining the rewrite, and the intent growing in exactly the way THR.0640 is trying to reverse.
- **What would change my mind:** A real SAD worked through the definition that leaves POS.2040 to POS.2070 standing unchanged. Or the positions marked as awaiting that trial, the way POS.0830 marks the per-prompt hook as "a writing rule still, not a claim".
- **Epistemic status:** my judgement, grounded in the project's own record

### CHL.0790 — One axis of four cannot show a replacement, the impact a board most needs to see
- **Severity:** minor
- **Challenge:** With new, used, changed and eliminated as the only categories, a replacement appears as one element eliminated and an unrelated element new. Nothing links them: no consumers moved across, no data migrated, no overlap period. TOGAF's "transition" and "replace", and the second axis in card 8, carried exactly this, and the round dropped them. The interfaces that move from the old element to the new one can each be classified, but the move itself is nowhere.
- **Why it matters:** POS.2070's stated reader is an architect judging impact, and for an architect and for operations (POS.2090) the most consequential impact is usually a replacement and its migration.
- **What would change my mind:** The first real SAD showing that replacements can be read clearly from paired elements and interfaces without a link, or that the definition's Effect field carries the link adequately.
- **Epistemic status:** active debate; the research reports that no standard or tool owns a category set (FCT.0020)

## What is strong
- Refusing to put TOGAF text into the sources (REJ.0560) is a clean call on licensing.
- The interface as an element of its own with its own category (POS.2050) is right and fills a gap the research found.
- Leaving element lifecycle to the organisation's repository (POS.2040) avoids a wheel the forge would build badly.
- The definition's rule that the as-is architecture comes only from the principal or a source he names, never from Claude's knowledge, is the right guard against fabrication.

## Questions I cannot answer from the documents
- Is there a real project waiting for a SAD now, and does its principal own the chain from intent to SAD, or does he receive the requirements from someone else?
- In practice, is a pre-design SAD (POS.2070) the common case or the exception? Challenges one and two weigh very differently depending on the answer.
- When an architect or board approves a SAD, do they approve the inventory as a whole, or only the specific rulings on keep, change and remove?
- Was the card-10 shape (classification upstream, SAD rendered) put to the principal in the round of 7.3 and declined? If so, for what reason?
