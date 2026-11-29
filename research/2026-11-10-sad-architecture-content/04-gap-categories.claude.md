---
date: 2026-11-10
project: forge
topic: TOGAF gap analysis categories vs new, used, changed, deprecated
status: immutable
engine: claude
model: claude-opus-5-5
usage: —
run: tmp/research/2026-11-10-sad-architecture-content/04-gap-categories
derived_from: research/2026-11-10-sad-architecture-content/00-plan.md, card 4; no attached notes; web sources [1]–[3] below
---

# TOGAF classifies elements between baseline and target as Included, Eliminated and New, which does not match the four categories one to one

## In short

The TOGAF 10 text could not be read at source. Every page of
pubs.opengroup.org opened, and the 10th Edition digital edition at
opengroup.org, redirected to The Open Group's login. That includes
the TOGAF 9.0 and 9.2 chapters and the pocket guide. The categories
below therefore come from TOGAF 9.1, as reproduced by a tool vendor's
site without attribution [1][2]. That is a copy, not the publisher.

In that text the gap analysis technique uses three labels in its
matrix of baseline against target building blocks: "Included" (an
element in both), "Eliminated" (in the baseline and not in the target)
and "New" (in the target and not in the baseline) [1]. A separate
migration-planning table, the Transition Architecture State Evolution
Table, marks building blocks across transition architectures as
"new", "retain", "transition" and "replace" [2].

The disconfirming query ran and did not refute the expectation. There
is a category for an element kept: "Included" in the gap matrix and
"retain" in the state evolution table. Neither technique has a
dedicated label for a changed element. "Included" does not separate
kept-as-is from kept-but-changed. The closest wording is "impacted" in
the list of sources of gaps ("Applications impacted, eliminated, or
created") [1]. "Deprecated" has no exact counterpart. My inference: the
four categories are a variant of TOGAF's, not its own words. Whether
TOGAF 10 kept the 9.1 wording is unverified.

## Question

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

The baseline to beat is the common recollection that TOGAF's gap
analysis is a baseline/target matrix with "Included / Eliminated /
New" labels. The note had to confirm that wording in a citable text,
place it in the 10th Edition, and say where the four SAD categories
diverge from it.

## Key findings

**F1. The gap analysis technique classifies building blocks with
three labels: "Included", "Eliminated" and "New".** [single source;
standard text read through an unattributed copy of TOGAF 9.1] The
technique builds a matrix with baseline building blocks on one axis
and target building blocks on the other. A final "New" row and a
final "Eliminated" column are added [1, section 27.2].
- "Where an ABB is available in both the Baseline and Target
  Architectures, record this with “Included” at the intersecting
  cell." [1, 27.2]
- For a baseline block missing from the target: "If it was correctly
  eliminated, mark it as such in the appropriate “Eliminated” cell."
  [1, 27.2]
- For a target block missing from the baseline: "mark it at the
  intersection with the “New” row as a gap that needs to filled"
  [1, 27.2]
- The closing step: "anything under “Eliminated” or “New” is a gap,
  which should either be explained as correctly eliminated" [1, 27.2]

The stated premise is "to highlight a shortfall between the Baseline
Architecture and the Target Architecture" [1, 27.1]. The 10th Edition
text was not reached (see Not found), so this finding stands for TOGAF
9.1 only.

**F2. The disconfirming query did not refute the expectation: an
element kept from baseline to target has a category of its own.**
[single source; as F1] It is "Included" in the gap matrix [1] and
"retain" in the state evolution table [2]. My inference: "Included"
covers any element present on both sides, so it does not separate an
element reused unchanged from one kept but modified.

**F3. Neither technique has a label for a changed element.**
[single source; as F1] The matrix records presence in baseline and
target, nothing more [1, 27.2]. The list of potential sources of gaps
uses "impacted" beside "eliminated" and "created": "Applications
impacted, eliminated, or created", with a parallel entry for
technologies [1, 27.1]. That is the closest TOGAF wording to
"changed", but it lists where to look for gaps; it is not a matrix
label. The text also calls stakeholder concerns "The most critical
source of gaps" [1, 27.1].

**F4. Migration planning has a second classification across
transition architectures: "new", "retain", "transition" and
"replace".** [single source; as F1] The Transition Architecture State
Evolution Table (TOGAF 9.1 section 28.4) lists services in rows and
transition architectures in columns. Its cells use these labels [2]:
- "where target capability has been reached, this is shown as “new”
  or “retain”"
- "where capability is transitioned to a new solution, this is marked
  as “transition”"
- "where a capability is to be replaced, this is marked as “replace”"

Colour coding is offered as "Another technique (not shown here)" [2].
The other techniques in that chapter carry no element categories: the
Consolidated Gaps, Solutions and Dependencies Matrix, the Architecture
Definition Increments Table, the Implementation Factor Assessment and
the Business Value Assessment [2].

**F5. Mapping to new, used, changed and deprecated.** [the agent's own
inference from F1–F4]

| SAD category | Gap matrix (TOGAF 9.1, ch. 27) | State evolution table (ch. 28) | Fit |
|---|---|---|---|
| new | "New" | "new" | exact |
| used (unchanged) | "Included" | "retain" | close; "Included" also covers changed elements |
| changed | none ("impacted" only in the sources of gaps) | partly "transition" | no TOGAF label |
| deprecated | "Eliminated" (marked correctly eliminated) | "replace" | partial; "Eliminated" means absent from the target, while "deprecated" usually means still present and on the way out |

So the four categories read as a variant of TOGAF's: two map directly
(new; used), one splits a TOGAF label (changed out of "Included"), and
one shifts a meaning (deprecated against eliminated or replace).

**F6. The 10th Edition is not openly readable at its publisher
without signing in.** [primary; observation of the publisher's site,
2026-11-10] opengroup.org/togaf points to a "Download now" link
(publications.opengroup.org/c220) and a "Go to Digital Edition" link
[3]. The digital edition redirected to identity.opengroup.org, as did
every pubs.opengroup.org page tried [4][5][6][7]. The page says only
that the standard "is divided into the TOGAF Fundamental Content and
the TOGAF Series Guides" [3].

## Unexpected

The card assumes TOGAF 10's text is reachable at the publisher. In
this run it was not: every page tried redirected to a login. That
includes the older 9.0 and 9.2 chapters, which search results still
list at public URLs [3][4][5][6][7]. Any brief that claims "TOGAF 10
says" needs either a signed-in reading of the 10th Edition ADM
Techniques document, or the claim narrowed to "TOGAF 9.1 says".

TOGAF has two classifications, not one: the three-label gap matrix,
and the four-label state evolution table for transitions [1][2]. The
SAD's categories may draw on both. "Transition" in particular
describes an element in mid-change across plateaus, which neither
"changed" nor "deprecated" quite captures.

## Not found

- The TOGAF Standard, 10th Edition, ADM Techniques: Gap Analysis and
  Migration Planning Techniques, at the publisher. Tried at
  pubs.opengroup.org/togaf-standard/adm-techniques/ and chap09.html,
  and at opengroup.org/togaf/10thedition; all login-walled.
- Any Open Group statement on whether the 10th Edition changed these
  labels from 9.1 or 9.2. No such page was opened. Search snippets
  (consultancy and training sites) claim the ADM core is unchanged,
  but they were not opened and are not relied on.
- The contents of the TOGAF 9.1 example figure (Figure 27-1, "Gap
  Analysis Example"). It is an image, and its URL returned 404. Labels
  sometimes attributed to it, such as "Potential Match", are
  unverified.
- Any TOGAF label for "deprecated" or "changed". None was found in the
  two chapters read.

## Options

1. **Call the categories "after TOGAF, adapted".** Name the mapping
   of F5 in the brief: "new" = New, "used" = Included/retain,
   "changed" a split of Included, "deprecated" ≈ Eliminated/replace.
   Honest and traceable, at the cost of a small mapping paragraph.
2. **Adopt TOGAF's own labels (Included / Eliminated / New, or the
   four state-evolution labels).** Conformant wording, but it loses
   the changed/unchanged distinction that the SAD's categories carry.
3. **Call them the practice's own, with no claim to TOGAF.** Simplest,
   but gives up the standard's authority where it does apply
   (new, kept).

## Relevance to this project

Recommendation (the agent's own): option 1. Say in the brief that the
four categories are a variant of TOGAF's gap analysis. They adopt "New"
and the kept element ("Included"/"retain"), split "Included" into used
and changed, and take "deprecated" as softer than "Eliminated": an
element still in place and planned out, closer to the state evolution
table's "replace". This rests on TOGAF 9.1 text read through a copy
[1][2]. It is chosen against claiming TOGAF 10 conformance outright,
which this run could not verify. Before the brief quotes TOGAF 10 by
name, someone with an Open Group login should check the 10th Edition
ADM Techniques chapters for the same labels.

Consult when: the SAD's element categories are named or defined; the
brief says what the categories owe to TOGAF; a transition or plateau
view is added; someone asks whether "deprecated" or "changed" is a
TOGAF term.

## Sources

1. "Gap Analysis" (TOGAF 9.1, Part III, Chapter 27), QualiWare Center
   of Excellence; undated (footer "© QualiWare" only);
   https://coe.qualiware.com/resources/togaf/9-1/part3-admguide/gap-analysis/
   — secondary (a copy); read partially: sections 27.1 and 27.2 in
   full, the text around Figure 27-1, the figure itself not
   readable; copy of The Open Group's TOGAF 9.1 text, without
   attribution or a statement of reproduction.
2. "Migration Planning Techniques" (TOGAF 9.1, Part III, Chapter 28),
   QualiWare Center of Excellence; undated;
   https://coe.qualiware.com/resources/togaf/9-1/part3-admguide/migration-planning-techniques/
   — secondary (a copy); read partially: sections 28.1–28.5, with
   section 28.4 quoted; copy of The Open Group's TOGAF 9.1 text,
   without attribution.
3. "The TOGAF Standard", The Open Group; undated (footer
   "© 1995-2026 The Open Group"); https://www.opengroup.org/togaf —
   primary; read in full (landing page); original.
4. TOGAF Standard, 10th Edition, ADM Techniques (index), The Open
   Group; https://pubs.opengroup.org/togaf-standard/adm-techniques/
   — primary; not opened: redirected to the login at
   identity.opengroup.org; cited only for the fact of the login wall.
5. TOGAF Standard, 10th Edition, ADM Techniques, chap09, The Open
   Group;
   https://pubs.opengroup.org/togaf-standard/adm-techniques/chap09.html
   — primary; not opened: login redirect; cited only for the wall.
6. TOGAF 10th Edition digital edition, The Open Group;
   https://www.opengroup.org/togaf/10thedition — primary; not opened:
   login redirect; cited only for the wall.
7. TOGAF 9 chapter 23 and TOGAF 9.0 chapter 27, The Open Group;
   https://pubs.opengroup.org/architecture/togaf9-doc/m/chap23.html
   and https://pubs.opengroup.org/architecture/togaf90-doc/arch/chap27.html
   — primary; not opened: login redirect; cited only for the wall.

## Opened and not used

- https://pubs.opengroup.org/pocket-guides/togaf-pocket-guide/main/chap05.html
  — login redirect, no content.
- https://web.archive.org/web/2024/https://pubs.opengroup.org/togaf-standard/adm-techniques/chap09.html
  — the fetch tool cannot reach web.archive.org.
- https://coe.qualiware.com/TOGAF/Figures/27_gap_eg.png — HTTP 404.

## Search record

Queries, in order:
1. TOGAF 10 gap analysis technique at pubs.opengroup.org.
2. The togaf-standard ADM techniques with "Eliminated" and "Included".
3. The 10th Edition gap analysis with "Potential Match" or "Included"
   and "Eliminated" (extended search).
4. The TOGAF Standard ADM Techniques C220 gap analysis chapter.
5. What is new in the 10th Edition compared with 9.2.

The result lists were mostly a training vendor's blog pages and
pirated PDFs; all were excluded by kind and none opened.

Openings, about 13 fetches:
- pubs.opengroup.org: the 10th Edition ADM Techniques index and
  chap09, the TOGAF 9 chap23, the 9.0 chap27 and the pocket guide.
  All redirected to the login.
- opengroup.org/togaf (read), and opengroup.org/togaf/10thedition
  (login).
- One web.archive.org snapshot (unreachable).
- QualiWare's chapter 27, three fetches of one page, and chapter 28,
  two fetches.
- The chapter 27 figure (404).

The disconfirming query found "Included" (gap matrix) and "retain"
(state evolution table) as categories for an element kept. The
expectation held, with the caveat that neither separates unchanged
from changed.

The run ended on the opening budget. The stop rule's condition, the
technique read at source in the 10th Edition, could not be met: the
publisher's text is behind a login, so the categories are named word
for word from a TOGAF 9.1 copy instead.
