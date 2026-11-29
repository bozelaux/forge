---
date: 2026-11-10
project: forge
topic: ArchiMate 3.2 gap and plateau, element change states
status: immutable
engine: claude
model: claude-opus-5-5
usage: —
run: tmp/research/2026-11-10-sad-architecture-content/07-archimate-gap
derived_from: research/2026-11-10-sad-architecture-content/00-plan.md, card 7; no attached notes; web sources [1]-[3] below
---

# ArchiMate 3.2 models change by plateaus and gaps but gives an element no fixed change state

## In short

ArchiMate 3.2 models the change of an architecture with five
implementation and migration elements: work package, deliverable,
implementation event, plateau and gap [1]. A plateau aggregates or
composes the core elements that belong to one stable state. A gap is
associated with two plateaus and with "the core concepts that are
unique to one of the plateaus" [1]. The language has no fixed set of
categories such as new, kept, changed or retired, and no attribute
for them. A modeller can infer new and retired from which plateau
holds an element. Changed and kept are not distinguished at all. The
standard leaves the rest to labelled relationships, user-defined
profiles (attributes) or implementation events [1]. The
disconfirming query is confirmed: the gap carries no category set.
This is sure, because it rests on the normative text read in full at
the publisher's page (through an archive snapshot). The unexpected
find is that the categories do exist, but in the companion TOGAF
Standard rather than in ArchiMate. Its gap analysis matrix uses
"Included", "New" and "Eliminated" [2]. Its Transition Architecture
State Evolution table uses "new", "retain", "transition" and
"replace" [3]. Both are labelled as examples or suggested steps,
not a closed vocabulary.

## Question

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

The baseline to beat is the common belief that a modelling standard
gives a ready-made change vocabulary. A practitioner might assume
ArchiMate carries "new, changed, removed" because tools and courses
often colour elements that way. The note must say from the
normative text whether that belief holds, and what the standard does
offer.

## Key findings

**F1. ArchiMate 3.2 has five implementation and migration elements,
and they model change as a sequence of states and the work between
them.** [consensus; standard] Chapter 12 of the specification
defines these elements [1]:
- **Work package:** "a series of actions identified and designed to
  achieve specific results within specified time and resource
  constraints".
- **Deliverable:** "a precisely defined result of a work package".
- **Implementation event:** "a state change related to
  implementation or migration".
- **Plateau:** "a relatively stable state of the architecture that
  exists during a limited period of time".
- **Gap:** "a statement of difference between two plateaus".

The plateau is tied explicitly to TOGAF's Baseline, Transition and
Target Architectures (12.2.4) [1]. The realization relationship from
work package to deliverable is deprecated in 3.2, and an access
relationship is recommended instead (12.1) [1].

**F2. A plateau says which elements belong to a state; a gap is
associated with the elements unique to one of its two plateaus.**
[consensus; standard] Section 12.5: "a plateau may aggregate or
compose any of the concepts of the ArchiMate core language".
Realization from a plateau to part of the architecture is also
permitted, for example a capability increment valid only in that
plateau. On the gap, the section says: "A gap is associated with
the core concepts that are unique to one of the plateaus linked by
the gap; i.e., the core concepts that make up the difference between
these plateaus." [1] Section 12.2.5 says the gap "is associated
with two plateaus (e.g., Baseline and Target Architectures, or two
consecutive Transition Architectures)" [1]. A deliverable may
realize any core concept (12.5) [1]. Figures 106, 112 and 113 are
images and were not read; this finding rests on the text alone.

**F3. ArchiMate 3.2 defines no fixed set of change categories (new,
kept, changed, retired) and no attribute that carries one.**
[consensus; standard; absence verified by full-text search of the
specification] The words "added", "removed", "retire", "retain",
"baseline" and "status" were searched across the whole 3.2 text.
None of them occurs as a category of a gap or of an element [1].

What the standard does offer is structural only:
- **New and retired can be inferred.** An element aggregated only in
  the later plateau is new; one only in the earlier plateau is gone.
  The gap's association to "core concepts that are unique to one of
  the plateaus" marks both kinds alike, without saying which
  direction [1]. This inference is the agent's own reading of 12.5,
  not a rule the text states.
- **Kept is implicit.** An element aggregated in both plateaus is not
  associated with the gap [1].
- **Changed has no structural expression.** If an element is the same
  element in both plateaus, it is not "unique to one" of them [1].
  The text gives no way to say that it changed. The nearest is to
  model the change as two elements, for example capability
  increments as specializations (section 8 on capabilities and
  12.5) [1]. This too is the agent's inference.

**F4. The standard points to three open mechanisms for marking how an
element is affected, and fixes values for none of them.** [consensus;
standard]
- **Labelled relationships.** The implementation and migration
  viewpoint (Appendix C.4.3, informative) says "the way the elements
  are affected may be indicated by annotating the relationships"
  [1]. Section 12.5 adds that "the association relationship may be
  used to show that parts of the architecture are affected in some
  way by certain work packages" [1].
- **Implementation events.** "An implementation event may be
  associated with any core element; e.g., to indicate a lifecycle
  state change" (12.2.3) [1].
- **Profiles.** Every concept may carry attributes through
  "profiles", which are "sets of typed attributes". These are either
  pre-defined by a tool or user-defined (14.1) [1].

The standard defines no lifecycle or change-state profile. Its
informative specialization examples for implementation and migration
(Table 18) name only Program and Project as specializations of work
package [1].

**F5. The categories exist in the TOGAF Standard, the companion of
ArchiMate, but as suggested technique, not as a closed vocabulary.**
[consensus; standard]
- **Gap Analysis (ADM Techniques, chapter 5).** Baseline ABBs go on
  one axis and Target ABBs on the other, with a final row "New" and
  a final column "Eliminated". Where an ABB is in both, "record this
  with 'Included'" [2]. "anything under 'Eliminated' or 'New' is a
  gap" (5.2) [2]. The same chapter lists "Applications impacted,
  eliminated, or created" as a gap kind [2].
- **Migration Planning Techniques (chapter 6, 6.4).** The Transition
  Architecture State Evolution table marks building blocks "new" or
  "retain", "transition" or "replace". An alternative is colour
  coding: green "in place (either new or retained)", yellow "being
  transitioned into a new solution", red "to be replaced" [3].

Both are introduced "In the example" or as "suggested steps" [2][3].
So TOGAF gives two different sets, and neither is normative as a
closed list. They do not agree with each other: Included/New/
Eliminated in [2], new/retain/transition/replace in [3]. Neither
matches the card's four categories (new, kept, changed, retired)
exactly. "Included" and "retain" both cover kept. "Transition" and
"replace" split what the card calls changed and retired.

## Unexpected

The card assumes the categories would come from the modelling
language. [1] shows they do not: ArchiMate deliberately leaves the
kind of difference open and points to profiles and annotations. The
nearest published vocabularies are in TOGAF [2][3], and there are
two of them, not one. If the SAD wants to cite a standard for its
categories, the source is TOGAF's gap analysis matrix, not
ArchiMate.

ArchiMate 3.2 also lets relationships be aggregated in a plateau
(B.6 and the change log: "aggregate relationships within plateaus")
[1]. A changed connection between two kept elements can therefore
be placed in one plateau and not the other. This is a lead for
modelling a changed interface without inventing an element state.

## Not found

- **A predefined lifecycle or change-state profile in ArchiMate
  3.2.** Searched in the full 3.2 text, chapters 12 and 14 and
  Appendix C [1]. Not found.
- **An Open Group guide or example that marks elements as
  new/kept/changed/retired in ArchiMate.** Not found within the
  budget. The Open Group's ArchiMate pages at pubs.opengroup.org now
  sit behind a sign-in, which blocked the live 3.0, 3.1, 3.2 and
  current publications.
- **A "changed" category in either TOGAF technique.** It is absent
  from [2] and only approximated by "transition" in [3].

## Options

1. **Take the change categories from TOGAF's gap analysis matrix
   (Included/New/Eliminated) [2].**
   - For: a published, citable standard technique that matches the
     plateau/gap model of ArchiMate [1].
   - Against: it has no "changed" category, and it lists building
     blocks rather than elements of a solution.
2. **Take them from TOGAF's state evolution table
   (new/retain/transition/replace) [3].**
   - For: closer to a solution's view, and it has a change-like
     category.
   - Against: it is presented as an example, and it does not match
     [2].
3. **Define the SAD's own four categories (new, kept, changed,
   retired) and map them to ArchiMate.** The mapping: plateau
   membership for new/retired, the gap's association for the
   difference, and a user-defined profile attribute or a labelled
   association for changed, as [1] permits.
   - For: fits the card's four exactly, and stays expressible in a
     conforming ArchiMate model.
   - Against: the categories are the forge's own, not a standard's.

## Relevance to this project

The agent's own inference follows. The answer to "can the SAD take
the four categories from a model instead of inventing them" is no,
not from ArchiMate. ArchiMate supplies the frame: states (plateaus),
the difference (gap), and the work and deliverables that realize the
next state. It leaves the kind of difference to the modeller [1].
That frame is worth adopting as is.

The categories themselves are either chosen from TOGAF [2][3] or
defined by the forge. In both cases the choice is a convention the
principal decides, and nothing a standard forces. That speaks for
putting the category set where conventions are owned, the artefact's
definition. A recipe would only re-present a choice made elsewhere.
Option 3 is recommended, with a note citing [2] as the closest
standard practice and [1] for how a model can carry each category.
It is chosen over option 1 because [2] lacks "changed", and over
option 2 because [3] is only an example and conflicts with [2].

Consult when: defining how the SAD marks what changes between the
current and the target state; deciding whether a SAD layer should
reference ArchiMate plateaus and gaps; choosing between artefact and
recipe for a change view; answering a reviewer who claims ArchiMate
has a standard "changed/removed" marker.

## Sources

1. ArchiMate 3.2 Specification (Document C226, ISBN
   1-957866-02-4), The Open Group, published October 2022. Dated by
   the document's own front matter ("Published by The Open Group,
   October 2022"); archive snapshot of 2023-10-07.
   http://web.archive.org/web/20231007220857/https://pubs.opengroup.org/architecture/archimate32-doc.singlepage/
   - Kind: primary (standard).
   - How read: chapter 12 (Implementation and Migration Layer) read
     in full; sections 5.x on association, 8 (capability), 14.1 and
     14.2.7 to 14.2.9, Appendix C.4.2 to C.4.3 and the change log
     read; the rest searched by keyword; figures not read (images).
   - Original or copy: an Internet Archive snapshot of the
     publisher's own single-page edition; the live page now requires
     a sign-in.
2. The TOGAF Standard, 10th Edition, ADM Techniques, chapter 5 "Gap
   Analysis", The Open Group, copyright 1999-2022. Dated by the
   copyright line; archive snapshot of 2024-11-17.
   http://web.archive.org/web/20241117202139/https://pubs.opengroup.org/togaf-standard/adm-techniques/chap05.html
   - Kind: primary (standard).
   - How read: sections 5.1 to 5.3 read in full, figure not read.
   - Original or copy: an archive snapshot of the publisher's page.
3. The TOGAF Standard, 10th Edition, ADM Techniques, chapter 6
   "Migration Planning Techniques", The Open Group, copyright
   1999-2022. Dated by the copyright line; archive snapshot of
   2024-10-08.
   http://web.archive.org/web/20241008003225/https://pubs.opengroup.org/togaf-standard/adm-techniques/chap06.html
   - Kind: primary (standard).
   - How read: partially, section 6.4 (Transition Architecture State
     Evolution Table) and the gap references in 6.2/6.3; figure not
     read.
   - Original or copy: an archive snapshot of the publisher's page.

## Opened and not used

- https://pubs.opengroup.org/architecture/archimate32-doc/ —
  redirected to a sign-in page, no content; replaced by the archive
  snapshot in [1].
- https://pubs.opengroup.org/architecture/archimate3-doc/ch-Implementation-and-Migration-Layer.html
  — redirected to a sign-in page, no content.
- https://pubs.opengroup.org/architecture/archimate31-doc/chap13.html
  — redirected to a sign-in page, no content; superseded by [1] in
  any case.
- https://pubs.opengroup.org/architecture/archimate30-doc/chap13.html
  and https://pubs.opengroup.org/architecture/archimate2-doc/chap11.html
  — status only, both redirected to a sign-in page; older versions,
  superseded by [1].

## Search record

**Queries run, in order:**
1. "ArchiMate 3.2 specification implementation and migration gap
   plateau". The results were the Open Group's 2.x/3.0/3.1 pages and
   vendor guides (UNICOM, Visual Paradigm, Sparx, MEGA), none opened
   since vendor write-ups of someone else's standard.
2. An Internet Archive availability and CDX lookup for the 3.2
   publication. It found the single-page edition of 2023-10-07.
3. "TOGAF gap analysis matrix baseline target eliminated new
   included". The results were TOGAF 9 pages behind the sign-in and
   Visual Paradigm guides, none opened.
4. An archive lookup for the TOGAF 10 ADM Techniques chapters 5
   and 6.

**Openings (about eight):**
- three live Open Group pages, all blocked by the sign-in;
- two status checks, also blocked;
- the 3.2 single-page snapshot [1];
- the TOGAF chapters 6 [3] and 5 [2].

**The disconfirming query** ("ArchiMate has no way to mark the state
of an element in a gap") was run as a full-text search of the 3.2
specification for change and lifecycle words. It found no category
set, which confirms the expectation. It also found the open
mechanisms (annotation, implementation event, profiles) in F4.

**The run ended by the stop rule:** the implementation and migration
chapter was read at source, in the publisher's own text through its
archive snapshot, within the opening budget.
