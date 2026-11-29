---
date: 2026-11-10
project: forge
topic: decisions and their approval in TOGAF 10
status: immutable
engine: claude
model: claude-opus-5-5
usage: —
run: tmp/research/2026-11-10-sad-architecture-content/05-decisions-approval
derived_from: research/2026-11-10-sad-architecture-content/00-plan.md, card 5; no attached notes; web sources below
---

# TOGAF 10 records decisions in the repository and approves through the Architecture Board, compliance review and contract: not verified at source

## In short

The card could not be answered from the standard's own text. Every
TOGAF page at The Open Group's online publication, 10th Edition and
the older 9.x editions alike, redirects to The Open Group's login
service [1][2][3], so the primary text was not read. The publisher's
public page confirms only that the 10th Edition is split into
Fundamental Content and Series Guides [4]. What was read beyond that
is secondary or tertiary. A vendor guide says the Architecture Board
monitors and controls Architecture Contracts [5]. An exam-prep guide
describes contracts, dispensations granted by the Board and
compliance reviews at milestone gates [6]. Neither describes what a
board expects to see in a document it approves. The disconfirming
query ("TOGAF has no artefact for recording individual architecture
decisions") was not settled at source either way. A search-engine
summary, never opened, places a Decision Log inside the Governance
Log of the Architecture Repository in TOGAF 9. The agent's own prior
knowledge says the same, unverified. The one unexpected point is
that the primary is behind a login, so the card's "read at source"
needs a person with an Open Group account, or the licensed book.

## Question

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

Baseline the note must beat: the common practitioner belief that
TOGAF governs through an Architecture Board, compliance reviews and
Architecture Contracts, and keeps a decision log in the Architecture
Repository's Governance Log. The note can confirm this only at the
secondary level and from memory. It cannot beat the baseline,
because the primary was not reachable.

## Key findings

F1. **The TOGAF Standard's text at its publisher is not openly
readable: every pubs.opengroup.org TOGAF page redirects to a
login.** [single source; direct observation of the publisher's
server] Requests for the 10th Edition index and an ADM chapter
[1], the 9.x online editions [2] and the 9.0 Part VII index and the
Architecture Repository chapter [3] all returned HTTP 302 to
identity.opengroup.org's OAuth authorise endpoint. An older
opengroup.org path returned a 301 to a target that could not be
fetched [3]. Whether registration is free was not established: the
publisher's TOGAF page [4] does not say, and the help-centre article
returned 403.

F2. **The 10th Edition is split into Fundamental Content and Series
Guides.** [single source; publisher's page] The publisher's page
says the standard "is divided into the TOGAF Fundamental Content and
the TOGAF Series Guides" (section "The TOGAF® Standard, 10th
Edition") [4]. The page does not name the Architecture Board,
compliance, contracts, the repository or a decision log. A
consultancy deck says in a bookmark title that the Fundamental
Content "is divided into six independent documents" (slide 10) and
that "Key concepts from TOGAF® 9.2 have not changed" (slide 20)
[7]. That deck is secondary, and only its bookmark titles were
readable. That the governance content (the Board, compliance,
contracts) carried over from 9.2 into the 10th Edition is therefore
plausible but unverified.

F3. **The Architecture Board monitors and controls Architecture
Contracts.** [single source; vendor write-up, secondary] A guide by
a vendor of EA tooling says the Board is "responsible for monitoring
and controlling Architecture Contracts". It has no byline, is dated
2025-02-17, names no edition and quotes no text of the standard
[5]. The page does not describe how the Board approves a document,
and it mentions neither dispensations nor a decision log [5].

F4. **The Board grants dispensations, compliance reviews run at
milestone gates against checklists, and contracts come in three
kinds: business users, development teams, and suppliers or
partners.** [single source; exam-prep study guide, tertiary] The
guide calls a dispensation a "formal, time-bound authorization" from
the Architecture Board. It places compliance reviews at gates such
as an architecture gate, a detailed-design gate and a pre-production
gate, with domain checklists. It calls a contract a "joint
agreement" [6]. The page names no edition for this section, has no
byline, and says it is not affiliated with the exam sponsors [6].
Treat it as practitioner paraphrase, not the standard.

F5. **No source read at any level says what the Board expects to
see in a document it approves.** [gap] Neither [5] nor [6] gives
approval criteria or required contents for an approvable
architecture document.

F6. **The agent's own prior knowledge, not verified at source.**
This is not a finding of this run. It is stated so that whoever
reads the primary knows what to check. As the agent recalls TOGAF
9.2:
- The Architecture Repository contains a Governance Log. Its
  contents include a Decision Log, compliance assessments,
  capability assessments, a calendar, a project portfolio and
  performance measurement.
- The Architecture Board's stated responsibilities include
  consistency between sub-architectures, being the basis for
  decision-making on the architectures, enforcing architecture
  compliance and granting dispensations.
- Phase G uses a Compliance Assessment and a signed Architecture
  Contract.
- The Architecture Definition Document includes a rationale and
  justification for the architectural approach.

The agent expects the 10th Edition's Enterprise Architecture
Capability and Governance document and its Architecture Content
document to carry these, but did not see either. A search-engine
summary, never opened, gave the same Governance Log contents list
for TOGAF 9. It attributed the list to a TOGAF 9 template and quoted
the Decision Log definition as "A log of all architecturally
significant decisions that have been made in the organization". The
summary is not cited for content.

## Unexpected

The card assumes the standard can be read at its publisher. It
cannot be read without logging in to The Open Group's identity
service, and this includes the older 9.x online editions [1][2][3].
A "read at source" stop rule therefore needs a person with an Open
Group account, or the licensed print or e-book volume. The
search-engine results show the volume "The TOGAF Standard, 10th
Edition – Content, Capability, and Governance" sold by The Open
Group's publishing partner, also as a "2025 Update". That listing
was not opened. If it holds, the governance text may have been
revised in 2025, and the edition to cite needs pinning.

## Not found

- The text of the 10th Edition's governance chapters (Architecture
  Board, Architecture Compliance, Architecture Contracts,
  Architecture Governance), looked for at pubs.opengroup.org (login
  wall) and through web.archive.org (not fetchable from this
  environment).
- The 10th Edition's text on the Architecture Repository and its
  Governance Log or Decision Log, looked for at the same places.
- Any statement of what an approvable architecture document must
  carry for the Board, looked for in [5] and [6] and absent.
- Any statement on whether the standard expects decisions made
  elsewhere to be gathered into one approved document, or
  referenced from a log. Nothing was found at any level.
- Whether access to the online standard is free after registration:
  [4] is silent and the help article was refused (403).

## Options

- **Read the primary with an account.** The principal, or someone
  with an Open Group login, opens the 10th Edition's governance
  chapters and the Architecture Content document. The card is then
  answered at source. It costs a person's time and an account.
- **Use the licensed book.** The "Content, Capability, and
  Governance" volume, as an ingested source, is citable and stable.
  It costs a purchase, and the original and 2025-update editions
  must be told apart.
- **Proceed on secondary sources.** The brief takes the Board,
  compliance review and contract shape from [5] and [6], marked
  unverified. This is cheap, but the claims about what the
  standard's text contains stay unverified, and [6] is tertiary.

## Relevance to this project

Recommendation: do not let the brief state what TOGAF 10 requires of
an approvable document, or where it keeps decisions, on the strength
of this note. Read the primary first, through an account or the book
(the first two options). This is chosen against proceeding on
secondary sources: the card's question is exactly what the
standard's text says, and no source read here says what a board
expects in a document. The agent's own inference, unverified: the
standard most likely keeps decisions in a Decision Log within the
repository's Governance Log, separate from any one document. If so,
a SAD that gathers decisions from the whole chain would be a
document-centred variant, not the standard's own mechanism. Whether
that holds has to be checked at source.

Consult when: the SAD brief is written or reviewed on approval or
decision recording; when someone obtains access to the TOGAF 10 text
and the claims of F6 need checking; when the question arises whether
TOGAF can be read openly.

## Sources

1. The TOGAF Standard, 10th Edition, online publication. The Open
   Group. Undated (login wall).
   https://pubs.opengroup.org/togaf-standard/ and
   https://pubs.opengroup.org/togaf-standard/adm/chap02.html.
   Primary. Not opened: each redirected to The Open Group's login.
   Cited only for that observation. Original.
2. TOGAF 9.x online edition. The Open Group. Undated (login wall).
   https://pubs.opengroup.org/architecture/togaf9-doc/arch/ and
   https://pubs.opengroup.org/architecture/togaf91-doc/m/chap41.html.
   Primary. Not opened: redirected to login. Cited for the redirect
   only. Original.
3. TOGAF 9.0 online edition, Part VII and chapter 41. The Open Group.
   Undated (login wall).
   https://pubs.opengroup.org/architecture/togaf90-doc/m/pt7.html,
   https://pubs.opengroup.org/architecture/togaf90-doc/arch/chap41.html;
   also https://www.opengroup.org/architecture/togaf8-doc/arch/chap26.html
   (301 to an unfetchable target). Primary. Not opened: login
   redirect, or an unfetchable redirect. Cited for the redirects
   only. Original.
4. The TOGAF® Standard (product page). The Open Group. Undated
   (footer copyright 1995–2026). https://www.opengroup.org/togaf.
   Primary, the publisher on its own standard. Summarised fetch.
   Original.
5. Comprehensive Guide to the Architecture Board in TOGAF ADM. Visual
   Paradigm, no byline. Dated 2025-02-17 (byline date on page).
   https://togaf.visual-paradigm.com/2025/02/17/comprehensive-guide-to-the-architecture-board-in-togaf-adm/.
   Secondary, a vendor of EA tooling writing on the field. Summarised
   fetch. Original write-up, quoting no text of the standard.
6. 6.4 Architecture Contracts, Dispensations & Compliance Reviews.
   OpenExamPrep, no byline. "Last updated: November 2026" (on page).
   https://open-exam-prep.com/study-guides/togaf/adm-governance-change-and-requirements/architecture-contracts-and-dispensations.
   Tertiary, an exam-prep paraphrase. Summarised fetch. Original
   paraphrase, no edition named.
7. The TOGAF Standard 10th edition – what's new (slide deck).
   Detecon, presenter named in a bookmark. Undated in the file; the
   upload path says 2026/01.
   https://www.detecon.com/wp-content/uploads/2026/01/The-TOGAF-Standard-10th-edition-whats-new.pdf.
   Secondary, a consultancy's training deck. Partially read: only
   the PDF bookmark titles were readable, the slide bodies were
   compressed or images. Original.

## Opened and not used

- https://download.boekhuis.nl/9789401808705_fragm-docb.pdf: below
  the bar. Its readable metadata says it is a TOGAF series title list
  (InDesign, 2022), and the body could not be extracted.
- https://help.opengroup.org/hc/en-us/articles/32726995273362-Understanding-the-TOGAF-Standard:
  refused with 403, no content.

## Search record

Queries, in order:
1. TOGAF 10 Architecture Board governance at pubs.opengroup.org.
2. TOGAF "Governance Log" "decision log" Architecture Repository.
3. Architecture Board "responsible and accountable for" contracts
   compliance.
4. TOGAF 10 "Enterprise Architecture Capability and Governance"
   Architecture Board chapter.
5. opengroup.org 10th Edition Fundamental Content documents.
6. The verbatim Decision Log definition. It returned only ADR
   literature, no TOGAF text.

Pages opened (13 openings):
- the 10th Edition index and ADM chapter [1];
- the 9.x index [2];
- the 9.0 Part VII [3];
- the 9.1 chapter 41 [2];
- the TOGAF 8 path [3];
- the boekhuis PDF;
- opengroup.org/togaf [4];
- the Open Group help article (403);
- the 9.0 chapter 41 [3];
- the Visual Paradigm guide [5];
- the Detecon deck [7];
- OpenExamPrep [6].

web.archive.org was attempted and refused by the environment (not
counted).

Disconfirming query: not settled at source. No opened page says
TOGAF lacks a decision artefact, and no opened page shows that it
has one. A search-engine summary, not opened, and the agent's prior
knowledge both point to a Decision Log within the Governance Log
(TOGAF 9). That is the expected answer, unverified.

Run ended by the opening budget. The first part of the stop rule,
"the governance chapter and the place of decisions read at source",
could not be met: the source is behind The Open Group's login.
