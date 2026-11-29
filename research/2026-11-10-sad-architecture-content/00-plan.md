---
date: 2026-11-10
project: forge
topic: the content of an architecture document of one solution (SAD)
status: immutable
engines: claude
derived_from: the principal's word of 2026-11-10; research/2026-10-03-how-a-solution-design-is-built.md
---

# The content of an architecture document of one solution (SAD)

## Summary

No standard owns "solution architecture document": ISO/IEC/IEEE
42010 speaks of an architecture description and prescribes its kinds
of element, not its content; arc42 gives a content outline of twelve
sections; TOGAF 10 has the Architecture Definition Document as a
deliverable signed off by its stakeholders and adapted to purpose,
whose content list could not be read, because every page of the
TOGAF text at its publisher now sits behind a login. The standard is
a free evaluation download after registration, and its licence
forbids using it to train or develop generative AI systems.

The four categories are a variant of TOGAF, not its words. TOGAF
10's gap analysis, read at source through an archive snapshot, has
Included, New and Eliminated; its migration planning has new,
retain, transition and replace; neither has "changed", and
"deprecated" (still present, on the way out) is softer than
Eliminated. ArchiMate 3.2 models states and the gap between them and
leaves the kind of difference open. EA tools keep an element's
lifecycle phase apart from a planned disposition and from its role
in one change; "changed" has no lifecycle home anywhere. TOGAF puts
interfaces inside a building block's specification and gives no
template for an interface; arc42 gives none either.

On artefact against recipe the notes converge: an architecture
document in practice is assembled, the inventory from a model, the
decisions, the rationale and the classification from a person. Two
findings bear on the brief's own premises: both standards place
deployment and operation inside an architecture description, so a
SAD that leaves them out must say so as its own choice; and public
templates name technical readers, a board only as an approver, so a
board, a supplier and analysts as readers is the brief's own choice.
One engine ran, so there is no second voice to compare.

## Plan (confirmed 2026-11-10)

### Purpose

The research grounds the brief `sad`: a possible new kind in the
chain, an architecture document of one solution that records what
the solution is built from (building blocks and interfaces, each
classified as new, used, changed or deprecated), gathers the
architecture decisions made across the chain, and is read by an
architecture board for approval, by a supplier as a basis and by
analysts as a source or a confirmation of their own work. Its first
open question is whether the SAD is an artefact of the chain or a
render from a recipe. Already known: the note
`research/2026-10-03-how-a-solution-design-is-built.md`, which
surveyed arc42, C4 and decision records for the solution design
layer, read the standards through secondary pages only and did not
cover TOGAF. No source of the project bears on the topic.

### Perspectives

- the standard, TOGAF 10 at source: cards 2, 3, 4, 5;
- the neighbouring standards, ISO/IEC/IEEE 42010 and arc42, and
  ArchiMate: cards 6, 7;
- the practice, public templates and EA tools: cards 8, 9;
- the readers, an architecture board, a supplier, analysts: cards
  5, 9;
- the forge's question, artefact or recipe: cards 1, 10.

### Assumptions

The TOGAF Standard, 10th Edition, and the ArchiMate 3.2
Specification are readable online at The Open Group without a
purchase; where a chapter is gated, the card says so and falls back
to The Open Group's own guides, marked as secondary. ISO/IEC/IEEE
42010:2022 is a paid standard: its content is read from the
publishers' official descriptions and the maintainers' site, never
from an unofficial copy. Public SAD templates exist in enough number
and variety. What would make the plan rethink: card 1 finding that
the field names the document differently, or that a synthesis
already answers cards 2 to 9.

Premortem, answered by Claude: the research is done and missed that
"SAD" is not a term of any of the standards read, and that new,
used, changed and deprecated is the practice's vocabulary, closer to
the impact states of EA tools than to TOGAF's gap analysis; cards 1,
4 and 8 are there to catch it.

### Left out

Nothing of the principal's own environment enters the plan, the
packets or the notes: no name of a person, an organisation, its
tools, repositories, templates, boards, products or systems, nor a
mention that one exists; the plan is general by the principal's
word. Publishers of standards and vendors cited as public sources
are not of that environment and are cited as any source is. Earlier
editions of TOGAF, except where the 10th Edition is unreachable and
an earlier text is the only route, said so. The modelling notations
beyond ArchiMate (UML, SysML, C4 as notation), since the SAD's
question is its content and not its drawing; C4 and its tooling come
in only where card 10 meets them as a way of generating a document.
Courses, certification material and vendors' marketing.

### Cards

#### Group A: the field's words

#### Card 1: an existing synthesis and the field's words
- **Question:** does a comparison already exist of what an
  architecture document of one solution holds across TOGAF 10,
  ISO/IEC/IEEE 42010:2022 and arc42, and by what names does the
  field call that document (solution architecture document, software
  architecture document, architecture definition document, others)?
- **Why it matters:** the brief must name the kind and its boundary
  to the solution design, and the other cards may need rewording in
  the field's own terms.
- **What would answer it:** a published comparison or survey; the
  names as used by the standards' own pages.
- **Where to look:** the standards bodies' pages (The Open Group,
  ISO, arc42), academic surveys of architecture documentation,
  practitioner glossaries; must turn up: the TOGAF 10 definition of
  the Architecture Definition Document, arc42's own description.
- **Disconfirming query:** "solution architecture document" is not a
  defined term of any standard; expected: it is a practice term
  with no single definition.
- **Stop rule:** a differently worded query brings nothing new and
  each of the three standards has a primary page; about ten to
  fifteen pages opened.

The return of card 1 may rewrite the wording of the other cards.

#### Group B: TOGAF 10 at source

#### Card 2: the TOGAF 10 Architecture Definition Document
- **Question:** what does TOGAF 10 say the Architecture Definition
  Document holds, what is it for, who reads and who approves it,
  and how does it differ from the Architecture Requirements
  Specification and from a solution-level design? How far does
  TOGAF 10 allow an organisation to tailor the document's content
  and form, and what does it require to stay?
- **Why it matters:** it is the nearest standard counterpart of the
  SAD, and its contents decide what the brief borrows and where the
  SAD's boundary to the solution design runs.
- **What would answer it:** the text of the TOGAF Standard, 10th
  Edition, at its publisher.
- **Where to look:** The Open Group's online TOGAF 10 publication
  (the ADM phases and the content of deliverables), The Open Group's
  own guides and white papers; secondary pages only where the
  standard is unreachable, said so.
- **Disconfirming query:** the Architecture Definition Document is
  an enterprise-level deliverable, not one of a single solution;
  expected: it is used at several levels, the solution level among
  them.
- **Stop rule:** the deliverable's content list read at source and
  its place in the ADM found; about ten to fifteen pages opened.

#### Card 3: building blocks and their interfaces in TOGAF 10
- **Question:** how does TOGAF 10 define a building block, what
  separates an architecture building block from a solution building
  block, what does the specification of each hold, and where do its
  interfaces stand: as part of the block or as items of their own?
- **Why it matters:** the SAD's two kinds of element are building
  blocks and interfaces, and the brief must say whether the
  standard already gives their shape or the forge must find one.
- **What would answer it:** the text of the TOGAF Standard, 10th
  Edition, at its publisher.
- **Where to look:** The Open Group's online TOGAF 10 publication
  (building blocks, the architecture content framework and
  metamodel), The Open Group's own guides; the solution design note
  of 2026-10-03 attached for what is known.
- **Disconfirming query:** interfaces are not a first-class element
  in TOGAF's building blocks; expected: they are named in the
  block's specification and as entities of the content metamodel.
- **Stop rule:** the definition and the specification content of
  both kinds read at source; about ten to fifteen pages opened.

#### Card 4: gap analysis and the categories of elements
- **Question:** how does TOGAF 10 classify the elements of an
  architecture between the baseline and the target (gap analysis,
  transition architectures), what categories does it use, and how
  do they map to new, used, changed and deprecated?
- **Why it matters:** the four categories are the core of the SAD;
  the brief must say whether they are the standard's, a variant of
  it, or the practice's own.
- **What would answer it:** the text of the TOGAF Standard, 10th
  Edition, at its publisher.
- **Where to look:** The Open Group's online TOGAF 10 publication
  (the gap analysis technique, the phases from the business to the
  technology architecture, opportunities and solutions, migration
  planning), The Open Group's own guides.
- **Disconfirming query:** TOGAF's gap analysis has no category for
  an element that is reused unchanged; expected: it has one, for an
  element kept as it is.
- **Stop rule:** the gap analysis technique read at source with its
  categories named word for word; about ten to fifteen pages
  opened.

#### Card 5: decisions and their approval in TOGAF 10
- **Question:** how does TOGAF 10 record architecture decisions and
  their rationale, and how does an architecture document reach
  approval: the Architecture Board, the compliance review, the
  Architecture Contract; what does the board expect to see in the
  document it approves?
- **Why it matters:** the SAD gathers decisions made across the
  whole chain and is approved by an architecture board; the brief
  must say what an approvable document carries and whether gathering
  decisions made elsewhere is the standard's way.
- **What would answer it:** the text of the TOGAF Standard, 10th
  Edition, at its publisher.
- **Where to look:** The Open Group's online TOGAF 10 publication
  (architecture governance, the Architecture Board, compliance,
  contracts, the architecture repository and its decision log),
  The Open Group's own guides.
- **Disconfirming query:** TOGAF has no artefact for recording
  individual architecture decisions; expected: it has a decision
  log or its equivalent in the repository.
- **Stop rule:** the governance chapter and the place of decisions
  read at source; about ten to fifteen pages opened.

#### Group C: the neighbouring standards and practice

#### Card 6: ISO/IEC/IEEE 42010:2022 and arc42
- **Question:** what do ISO/IEC/IEEE 42010:2022 and arc42 say an
  architecture description holds: views and viewpoints, the
  building block view and its interfaces, decisions and their
  rationale; and what of it falls on the side of what is built
  from, against how it is built and how it runs?
- **Why it matters:** the brief must place the SAD against the two
  standards a reader most often brings, and draw its boundary to
  the solution design and to deployment and operations, which the
  SAD leaves out.
- **What would answer it:** the standards' own texts or their
  publishers' official descriptions; arc42's own documentation.
- **Where to look:** ISO's and IEEE's pages for 42010:2022, the
  standard's maintainers' site, arc42.org and its documentation;
  the solution design note of 2026-10-03 attached for what is known.
- **Disconfirming query:** 42010:2022 prescribes no content of an
  architecture description, only its form; expected: it prescribes
  form and leaves content to viewpoints.
- **Stop rule:** each standard has a primary page read for the
  building block or view content; about ten to fifteen pages opened.

#### Card 7: ArchiMate 3.2, gap and plateau
- **Question:** how does ArchiMate 3.2 model the change of an
  architecture (the implementation and migration elements: plateau,
  gap, work package, deliverable), and can an element be marked as
  new, kept, changed or retired between two plateaus?
- **Why it matters:** if the standard modelling language carries
  the four categories, the SAD can take them from a model instead of
  inventing them, which bears on artefact against recipe.
- **What would answer it:** the text of the ArchiMate 3.2
  Specification at its publisher.
- **Where to look:** The Open Group's online ArchiMate 3.2
  publication (implementation and migration, relationships to the
  core elements), The Open Group's own guides and examples.
- **Disconfirming query:** ArchiMate has no way to mark the state of
  an element in a gap; expected: a gap is associated with the
  elements it concerns, without a fixed set of categories.
- **Stop rule:** the implementation and migration chapter read at
  source; about ten to fifteen pages opened.

#### Card 8: lifecycle states of elements in EA tools
- **Question:** how do the tools of enterprise architecture classify
  an application, a component or an interface over its life and
  within one change (lifecycle phases, the TIME classification of
  tolerate, invest, migrate, eliminate, impact states of a
  project), and which of them match new, used, changed and
  deprecated?
- **Why it matters:** the four categories may be the practice's own
  vocabulary; the brief must say where they come from and whether a
  repository can supply them, which bears on artefact against
  recipe.
- **What would answer it:** the vendors' own documentation of their
  products, a primary source for what the product does; the TIME
  model at its originator where reachable.
- **Where to look:** the official documentation of several EA tool
  vendors, chosen for coverage and not by any one organisation's
  use; the originator's page of the TIME model.
- **Disconfirming query:** EA tools classify elements over their
  life but not by their role in one change; expected: some tools
  carry an impact or change state per project.
- **Stop rule:** at least three vendors' documentation read at
  source; about ten to fifteen pages opened.

#### Card 9: public SAD templates and the boundary to a design
- **Question:** what sections do publicly available templates of a
  solution or software architecture document hold, who do they say
  reads and approves it, and where do they draw the line between
  the architecture document and a solution design or a detailed
  design document?
- **Why it matters:** the brief must draw the SAD's boundary to the
  solution design from practice as well as from the standards, and
  check whether its readers (a board, a supplier, analysts) are the
  usual ones.
- **What would answer it:** the templates themselves, published by
  their owners.
- **Where to look:** templates published by public administrations,
  universities and standards-minded organisations, the templates of
  the architecture frameworks' own communities; a template sold or
  gated is not used.
- **Disconfirming query:** practice draws no line between an
  architecture document and a design document; expected: most
  templates keep both in one document, a few split them.
- **Stop rule:** at least five templates of different owners read
  whole; about ten to fifteen pages opened.

#### Group D: generated or written

#### Card 10: a document generated from a model, or written
- **Question:** is an architecture document in practice generated
  from a model or a repository (architecture as code, documents
  produced by EA tools, documentation generated beside a model), or
  written by an architect; and where it is generated, what is still
  written by hand: the decisions, the rationale, the classification
  of elements?
- **Why it matters:** it is the brief's first open question, the
  SAD as an artefact of the chain or as a render from a recipe, and
  the line between what a model supplies and what a person must
  decide.
- **What would answer it:** the tools' own documentation of how a
  document is produced; reports of practitioners on the result.
- **Where to look:** the documentation of architecture-as-code tools
  and of EA tools' document generation, docs-as-code practice for
  architecture; practitioners' reports dated 2024 to 2026.
- **Disconfirming query:** generated architecture documents replace
  written ones without loss; expected: generation covers the
  inventory and leaves rationale and decisions to a person.
- **Stop rule:** at least three tools' generation read at source and
  at least two practitioners' reports; about ten to fifteen pages
  opened.

### Agents

Ten agents, one per card, on the session model alone; the count is
the rule of one agent per card per engine, and no card is answered
by another. No second engine. The cards are grouped: A, the field's
words (card 1); B, TOGAF 10 at source (cards 2 to 5); C, the
neighbouring standards and practice (cards 6 to 9); D, generated or
written (card 10). A second round is allowed only for gaps the
notes name, proposed with the gaps listed and run on the principal's
word.

### The second engine's review of the draft

None: the research runs on the session model alone, by the
principal's word.

## Deviations from the plan

- The agents' prompt carried the path of their packet folder and the
  instruction to read `packet.md` there as their whole context, not
  the packet's text itself; the content each agent worked from is the
  packet as built.
- The agents' output files came back empty; each note was copied by
  Claude from the agent's returned message into
  `tmp/research/<run>/hold/` unchanged, with the header's `model` set
  to the session model where the agent wrote "engine default" (cards
  1 and 10).
- The scan for instance facts (`scripts/docs-check.py --file`)
  reported every note, as it did the plan, on single words of the
  instance file: "architect", "solution", "what", "follow",
  "documents". By the principal's word of 2026-11-10 each hit was
  judged: none is an instance fact, and a search for the instance's
  facts as phrases found none. The scanner's matching of single words
  is a matter for a thread of its own.
- The citation check found no dead or mismatched URL cited for
  content: every dead URL is one the note itself lists as not opened
  or as opened and not used; the one mismatch (an arXiv page, card 1)
  is a page listed as opened and not used, its title consistent with
  the note. No note was sent back.
- The stop rules of cards 2, 3, 4 and 5 were not met at source: the
  TOGAF text at The Open Group redirects to a login, including the
  older 9.x editions. Card 3 read the 10th Edition in an unofficial
  copy, card 4 in a copy of 9.1, cards 2 and 5 in publisher samples
  and secondary pages. Card 7 reached the TOGAF 10 gap analysis and
  migration planning chapters at source through archive snapshots.
- Card 9 read two templates whole, one in large part and one by its
  section list, against a stop rule of five read whole.
- The measure of independence of step 6 does not apply: one engine.

## Synthesis (2026-11-10)

### Completeness, card by card

- **Card 1.** Answered: no comparison of the three standards found;
  the names established for arc42 and 42010. Stop rule partly met
  (TOGAF and ISO primaries unreachable). The disconfirming query
  confirmed the expectation: no standard defines "solution
  architecture document".
- **Card 2.** Partly answered: the ADD a named deliverable, signed
  off by stakeholders, adaptable; its content list not read. Stop
  rule not met. The disconfirming query found nothing confining the
  ADD to the enterprise level; the ADM is planned down to solution
  delivery.
- **Card 3.** Answered through a copy: the ABB and SBB minimum
  content, interfaces inside both. Stop rule not met at source. The
  disconfirming query split: interfaces in the specification, as
  expected, but not an entity of the metamodel.
- **Card 4.** Answered from a 9.1 copy, confirmed for TOGAF 10 by
  card 7. Stop rule not met at source. The disconfirming query held:
  a kept element has a category.
- **Card 5.** Not answered at source: the Board, compliance review
  and contract from secondary and tertiary pages only; what a board
  expects of a document not found. The disconfirming query not
  settled.
- **Card 6.** Answered: 42010 up to 5.2.3 at source, Clause 6 by its
  titles only; arc42 sections 3, 5, 6, 7 and 9. Stop rule met. The
  disconfirming query mostly held, qualified by the kinds of content
  Clause 6 requires.
- **Card 7.** Answered at source. Stop rule met. The disconfirming
  query confirmed: no category set in ArchiMate.
- **Card 8.** Answered for three vendors, one through a release note
  only; TIME's originator not reached. Stop rule narrowly met. The
  disconfirming query not settled from opened pages.
- **Card 9.** Answered for four templates. Stop rule not met. The
  disconfirming query held for the templates read.
- **Card 10.** Answered: Structurizr and docToolchain at source,
  practitioners' reports beyond two. Stop rule partly met. The
  disconfirming query found no claim that generated documents replace
  written ones without loss.

### Answers side by side

One engine ran; the cards are laid beside each other where they meet.

- **The name and the frame.** Cards 1, 2 and 6 agree that no standard
  owns the SAD: 42010 gives the form and the kinds of element (an
  identification, stakeholders, concerns, viewpoints, views,
  correspondences, decisions with rationale) and no content; arc42
  gives content without a name for the document; TOGAF's ADD is a
  deliverable that "contains artifacts" and is signed off by its
  stakeholders, its content list unread. Card 2 found the ADM planned
  down to solution delivery, so a document of one solution is inside
  TOGAF's frame.
- **The four categories.** Cards 4, 7 and 8 agree that no standard or
  tool carries new, used, changed and deprecated as a set. TOGAF 10
  (card 7 at source, card 4 from 9.1, the same words): Included, New,
  Eliminated in the gap matrix; new, retain, transition, replace in
  the state evolution table, both presented as examples. ArchiMate:
  plateaus and gaps, no categories, open mechanisms (annotated
  relationships, implementation events, profiles). EA tools: a
  lifecycle phase, a planned disposition and a per-change scenario or
  transformation are separate things. "Changed" has no home in any of
  them; card 4 reads it as a split of Included, card 8 as a role in
  one change and not a state of life, card 7 as expressible only by a
  profile or an annotation. Card 8 proposes two axes, the lifecycle
  and the role in the change; cards 4 and 7 propose the forge's own
  four with a mapping to TOGAF.
- **Building blocks and interfaces.** Cards 3 and 6 agree that neither
  TOGAF nor arc42 gives an interface a template: TOGAF lists the
  interfaces supplied and used inside the block's specification, and
  arc42 splits them between the context and the blackbox. Card 7
  adds that ArchiMate can place a changed relationship in one plateau
  and not the other.
- **Decisions.** Card 6: 42010 has a clause for decisions and
  rationale (title read, wording not), arc42 keeps fundamental
  decisions in section 4 and the rest in section 9. Card 5: TOGAF
  keeps a decision log in the repository's governance log, by the
  agent's recall and a search summary, unverified. Card 10: every
  source that speaks of the "why" leaves it to a person.
- **The boundary to the solution design and to operations.** Card 6:
  both standards place deployment and operation inside an
  architecture description, and 42010 allows several descriptions,
  each with its purpose, related by correspondences. Card 9: public
  templates either merge architecture and detailed design in one
  document with satellites, or draw the line by a criterion (what
  other parts depend on against one part's insides); one places the
  choice between alternatives upstream, before the design document.
- **Readers.** Card 9: templates name technical readers; a board
  appears only as an approver, a supplier as an author or owner,
  analysts as stakeholders in one template.
- **Artefact or recipe.** Card 10: documents are assembled, the
  inventory supplied by a model, the decisions, rationale and
  higher views by a person; one talk report places the authored part
  upstream in a specification and renders the document. Card 7: the
  category set is a convention to be decided, which belongs to a
  definition. Card 8: the role in the change is authored, the
  lifecycle names could be rendered per tool.

### Unexpected, gathered

Finds that reconfigure a question:
- The TOGAF text is behind a login for every edition, but a free
  evaluation copy is available after registration; its licence
  forbids use for training or developing generative AI systems
  (cards 2, 3, 5).
- Both standards put deployment and operation inside an architecture
  description; leaving them out is a narrowing the SAD must state
  (card 6).
- A board as a reader is not usual practice; it appears as an
  approver (card 9).
- In one public life cycle the boundary runs upstream: alternatives
  are weighed in a document before the design (card 9).
- One talk report moves the authored part above the document and
  renders the document from a specification (card 10).
- TOGAF has two classifications, not one, and "transition" names an
  element in mid-change (cards 4, 7).
- ArchiMate can aggregate relationships in a plateau, a way to model
  a changed interface between kept elements (card 7).
- Tools keep a disposition (a TIME-like intent) apart from the
  lifecycle phase; TIME is an input to "deprecated" at most (card 8).

Finds that add a source to a point already made:
- An openly licensed Architecture Description Standard defines a
  solution architecture document of its own, a lead of unknown
  standing (card 1).
- A public template carries project and operations content (RACI,
  support tiers, KPIs) inside the SAD (card 9).
- Prose written into a model comes out generated, so written and
  generated are not exclusive (card 10).
- TOGAF 10 calls its metamodel the Enterprise Metamodel (card 3).

### Not found, gathered

- The TOGAF 10 text of the ADD, the ARS, the governance chapters and
  the decision log, at source (cards 1, 2, 3, 5).
- The normative wording of 42010:2022 Clause 6 (card 6).
- What an architecture board expects to see in a document it
  approves (card 5).
- Any specification content for an interface as an item of its own
  (cards 3, 6).
- Any source naming new, used, changed and deprecated as a set
  (cards 4, 8).
- The originator's statement of TIME; SAP LeanIX's impacts at source;
  Sparx, Alfabet and Bizzdesign documentation (cards 8, 10).
- A comparison of the three standards; a survey of how many
  organisations generate or write architecture documents (cards 1,
  10).
- A public template naming a board, a supplier or analysts as
  readers; five templates read whole (card 9).

### Claude's view

This is my own reading, marked as such; what is verified is said.

The research moves the brief's first open question, artefact or
recipe, without settling it. Verified across cards 4, 7 and 8: no
standard or tool supplies the four categories, so classifying an
element as new, used, changed or deprecated is a judgement someone
makes. Verified in card 10: practice leaves decisions, rationale
and classification to a person. In the forge, though, the decisions
and their rationale already live in the chain: positions of the
intent, choices of the solution design, decision records. My
hypothesis, unverified: what a SAD adds that nothing above it holds
is the inventory of building blocks and interfaces with their
category, and that inventory is authored. That speaks for an
artefact holding the inventory and its classification, with the
decisions cited and not restated, and possibly renders of it for the
three readers. Card 10's split document and card 8's two axes are
the two shapes worth carrying into the brief as options.

Three things the brief should carry as open, since the research
contradicts or does not support its premises as they stand: that the
SAD leaves out deployment and operations (card 6: say it as the
SAD's own choice); that a board, a supplier and analysts are its
readers (card 9: a choice of its own, not the usual practice); and
whether interfaces are an element of their own (cards 3 and 6: no
standard gives their shape, so the forge would find it).

Two things for the principal: reading the TOGAF 10 evaluation copy
(Architecture Content 4.2 and the gap analysis chapter) would settle
cards 2, 3 and 5 at source; and the licence's ban on AI use bears on
whether TOGAF text may enter the project's sources. I propose no
change to the chain from this research; it feeds the brief `sad`
through `/forge brief`.

## Notes

- `01-field-words.claude.md`, from `tmp/research/2026-11-10-sad-architecture-content/01-field-words/`
- `02-togaf-add.claude.md`, from `tmp/research/2026-11-10-sad-architecture-content/02-togaf-add/`
- `03-building-blocks.claude.md`, from `tmp/research/2026-11-10-sad-architecture-content/03-building-blocks/`
- `04-gap-categories.claude.md`, from `tmp/research/2026-11-10-sad-architecture-content/04-gap-categories/`
- `05-decisions-approval.claude.md`, from `tmp/research/2026-11-10-sad-architecture-content/05-decisions-approval/`
- `06-iso42010-arc42.claude.md`, from `tmp/research/2026-11-10-sad-architecture-content/06-iso42010-arc42/`
- `07-archimate-gap.claude.md`, from `tmp/research/2026-11-10-sad-architecture-content/07-archimate-gap/`
- `08-ea-tool-lifecycle.claude.md`, from `tmp/research/2026-11-10-sad-architecture-content/08-ea-tool-lifecycle/`
- `09-public-templates.claude.md`, from `tmp/research/2026-11-10-sad-architecture-content/09-public-templates/`
- `10-generated-or-written.claude.md`, from `tmp/research/2026-11-10-sad-architecture-content/10-generated-or-written/`
