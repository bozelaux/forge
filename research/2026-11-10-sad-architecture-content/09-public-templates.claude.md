---
date: 2026-11-10
project: forge
topic: public SAD templates, their readers and approvers, and the boundary to a design
status: immutable
engine: claude
model: claude-opus-5-5
usage: —
run: tmp/research/2026-11-10-sad-architecture-content/09-public-templates
derived_from: research/2026-11-10-sad-architecture-content/00-plan.md, card 9; no attached notes; web sources below
---

# Public SAD templates share a common core and name technical readers; most public-administration templates combine architecture and detailed design in one document, while the method templates separate them by a criterion

## In short

I read four templates from four owners: Washington State's WaTech, the
US CMS, the SEI and arc42. I also read the deliverables page of a UK
agency (the MCA) that names a High Level Design template, though I did
not open the template itself. All of them share a core: purpose and
scope, constraints and principles, context and overview, a
decomposition into components or views, interfaces, data,
infrastructure or deployment, security, quality requirements,
decisions with their rationale, risks and a glossary. The readers they
name are almost all technical roles. None names a board as a reader.
Approval appears only in the public-administration templates, by
named project roles (WaTech, CMS) or by an Architecture Review Board
(MCA). Suppliers appear as producers (MCA "partners") or as owners of
parts (WaTech "Vendor"), not as readers. Analysts appear as
stakeholders in the SEI template.

The two public-administration templates I read whole put architecture
and detailed design in one document. WaTech's approvers sign "the
high-level and detailed technical architecture", and the CMS document
has a section 7 called "Detailed Design". Both push interface and
database detail out to separate documents (ICDs, the CMS DDD). The
method templates draw the line by a criterion instead. The SEI
template puts an element's public side in the SAD and leaves internal
implementation to "downstream documentation". arc42 sets the depth
"as detailed as your stakeholders need it". Neither template gives a
design document of its own.

The disconfirming query mostly matched the expectation: most templates
keep both levels in one document, and a few split them. The
confidence is moderate: four templates were read in full or nearly in
full, and two owners from the card were unreachable. The unexpected
finding is that CMS draws its line upstream of the design document,
not between architecture and design. Alternatives are worked in an
earlier, separate concept document.

## Question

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

Baseline to beat: the common belief that a "SAD" is a high-level
document with a separate low-level or detailed design below it, and
that it is approved by an architecture board. This note tests both
halves against templates that are actually published.

## Key findings

**F1. The templates share a core of sections, and each owner adds
sections of its own.** [consensus across four templates; primary
templates]
- **WaTech** [2]: Introduction (Audience, Scope with in and out),
  Architectural Principles & Constraints with a high-level overview
  and diagram, Detailed System Components, Interface Integration
  Inventory, Data Architecture (with an ERD), Infrastructure
  Architecture, Security Architecture, Non-Functional Requirements,
  Functional Requirements, Support & Maintenance Architecture,
  Solution Architecture Risks, Roles and Responsibilities (with a
  RACI), Key Performance Indicators, and an Acronyms appendix. A
  Document History table and a Document Approvals table precede the
  body.
- **CMS** [3]: Introduction; General Overview and Design
  Guidelines/Approach (assumptions, constraints, risks, alignment with
  the Federal Enterprise Architecture); Design Considerations (goals,
  methods, architectural strategies with the alternatives rejected,
  performance engineering); System Architecture and Architecture
  Design (logical, hardware, software, information, communications,
  security, performance, diagram); System Design (database, data
  conversion, interfaces, UI); Operational Scenarios; Detailed Design;
  System Integrity Controls; External Interfaces. Appendices: Record
  of Changes, Acronyms, Glossary, Referenced Documents and Approvals.
- **SEI** [5]: a Documentation Roadmap (configuration control, purpose
  and scope, how the SAD is organised, stakeholder representation,
  viewpoint definitions, how a view is documented); then background
  and rationale ("why the architecture is what it is"); the views;
  relations among views; referenced materials; and a directory with
  glossary.
- **arc42** [6]: twelve sections. These are introduction and goals,
  constraints, context and scope, solution strategy, building block
  view, runtime view, deployment view, crosscutting concepts,
  architecture decisions, quality requirements, risks and technical
  debt, and glossary.

What is particular to each: WaTech's SAD also carries project and
operations content (a RACI, support tiers, KPIs). CMS adds operational
scenarios and build-level detail. The SEI template is organised around
views and stakeholder concerns, following IEEE 1471. arc42 is the
only one with a dedicated section for architecture decisions, though
CMS asks for decisions with rejected alternatives under "Architectural
Strategies" [3].

**F2. The readers named are technical roles; no template names a
board as a reader.** [consensus; primary templates]
- **WaTech** [2] tells the author to name an audience "including
  architects, developers, technical leads, integration developers,
  Quality Assurance (QA) teams, Product Owner" (Introduction,
  Audience).
- **CMS** [3] says the SDD exists "to give the development team
  guidance on the architecture of the system to be developed"
  (Purpose of the SDD).
- **SEI** [5] reproduces the IEEE 1471-2000 minimum: "Users",
  "Acquirers", "Developers", "Maintainers" (Stakeholder
  Representation). It then offers a longer list that includes
  customer, program management, external organizations, auditors, and
  security engineers and certifiers. In the body text it names "the
  security analyst" and "the performance analyst" as stakeholders,
  and an "analyst" among the roles.
- **arc42** [7][8] names "(Potentially) all stakeholders of a system,
  that require information about the architecture". Its stakeholder
  table includes those who "have to come up with decisions about the
  system or its development" (section 1.3).
- **Suppliers:** they appear as authors in the MCA's practice, where
  partners produce the HLD [10]. In WaTech they appear as owners in
  the example tables ("Vendor" owns the development environment and
  Tier 3 support) [2]. In SEI they appear as "Acquirers" on the other
  side of the relationship [5]. No template names a supplier as a
  reader.
- **Business analysts:** WaTech lists "Business Analyst" only in the
  example of its Roles and Responsibilities table [2], not among the
  readers.

**F3. Approval: the public-administration templates have sign-off by
named roles or a board; the method templates have none.** [consensus
within each family; primary templates and one summarised page]
- **WaTech** [2] has a Document Approvals table (name, project role,
  date). It also carries the statement "I acknowledge and approve the
  high-level and detailed technical architecture of the system and/or
  solution."
- **CMS** [3], Appendix E, gives "Examples of such individuals are
  Business Owner, Project Manager (if identified), and any appropriate
  stakeholders."
- **MCA** [10]: High Level Designs are "submitted to the Architecture
  Review Board (ARB) for approval". This rests on a summarised fetch.
- **SEI** [5] has revision and configuration-control information but
  no approval. **arc42** has no approval section either [6][7]. Both
  rest partly on summarised fetches.
- **WaTech's process page** [1] gives validation of architecture
  readiness to an enterprise team. It names no approver. Summarised
  fetch.

**F4. Public-administration templates keep architecture and detailed
design in one document and move the bulky detail into satellite
documents.** [two of two public templates read whole; primary; a
third, HUD, seen only in a search snippet and not counted]
- **WaTech** [1][2] describes the SAD as providing "both a high‑level
  and detailed technical design" of the solution (page [1]). Its
  component table points to "Technical Design Specs", and its
  interface inventory points to ICDs [2].
- **CMS** [3] says "The high-level system design is further decomposed
  into low-level detailed design specifications for each system
  component" (Introduction). Its section 7 asks for "the information
  needed for a system development team to actually build and integrate
  the hardware components". It sends database detail to a separate
  DDD and interface detail to separate ICDs (sections 5.2, 9).
- In both, the line runs inside one document between sections, not
  between documents. The document's name does not predict its depth:
  WaTech's "Solution Architecture Document" contains detailed design.

**F5. The method templates separate architecture from design by a
criterion, not by a second document.** [consensus of two method
owners; primary]
- **SEI** [5] tells the author to state "the criteria for deciding
  which design decisions are architectural (and therefore documented
  in the SAD), and which design decisions are non-architectural (and
  therefore documented elsewhere)". It fixes the test: details "having
  to do solely with internal implementation ... are not architectural
  and will not be documented in a SAD". The definition gives "what
  information is relegated to downstream documentation" (section 1.2).
  It also suggests a SAD can be split into several volumes, by views
  or with interfaces in their own volume. That is a split of the
  architecture itself, not a split from design.
- **arc42** [9] answers how detailed the building block view should be
  with "As detailed as your stakeholders need it" and "Show at least
  level-1". It names no design document below. Summarised fetch.

**F6. Disconfirming query: practice does not draw one line.**
[emerging; four templates and one summarised page]
- Among the public templates, the line is a section boundary inside
  one document [2][3].
- The MCA uses a "High Level Design" as its board-approved document
  [10], which implies a lower design. The page names none.
- The method owners draw the line conceptually [5][9].
- The expectation "most keep both in one document, a few split them"
  holds for the public templates read. No template among those read
  splits them into two named documents.

## Unexpected

- **CMS draws its line upstream, not downstream.** The CMS SDD [3]
  takes its input from a separate earlier document, the "High Level
  Technical Design Concept/Alternatives", together with the
  Requirements Document and the Logical Data Model (Introduction). In
  that life cycle, alternatives are weighed before the design document
  starts, and the design document then runs from architecture down to
  build-level detail. The card assumes the boundary of interest lies
  between the SAD and a design below it. CMS suggests a boundary
  between options and one chosen design is at least as common.
- **WaTech's SAD carries project and operations content** [2]. This
  covers the governance of functional requirements, the support tiers
  and swim lanes, a RACI, a team structure and KPIs for interface
  integration. In that template the SAD is also a handover and
  governance document, not only a description of structure.

## Not found

- **The TOGAF Architecture Definition Document.** The Open Group page
  redirected to a login, so it is gated, and I did not use it.
- **A university-published SAD template.** The search returned review
  board pages (Ottawa, McGill, Rochester, QMUL), not templates; none
  were opened.
- **The Government of Canada GC EARB presenter template.** It was not
  located as a file.
- **The Virginia (VITA) Architecture Overview Document.** Its glossary
  entry on the "High Level Section" returned 404.
- **The HUD technical design template.** It was seen only in a search
  result, not opened, and is not cited for content.
- **The MCA HLD template itself.** It was not opened. Its sections are
  unknown.
- **A template naming a board, a supplier or business analysts as
  intended readers.** None was found among those read.
- **The stop rule.** It asks for five templates of different owners
  read whole. Two were read whole (WaTech, CMS), one in large part
  (SEI), one by its section list and help pages (arc42), and one only
  by a deliverables page (MCA). Five whole templates were not reached.

## Options

1. **Line by criterion (the SEI and arc42 way).** The SAD holds what
   other parts or parties depend on: structure, interfaces, qualities
   and decisions. What concerns only one part's insides goes to the
   solution design. This is clean and works with any document set. It
   needs the criterion stated in the SAD itself, as SEI asks.
2. **Line by document set (the public-administration way).** One
   document holds high-level and detailed design, with satellites
   (ICDs, data design) for bulk. This is familiar to public sign-off
   processes, but the SAD grows into a build specification and its
   approvers sign detail they may not judge.
3. **Line upstream (the CMS way).** Alternatives and the choice of
   approach are kept apart from the design that follows. This
   separates deciding from specifying, at the cost of one more
   document.

## Relevance to this project

My recommendation is a line by criterion (Option 1), stated in the
SAD's own definition. The SAD would carry what crosses a boundary
between parts, owners or parties: context, decomposition, interfaces,
data ownership, deployment, cross-cutting qualities, decisions with
rationale and risks. Internal design of a part would go to the
solution design. This rests on [5] and [9], and on the fact that the
public templates which merged the two levels still pushed detail into
satellites [2][3]. I chose it against the merged public-administration
form, because that form makes approvers sign build detail.

On readers, the templates do not support a board as a reader. A board
appears only as an approver [10], and in [2][3] approval is by named
project roles. A supplier appears as author or owner, and analysts
appear only as stakeholders in [5]. If the brief names a board, a
supplier and analysts as readers, that is a choice of its own, not
the usual practice in these templates. This is my inference from the
templates read.

Consult when: drawing the SAD's boundary to the solution design;
choosing the SAD's sections; naming its readers and approvers; or
deciding whether the choice between alternatives belongs inside the
SAD or before it.

## Sources

1. "S5: Validate Architecture and Security Readiness", WaTech
   (Washington Technology Solutions). Undated: footer © 2022, template
   file path 2026-04. https://watech.wa.gov/node/2988. Primary; read
   by summarised fetch; original.
2. "Solution Architecture Document Template" v1.0 (.docx), WaTech.
   Dated by its file path 2026-04.
   https://watech.wa.gov/sites/default/files/2026-04/Solution%20Architecture%20Document%20v1.0.docx.
   Primary; read in full (text extracted from the file); original.
3. "System Design Document" template (.docx), CMS (Centers for
   Medicare & Medicaid Services), Target Life Cycle. Undated.
   https://www.cms.gov/research-statistics-data-and-systems/cms-information-technology/tlc/downloads/system-design-document.docx.
   Primary; read in full, except that long instruction paragraphs of
   sections 1 to 5 were read to their first 400 characters; original.
4. "Views and Beyond Documentation Template", SEI, Carnegie Mellon
   University. Byline 2006-02-06.
   https://www.sei.cmu.edu/library/views-and-beyond-documentation-template.
   Primary; read by summarised fetch; original.
5. SEI Software Architecture Document template, file
   "SAD_template_05Feb2006.dot" in
   https://www.sei.cmu.edu/documents/1575/2006_011_111_519383.zip.
   Dated 2006-02-05 by its file name. Primary; read partially: the
   cover, tips, table of contents and Section 1 (Documentation Roadmap
   through Viewpoint Definitions, and the start of "How a View is
   Documented"); the bodies of sections 2 to 6 were not read;
   original.
6. "arc42 documentation" (home), arc42. Undated.
   https://docs.arc42.org/home/. Primary; read by summarised fetch;
   original.
7. "Section 1: Introduction and Goals", arc42. Undated.
   https://docs.arc42.org/section-1/. Primary; read by summarised
   fetch; original.
8. "Question A-5: What's the target audience of architecture
   documentation?", arc42 FAQ. Undated; the page shows "as of 9 Nov
   2026". https://faq.arc42.org/questions/A-5/. Primary; read by
   summarised fetch; original.
9. "Question C-5-4: How detailed shall we document or specify the
   building block view?", arc42 FAQ. Undated.
   https://faq.arc42.org/questions/C-5-4/. Primary; read by summarised
   fetch; original.
10. "Architectural deliverables", Maritime and Coastguard Agency (UK),
    Strategy, Design & Architecture. Undated.
    https://mca-sda.mcga.gov.uk/guidance/architectural-deliverables.
    Primary; read by summarised fetch; original.

## Opened and not used

- https://github.com/nocomplexity/ArchitecturePlaybook/blob/master/sad_template.md:
  an adaptation of the SEI template [5] with no author, date or
  licence shown, so a copy.
- https://faq.arc42.org/allquestions/: an index of titles only.
- https://pubs.opengroup.org/architecture/togaf9-doc/arch/chap32.html:
  redirected to a login, so gated.
- https://raw.githubusercontent.com/arc42/arc42-template/master/EN/asciidoc/src/01_introduction_and_goals.adoc:
  404.
- https://www.vita.virginia.gov/policy--governance/glossary/cov-itrm-glossary/h/high-level-section-hls.html:
  404.

## Search record

Queries, in order:
1. solution architecture document template government
2. software architecture document template university arc42
3. SEI Views and Beyond template wiki
4. arc42 FAQ architecture versus detailed design
5. university solution architecture document template with an
   architecture review board
6. CMS Target Life Cycle High Level Technical Design / Detailed Design
   template
7. GC EARB solution architecture template
8. the disconfirming query: architecture and detailed design in one
   template or separate, HLD/LLD government template

Pages opened: 15. They were WaTech S5, the WaTech docx, arc42 home,
the nocomplexity template, the SEI library page, the SEI zip, the
arc42 FAQ index, the CMS docx, the MCA deliverables page, TOGAF (login
redirect), the arc42 raw template (404), FAQ A-5, FAQ C-5-4, arc42
section 1 and VITA (404). One further attempt, the SEI wiki, failed on
connection reset.

The disconfirming query found no template that splits the
architecture document from a design document into two named
documents. It surfaced a HUD template combining both (snippet only,
not opened) and the VITA sectioned document (unreachable).

The run ended on the opening budget. The stop rule's five whole
templates of different owners were not reached: two whole, one in
large part, one by section list and help pages, and one only by a
deliverables page.
