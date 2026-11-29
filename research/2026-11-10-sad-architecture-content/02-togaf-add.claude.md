---
date: 2026-11-10
project: forge
topic: TOGAF 10 Architecture Definition Document: content, purpose, boundary, tailoring
status: immutable
engine: claude
model: claude-opus-5-5
usage: —
run: tmp/research/2026-11-10-sad-architecture-content/02-togaf-add
derived_from: research/2026-11-10-sad-architecture-content/00-plan.md, card 2; no attached notes; web sources below
---

# The TOGAF 10 Architecture Definition Document: what it holds, what it is for, and how far it may be tailored

## In short

The card is only partly answered. The text of the TOGAF Standard,
10th Edition, at its publisher (pubs.opengroup.org/togaf-standard/)
now sits behind an Open Group login, and so do the older TOGAF 9.x
pages. I could not read the Architecture Definition Document (ADD)
section itself, its content list, or the Architecture Requirements
Specification (ARS) section. What could be read comes from two
publisher samples of the 10th Edition, issued by Van Haren, The
Open Group's publisher, and from The Open Group's catalogue page:

- The ADD remains a named deliverable in TOGAF 10. It is the
  standard's own worked example of a deliverable, one that
  "contains artifacts", and a deliverable is something "formally
  reviewed, approved, and signed off by the stakeholders".
- Its place is Architecture Content, Chapter 4 "Architecture
  Deliverables", 4.2 "Deliverable Descriptions".
- TOGAF 10 openly allows the standard to be configured and adapted.

The disconfirming query found no text that confines the ADD to the
enterprise level. The TOGAF 10 ADM Practitioners Guide does plan
ADM work at four levels: Strategy, Portfolio, Project and Solution
Delivery. That is indirect support for the expected answer, read
from a table of contents only. One thing was unexpected: The Open
Group's licence forbids using the publication to train or develop
generative AI systems.

## Question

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

Baseline the note must beat: the widely repeated summary from
TOGAF 9 study material. In it the ADD is "the deliverable container
for the core architectural artifacts", spanning the four domains
(business, data, application, technology) and the baseline,
transition and target states. It is qualitative, while the ARS is
quantitative. That summary is commonly assumed to carry over
unchanged into TOGAF 10.

## Key findings

F1. **The TOGAF 10 standard text is not publicly readable online;
it is a registered or licensed download.** [single source; standard
publisher's catalogue page] The C220 page describes the 10th
Edition as the "TOGAF Fundamental Content" in six parts and the
"TOGAF Series Guides", 26 of them. The six parts are Introduction
and Core Concepts; Architecture Development Method; ADM Techniques;
Applying the ADM; Architecture Content; Enterprise Architecture
Capability and Governance. Non-members register for a 90-day
evaluation copy or buy a licence. The page as fetched carries a
19 May 2025 publication date with Technical Corrigendum 1 applied
[1]; the original edition is dated April 2022 [3]. Every
pubs.opengroup.org page tried, TOGAF 10, 9.2 and 9.0 alike,
redirected to an Open Group sign-in. This finding rests on a
summarising fetch of [1] and on observed redirects.

F2. **In TOGAF 10 the ADD is still a named deliverable, and it is
the standard's own example of what a deliverable is.** [standard;
publisher's licensed excerpt, text extracted from the PDF and
partly garbled] In the Architecture Content part, Chapter 1,
Figure 1-2 is an example labelled "Deliverable: Architecture
Definition Document", with "Deliverables contain Artifacts" and
"Artifacts describe building blocks" [2]. Section 1.1 defines a
deliverable as a work product "formally reviewed, approved, and
signed off by the stakeholders" [2]. The extraction reads
"nf or mally revie we d, appro ve d, and signed off b yt he
stakeholders"; the opening words were lost. The same section says
deliverables "represent the output of projects". Those in document
form "will typically be archived at completion of a project, or
transitioned into an Architecture Repository as a reference model,
standard, or snapshot of the Architecture Landscape at a point in
time" [2]. In the legible fragment that follows Figure 1-1, the
document "will contain a number of complementary artifacts that
are architecture views of the building blocks relevant to the
architecture" [2]. The sentence naming which document this is lies
in the garbled part and is not reconstructed here. Who reads and
who approves the ADD in particular was not read at source; only
the general rule for deliverables (stakeholder sign-off) was.

F3. **The ADD's description sits in Architecture Content,
Chapter 4 "Architecture Deliverables", 4.2 "Deliverable
Descriptions" (page 66 onward). The Content Framework is also laid
out by ADM phase.** [standard; table of contents of the
publisher's excerpt] Legible entries include 4.2.1 Architecture
Building Blocks, 4.2.2 Architecture Contract, 4.2.4 Architecture
Principles, 4.2.5 Architecture Repository, 4.2.7 Architecture
Roadmap, 4.2.19 Solution Building Blocks and 4.2.21 Tailored
Architecture Framework [2]. Entries 4.2.3 and 4.2.6 are illegible
in the extraction. My own inference: they fall alphabetically
exactly where "Architecture Definition Document" and "Architecture
Requirements Specification" would stand, but this was not read.
The volume's Chapter 1 has a figure "Content Framework by ADM
Phase" (Figure 1-3). The table of contents lists phase-by-phase
sections, 3.6.2 "Phase A: Architecture Vision" through 3.6.8
"Requirements Management" [2]. The sections themselves are outside
the excerpt. The ADD's content list was not read at source.

F4. **TOGAF 10 plans ADM work at the solution level as well as the
enterprise level.** [standard Series Guide; table of contents
only] The TOGAF 10 "ADM Practitioners Guide" has sections "ADM
Plan for Architecture to Support Strategy / Portfolio / Project /
Solution Delivery" (5.2.4 to 5.2.7) and "Operating in the Context
of Superior Architecture" (5.3). It also has a chapter "Walk
Through Architecture to Support Solution Delivery" (10), with
"Scoping", "Handover and Closure", "Aligning Implementers",
"Guiding Delivery" and "Realizing the Solution" [3]. This bears on
the disconfirming query, but indirectly. It shows the ADM, whose
deliverable the ADD is, being run at the solution-delivery level.
It does not show in the standard's words that an ADD is produced
there.

F5. **TOGAF 10 expects the framework and its work products to be
adapted to purpose. What must stay was not found.** [standard and
Series Guide; publisher pages and excerpts] The C220 page says
"the TOGAF Series Guides advise on configuration of the
Fundamental Content". It speaks of "how you adapt the TOGAF
Standard for your configured Enterprise Architecture practice"
[1]; that rests on a summarising fetch. Among the deliverables is
a "Tailored Architecture Framework" (4.2.21) [2]. The ADM
Practitioners Guide, Chapter 1, says: "Anyone who suggests there
is a single correct approach, model, view, work product, or
technique is not providing the right advice for you to succeed."
It also says that "listing what you need to know is not the same
as defining the level of detail in the documentation" [3]. No text
was read that names a mandatory minimum content of the ADD.

## Unexpected

The licence on the publication excludes AI use. The C220 page
states that the licence prohibits using the publication "for
training or developing generative AI systems" [1]; this rests on a
summarising fetch. It bears on any plan to feed TOGAF text to the
forge's agents or to quote it at length into versioned artefacts.
Paraphrasing and citing by section number is the safer pattern.
This is a lead, not legal advice.

The free online editions of TOGAF have been withdrawn. All
pubs.opengroup.org pages, including the TOGAF 9.0 and 9.2 chapters
that study material still links to, now redirect to an Open Group
sign-in (observed directly). The card assumed the text was
reachable at its publisher. It is reachable only after registration,
so the card as put cannot be closed by an anonymous agent. The
principal, having registered, could read Architecture Content 4.2
in the evaluation copy and settle the open points in an hour.

## Not found

- The ADD's purpose text and content list in TOGAF 10. The
  sections are login-gated at pubs.opengroup.org and outside the
  Van Haren excerpt [2].
- The ARS's purpose and content list, and the standard's own
  statement of how the ARS and the ADD differ. Same reason.
- Who reads and who approves the ADD in particular, beyond the
  general rule that deliverables are signed off by the
  stakeholders [2].
- The phases in which the ADD is created and finalised. Neither
  the phase sections of Architecture Content Chapter 3 nor the ADM
  part were readable.
- Any TOGAF 10 statement distinguishing the ADD from a
  solution-level design, or any minimum content that tailoring
  must keep.
- Unverified recall, not a finding: I recall that TOGAF 9.2
  (Architecture Content, "Architecture Definition Document")
  listed these contents: scope; goals, objectives and constraints;
  architecture principles; baseline architecture; architecture
  models per state (business, data, application, technology);
  rationale and justification; mapping to the Architecture
  Repository; gap analysis; impact assessment; transition
  architecture. I also recall that it called the ADD qualitative
  and the ARS quantitative, the ARS holding "measurable criteria
  that must be met during the implementation of the architecture".
  None of this was opened in this run. It is to be checked
  against the 10th Edition before any use.

## Options

1. Treat the ADD as the SAD's counterpart on the strength of F2 to
   F5 now. Borrow only what is verified: a deliverable that
   contains artifacts, signed off by its stakeholders, configurable
   to purpose. Leave the content list open. This is cheap, but it
   borrows little.
2. Have the principal register for the evaluation copy and read
   Architecture Content 4.2 (the ADD and the ARS) and the ADM
   phases B to D, then ingest the findings as his own notes or
   paraphrase into `sources/`. This closes the card at source; it
   costs one registration and some reading, and must respect the
   licence (Unexpected).
3. Rest on the TOGAF 9.2 content list via secondary pages. This is
   fast, but it is the baseline the note was meant to beat. It is
   unverified for TOGAF 10 and rests on copies.

## Relevance to this project

This is my own inference. Option 2 is the one that answers the
card, chosen against option 3 because the brief's boundary between
the SAD and the solution design should not rest on a superseded
edition read second-hand. What is verified already supports
framing the SAD as a deliverable in TOGAF's sense: a container of
artifacts (views of building blocks), stakeholder-approved, and
adapted to purpose rather than fixed in form. TOGAF 10 also plans
architecture work down to "Solution Delivery" (F4), so a SAD at
solution level is not outside TOGAF's frame. Where the ADD stops
and solution design begins remains unread at source.

Consult when: the SAD brief's content list or its boundary to the
solution design is drafted; someone cites TOGAF as the authority
for what a SAD must hold; TOGAF text is to be quoted into a
project (licence).

## Sources

1. The TOGAF® Standard, 10th Edition (C220), catalogue page. The
   Open Group. Dated 19 May 2025 with TC1 applied (on the page,
   via summarising fetch).
   https://publications.opengroup.org/c220. Primary (publisher's
   catalogue). Read through a summarising fetch. Original.
2. The TOGAF Standard, 10th Edition: Content, Capability, and
   Governance, sample PDF. The Open Group, published through Van
   Haren. Dated 2022 (in-document "The Open Group Standard
   (2022)"; PDF metadata 2022-03-22).
   https://download.boekhuis.nl/9789401808675_fragm-docb.pdf.
   Primary text in a licensed publisher's excerpt; a copy of the
   standard, issued by its authorised publisher. Read partially:
   front matter, the full table of contents, and the opening pages
   of Architecture Content Chapter 1 (1.1, Figures 1-1 and 1-2).
   Text extracted locally from the PDF streams; several glyph runs
   are garbled, and only legible text is cited.
3. The TOGAF Standard, 10th Edition: ADM Practitioners Guide (TOGAF
   Series Guide), sample PDF. The Open Group, published through Van
   Haren. Dated 2022 (in-document "TOGAF Series Guide (2022)";
   PDF metadata 2022-03-22).
   https://api.boekenbank.be/sample_content/9789/401/808/9789401808729.pdf.
   Primary Series Guide text in a licensed publisher's excerpt; a
   copy, issued by the authorised publisher. Read partially: table
   of contents, Chapter 1 introduction, referenced documents.
   Extracted locally from the PDF streams.
4. TOGAF Standard 10th Edition, Architecture Content, Chapter 3
   (Architecture Deliverables, online). The Open Group.
   https://pubs.opengroup.org/togaf-standard/architecture-content/chap03.html.
   Primary. Not opened: redirects to the Open Group sign-in.
5. TOGAF Standard 10th Edition, online index. The Open Group.
   https://pubs.opengroup.org/togaf-standard/. Primary. Not
   opened: sign-in redirect.
6. TOGAF 9.2, Chapter 32 "Architecture Deliverables". The Open
   Group. https://pubs.opengroup.org/architecture/togaf9-doc/m/chap32.html.
   Primary for 9.2. Not opened: sign-in redirect.
7. TOGAF 9.0, Chapter 36 "Architecture Deliverables". The Open
   Group. https://pubs.opengroup.org/architecture/togaf90-doc/arch/chap36.html.
   Primary for 9.0. Not opened: sign-in redirect.
8. TOGAF 9 EPF work product "Architecture Definition Document".
   The Open Group.
   https://pubs.opengroup.org/architecture/togaf90-doc/epf/TOGAF9/workproducts/Architecture%20Definition%20Document_2B5C9F93.html.
   Primary for 9.0. Not opened: sign-in redirect.
9. TOGAF Pocket Guide (online). The Open Group.
   https://pubs.opengroup.org/pocket-guides/togaf-pocket-guide/main/introduction.html.
   Secondary (Open Group's own guide). Not opened: sign-in
   redirect.

## Opened and not used

- https://beingfluid.github.io/jekyll-gitbook/assets/gitbook/pdfs/M7.pdf
  returned HTTP 404 (it was a third-party course copy in any case).
- https://web.archive.org/web/2024/https://pubs.opengroup.org/togaf-standard/architecture-content/chap03.html:
  the fetch tool refused web.archive.org, so this was not
  retrieved.

## Search record

Queries, in order:
1. "TOGAF 10 Architecture Definition Document content
   pubs.opengroup.org"
2. "\"Architecture Definition Document\" TOGAF solution
   architecture series guide Open Group"
3. "\"Architecture Definition Document is the deliverable
   container\" \"10th Edition\""
4. "TOGAF Series Guide \"Solution Architectures\"
   publications.opengroup.org"

Pages opened, 13 fetch attempts: [4], [5], [2], [6], [7], the
archive snapshot (refused), [8], the C220 library redirect and
then [1], the M7 course PDF (404), [9], [3]. Of these, [1], [2]
and [3] returned content. [2] and [3] were read by decompressing
the saved PDFs locally; no further page was fetched for that.

Disconfirming query: no text was found that confines the ADD to
the enterprise level. The ADM Practitioners Guide's table of
contents plans ADM work for Strategy, Portfolio, Project and
Solution Delivery (F4). That is indirect support for the expected
answer; the ADD's own section was not read.

End of run: the opening budget, about ten to fifteen pages, was
spent. The stop rule's first clause, the content list read at
source, was not met because the source is behind a login. Its
second clause, the place in the ADM, was met only as far as the
table of contents shows: Architecture Content 4.2, Content
Framework by ADM phase.
