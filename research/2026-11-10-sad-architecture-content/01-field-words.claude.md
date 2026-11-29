---
date: 2026-11-10
project: forge
topic: existing comparison of TOGAF 10, 42010:2022, arc42; the field's names for the document
status: immutable
engine: claude
model: claude-opus-5-5
usage: —
run: tmp/research/2026-11-10-sad-architecture-content/01-field-words
derived_from: research/2026-11-10-sad-architecture-content/00-plan.md, card 1; no attached notes; web sources below
---

# No published comparison of the three was found, and "solution architecture document" is a term of practice, not of the standards

## In short

No published comparison of what TOGAF 10, ISO/IEC/IEEE
42010:2022 and arc42 each expect an architecture document of one
solution to hold turned up, academic or practitioner. The only
cross-mapping found is on the site of the Architecture Description
Standard (ADS). ADS is one individual's openly licensed standard
for a "Solution Architecture Document", and it maps its sections
to TOGAF's four domains, to the 42010 conceptual model and to arc42
by aspect. It maps nothing to TOGAF's Architecture Definition
Document [3][4]. The three standards use three different words:
42010 speaks of an "architecture description" [2]; arc42 speaks of
"architecture documentation" and calls itself a template for
documenting software architecture [1][5]; TOGAF's word,
"Architecture Definition Document", could not be confirmed from a
primary page in this run, because every Open Group publication page
now redirects to a login. The disconfirming query went as expected.
None of the three opened standards' pages defines "solution
architecture document". The one definition found is ADS's own [3],
so the term is a practice term with no single definition. This
rests on few sources. The TOGAF and ISO primaries were unreachable,
and that is the main weakness of the note.

## Question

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

The baseline to beat is the common belief that TOGAF's ADD,
42010's architecture description and arc42's template are three
names for one document. The note must say whether anyone has
compared them and what each standard calls the thing, from the
standards' own pages.

## Key findings

**F1. No published comparison of all three standards on what a
single solution's architecture document holds was found.**
[single source for the one partial mapping; practitioner claim]
Neither the broad nor the academic searches returned a survey or
comparison that covers TOGAF, 42010 and arc42 together. The one
cross-mapping opened is the "framework alignment" page of ADS [4].
It maps ADS sections to TOGAF's four architecture domains
(business, data, application, technology), not to any TOGAF
deliverable. It maps 42010's core concepts to ADS elements, with
"Architecture Description" mapped to "the full SAD". It compares
with arc42 only by aspect: both are view-based, both have quality
sections and a glossary, and ADS adds dedicated security and data
views where arc42 treats security as a crosscutting concept. No
edition of 42010 is named on that page. The page belongs to a
competing template, so its comparison is not neutral. Read through
a summarising fetch.

**F2. arc42 calls itself a template for documenting software
architecture and does not name the document it produces.**
[consensus within the primary; vendor's own documentation]
The arc42 overview says arc42 "answers two questions in a pragmatic
way: what should you document and communicate about your
architecture, and how". It lists twelve sections, from
"Introduction & Goals" to "Glossary", with "Architectural
Decisions", "Quality Requirements" and "Risks & Technical Debt"
among them [1]. Its only name for the output is "architecture
documentation" [1]. The FAQ site carries the tagline "The proven
template for documenting software architecture" [5]. The overview
mentions neither ISO 42010 nor TOGAF [1]. Quotes come through a
summarising fetch.

**F3. The 42010 word is "architecture description", and the
standard's central idea is that an architecture and its
description are two different things.** [single source, secondary;
the ISO primary was not reachable]
arc42's own page on the standard says it "provides a framework for
creating, evaluating, and comparing architecture descriptions" and
that "a central theme of the standard is the distinction between an
architecture and an architecture description". It also says the
standard requires that "decisions and their rationale be
documented" [2]. iso.org returned 403, so the standard's own
abstract was not read. Search snippets claimed that 42010 does not
prescribe a document structure or a process, but no opened page
established this (see Not found).

**F4. TOGAF 10's definition of the Architecture Definition
Document could not be read from a primary in this run.** [not
established]
Four Open Group publication pages (TOGAF 10 Architecture Content;
TOGAF 9, 9.1 and the TOGAF 9 EPF work-product page) all redirect to
an Open Group login. A search snippet attributed a definition of the
ADD to a TOGAF 9 page, calling it a deliverable container for core
architectural artifacts. That snippet is not used here as a finding.
The only opened page that speaks of TOGAF's document scope is ADS,
which claims that "TOGAF describes what an architecture should
address but not the document structure" [4]. That is a single
practitioner claim, unverified against TOGAF.

**F5. "Solution Architecture Document" is defined by none of the
three standards; the one definition found is ADS's own.** [single
source for the definition; the absence from the standards rests on
the pages opened]
ADS defines the SAD as "the single document that describes how a
technology solution is designed, built, and operated" [3]. The
overview does not claim the term from TOGAF, 42010 or arc42; it
cites Kruchten's 4+1 model and the cloud Well-Architected
frameworks instead [3]. ADS is published by one individual under
CC BY 4.0, with no organisation behind it and no publication date
[3]. The disconfirming query ("solution architecture document"
definition standard) found no standards body defining the term, as
the card expected.

## Unexpected

ADS [3][4] is the closest thing found to the kind the brief is
naming. It is an openly licensed standard for a document of one
solution, organised as views, quality attributes, and lifecycle and
governance, with depths of documentation and a conformance rule.
Its maturity, adoption and stability are unknown. It is served from
Cloudflare Pages preview subdomains with hash prefixes, so the URLs
may not last. It is a lead for the content cards, not an authority.

The Open Group's TOGAF publications are no longer open to an
anonymous reader, which matters to any card that must cite TOGAF
wording. The card assumed the TOGAF 10 ADD definition can be quoted
from a public page; in this run it could not.

## Not found

- The TOGAF 10 (or 9.x) text defining the Architecture Definition
  Document: every pubs.opengroup.org page tried redirected to a
  login. A Van Haren-hosted PDF fragment did not render as text.
- The ISO/IEC/IEEE 42010:2022 abstract on iso.org (HTTP 403). A
  national-catalogue copy (iteh.es) did not resolve.
- An academic survey or systematic mapping study comparing
  architecture documentation templates or frameworks across the
  three. Searches returned a 42010 mapping study (Springer, on a
  university proxy, not opened) and a 2026 arXiv paper extending
  arc42 and C4, which compares frameworks for AI systems only.
- An arc42 statement on its conformance with 42010 or IEEE 1471:
  the FAQ entry a slide deck pointed to (C-10-2) is now about
  quality scenarios.
- The terms "software architecture document" and "architecture
  definition document" as used on a standards body's page were not
  reached.

## Options

1. Name the kind by the 42010 word, architecture description, as
   the conceptual frame, and keep "solution architecture document"
   as the practice name. This is grounded in the one reachable
   standard's concept [2], and it avoids a term no standard owns.
   The 42010 primary text was not read, though.
2. Name it after TOGAF's Architecture Definition Document. This is
   familiar to enterprise architects, but the definition is
   unverified here and TOGAF frames the ADD across enterprise
   domains, so it may not fit a document of one solution.
3. Name it "solution architecture document" and define it in the
   forge's own words, citing ADS [3] as one prior definition. This
   matches common practice, but the definition is the forge's own
   to defend.

## Relevance to this project

My own inference: option 3 with option 1 as its frame fits the
evidence best. The field has no owned definition of a solution
architecture document (F5), the one reachable standard gives the
concept and its key distinction (F3), and arc42 gives a concrete
section list [1] that a content card can compare against. Option 2
is chosen against because its wording could not be verified. Before
the brief cites TOGAF wording, someone with Open Group access, or a
licensed copy, has to read the ADD section.

Consult when: naming the architecture-document kind in the brief;
deciding whether to cite TOGAF or 42010 wording; looking for a prior
section structure (arc42, ADS) to compare a template against.

## Sources

1. arc42 overview, arc42 (Gernot Starke, Peter Hruschka), undated
   (footer copyright 2003–2026), https://arc42.org/overview;
   primary (the vendor's own documentation); summarising fetch, the
   whole page; original.
2. ISO/IEC/IEEE 42010:2022 – Architecture Description, arc42 quality
   model site (Gernot Starke), undated,
   https://quality.arc42.org/standards/iso-42010; secondary (about
   ISO's standard); summarising fetch, the whole page; original.
3. Architecture Description Standard, overview, Andi Chandler,
   undated, https://6b171f51.archstandard.pages.dev/v1/standard/overview/;
   primary for ADS's own definition, secondary on the field;
   summarising fetch, the whole page; a preview deployment of the
   archstandard site.
4. Architecture Description Standard, framework alignment, Andi
   Chandler, undated,
   https://086c109d.archstandard.pages.dev/v1/standard/framework-alignment/;
   secondary (its claims about TOGAF, 42010 and arc42); summarising
   fetch, the whole page; a preview deployment of the archstandard
   site.
5. arc42 FAQ, question C-10-2, arc42 (Gernot Starke), undated,
   https://faq.arc42.org/questions/C-10-2/; primary; summarising
   fetch, used for the site tagline only; original.
6. TOGAF Standard 10, Architecture Content, chapter 3, The Open
   Group, https://pubs.opengroup.org/togaf-standard/architecture-content/chap03.html;
   primary; not opened (redirect to login).
7. ISO/IEC/IEEE 42010:2022, ISO, https://www.iso.org/standard/74393.html;
   primary; not opened (HTTP 403).

## Opened and not used

- https://pubs.opengroup.org/architecture/togaf9-doc/arch/chap32.html:
  redirected to login, no content.
- https://pubs.opengroup.org/architecture/togaf90-doc/epf/TOGAF9/workproducts/Architecture%20Definition%20Document_2B5C9F93.html:
  redirected to login, no content.
- https://pubs.opengroup.org/architecture/togaf91-doc/arch/chap36.html:
  redirected to login, no content.
- https://download.boekhuis.nl/9789401808606_fragm-docb.pdf: the PDF
  did not yield readable text.
- https://faq.arc42.org/questions/B-17/: off the question (arc42 and
  C4).
- https://iteh.es/catalog/standards/iso/5fed7736-385f-477c-9133-5ba449a3c3b8/iso-iec-ieee-42010-2022:
  DNS failure, no content.
- https://www.mit.edu/~richh/writings/hilliard-p1471-togaf-impact.pdf:
  the body text was unreadable through the fetch; only the outline
  showed (IEEE 1471 impact on TOGAF, about 2000), which is
  superseded in any case.
- https://arxiv.org/abs/2603.28735 (RAD-AI, 2026): off the question;
  it extends arc42 and C4 for AI systems and does not compare the
  three standards.

## Search record

Queries: (1) TOGAF 10 Architecture Definition Document definition;
(2) comparison arc42 ISO 42010 TOGAF architecture documentation;
(3) "solution architecture document" definition standard (the
disconfirming query); (4) arc42 faq ISO 42010 IEEE 1471 arc42
compliant; (5) iso-architecture.org 42010 architecture description
definition; (6) survey software architecture documentation practice
templates arc42 42010 systematic mapping study. Pages opened: 15, of
which 7 returned no usable content (4 Open Group logins, the iso.org
403, one DNS failure, one unreadable PDF), plus an eighth PDF that
was unreadable. Every fetch was a summarising fetch, so every quote
above came through that layer. The disconfirming query found no
standards body defining "solution architecture document". The only
definition it found was ADS's, which confirms the expectation. The
run ended on the opening budget. The stop rule's condition of a
primary page for each standard was met only for arc42; the TOGAF and
ISO primaries were unreachable.
