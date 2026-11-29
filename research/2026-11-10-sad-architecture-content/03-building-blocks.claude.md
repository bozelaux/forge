---
date: 2026-11-10
project: forge
topic: building blocks and their interfaces in TOGAF 10
status: immutable
engine: claude
model: claude-opus-5-5
usage: —
run: tmp/research/2026-11-10-sad-architecture-content/03-building-blocks
derived_from: research/2026-11-10-sad-architecture-content/00-plan.md, card 3; research/2026-10-03-how-a-solution-design-is-built.md; web sources below
---

# TOGAF 10 defines building blocks in two kinds, and interfaces are part of each block's specification, not items of their own

## In short

TOGAF 10 calls a building block a package of functionality made to
meet a business need. It has a boundary and can work with other
blocks, and its interfaces should be published and stay fairly
stable. An Architecture Building Block (ABB) records a requirement
without naming a product and guides the Solution Building Blocks
(SBBs) that build it. An SBB names the products and components that
implement it, and is aware of products and vendors. Both kinds have a
list of minimum specification content. Both lists include interfaces:
for an ABB the set chosen and supplied, for an SBB the set
implemented. The SBB list also includes the names of the interfaces
it uses on the SBBs it depends on. In TOGAF, then, an interface is
part of the block's specification. It is not an element with a
specification of its own.

The disconfirming query split. Interfaces are named in the block's
specification, as expected. They are not an entity type of TOGAF
10's Enterprise Metamodel: its entity table has no Interface.
Interfaces show up only as a relationship name ("provides governed
interface to access") and as an attribute ("interoperability
characteristics").

How sure this is: medium. The 10th Edition at its publisher is behind
a login and was not read. The 10th Edition content was read in an
unofficial Vietnamese copy, through a fetch tool that summarised it
and would not quote. The minimum-content wording in English comes
from a training provider's page that carries the older TOGAF 9 text.
The two agree item for item. For the principal, the unexpected point
is this: the standard is a free evaluation download after
registration, so a reading at source is within reach.

## Question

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

Baseline to beat: the 2026-10-03 note took TOGAF from secondary pages
only, because the standard sat behind a login. It recorded that an ABB
describes a required capability and shapes the SBBs, and that an SBB
specification holds functionality and attributes, interfaces,
dependencies on other SBBs, performance and configuration, design
drivers and constraints, and its relation to the ABBs. It did not give
the ABB's specification content. It did not say where interfaces
stand. It did not cover the metamodel or tie anything to the 10th
Edition.

## Key findings

**F1. A building block in TOGAF 10 is a functional package with a
boundary, and its interfaces are a property of the block.** [single
source, standard text read through an unofficial translated copy,
summarised fetch] The copy of the 10th Edition's Architecture
Content, section 5.2, as summarised by the fetch tool, says the
following. A building block is a package of functionality defined
to meet a business need of the enterprise. It usually maps to a
metamodel type, has a boundary that can be recognised, and can work
with other building blocks. Good blocks can be reused and replaced,
can be assembled from other blocks or form part of them, and keep
their specification loosely coupled to their implementation. Section
5.2.1 says that interfaces to a building block should be published
and relatively stable, because most blocks interact with others [3].
The same wording, in English, stands on a TOGAF training provider's
page that appears to carry TOGAF 9-era text: "A building block has
published interfaces to access the functionality" [6]. The search
tool also returned a 10th Edition definition: "a potentially
re-usable component that can be combined with other building blocks
to deliver architectures and solutions". That definition rests only
on a search summary of a page behind a login [1], so it is not used
as a finding.

**F2. An ABB records what is required without naming a product and
guides the SBBs. An SBB names the products and components that
implement it.** [consensus of the copy and two secondary sources;
standard text, not read at source] Copy, 5.2.3.1: ABBs record
architecture requirements (business, data, application, technology)
and guide the development of SBBs. Copy, 5.2.4.1: SBBs say which
products and components implement the functionality, define the
implementation, meet the business requirements and are aware of
products or vendors [3]. The training provider's page agrees. ABBs
"Define what functionality will be implemented" and "Are technology
aware", and are tied to the Architecture Continuum. SBBs "Define what
products and components will implement the functionality" and "Are
product or vendor-aware", and are tied to the Solutions Continuum
[6]. A vendor's TOGAF 10 page agrees in substance: "The ABB defines
what the enterprise needs." [8].

**F3. The minimum specification content of an ABB has five items,
and interfaces are one of them.** [single source for the 10th
Edition, summarised; English wording from a secondary page of TOGAF 9
text] Copy, 5.2.3.2, as paraphrased by the fetch tool: functionality
and attributes; interfaces, as a chosen and supplied set;
interoperability and relationships with other building blocks;
dependent building blocks; mappings to business or organisational
entities and policies [3]. The English wording of the interface item
on the secondary page: "Interfaces: chosen set, supplied (APIs, data
formats, protocols, hardware interfaces, standards)" [6].

**F4. The minimum specification content of an SBB has eight items:
the interfaces it implements, and the names of the interfaces it
uses on the SBBs it depends on.** [single source for the 10th
Edition, summarised; English wording from a secondary page of TOGAF 9
text] Copy, 5.2.4.2, as paraphrased: specific functionality and
attributes; interfaces, as the implemented set; the required SBBs
(the secondary page: "Required SBBs used with required functionality
and names of the interfaces used" [6]); mappings to IT topology and
operational policies; attributes shared across environments, such as
security, manageability, localisability and scalability; performance
and configurability; design drivers and constraints, including the
physical architecture; the relationship between SBBs and ABBs [3].
The secondary page gives the interface item as "Interfaces; the
implemented set" [6]. This agrees with the 2026-10-03 note's list and
completes it.

**F5. Interfaces are not an entity type of TOGAF 10's Enterprise
Metamodel.** [single source, standard text read through an unofficial
translated copy, summarised fetch] The copy's section 2, "TOGAF
Content Framework and Enterprise Metamodel", lists 36 entity types in
Table 2-1. Among them are Logical and Physical Application, Data and
Technology Components, Application Service, Technology Service and
Contract. None is an Interface. As summarised, an interface appears
only in two places:
- the relationship from Business Service to Function, "Provides
  governed interface to access" (Table 2-3);
- the attribute "interoperability characteristics" (Table 2-2).

The term "building block" does not appear in that chapter. Logical
components are realised by physical ones ("Is realized by"), which
parallels ABB and SBB. That parallel is the fetch tool's observation
and an inference, not a statement of the standard [4]. The vendor's
TOGAF 10 page does not cover the metamodel [8].

**F6. TOGAF gives no template of its own for an interface.** [this
note's synthesis from F3 to F5] None of the pages read gives
specification content for an interface. An interface is a line inside
a block's specification, either as a supplied, chosen or implemented
set or as a named dependency on another block.

## Unexpected

The card assumes the standard is unreachable at its publisher. [7]
says the 10th Edition, with Technical Corrigendum 1 applied in May
2025 (document C220, published 19 May 2025), is available to
non-members as an evaluation copy, downloaded after registration. The
principal could read sections 5.2.1 to 5.2.4.2 of Architecture
Content and section 2 at source. That would settle F1 to F5, which
here rest on a copy.

The same publisher's page states license terms that forbid use "for
the purposes of training or developing large language models" [7].
That is a lead on what the forge may do with the standard's text in
its sources, for the principal to judge. This note draws no
conclusion from it.

The 10th Edition names its metamodel the "Enterprise Metamodel"
[4][2]. The card's word "content metamodel" is the 9.x name.

## Not found

- The TOGAF 10 text at its publisher. Every page of
  pubs.opengroup.org tried, for the 10th Edition, 9.2, 9.1 and 9.0,
  redirected to The Open Group's login. The older public path on
  opengroup.org returned 404, and the web archive was not reachable
  by the tool.
- An English copy of the 10th Edition's lists. The ABB and SBB
  minimum content in English was found only on a secondary page
  carrying what seems to be TOGAF 9 wording [6].
- Any specification content for an interface as an item of its own,
  in any source read.
- Verbatim quotes from the 10th Edition copy. The fetch tool
  paraphrased and refused to quote at length, so F1 and F3 to F5 rest
  on its summary.

## Options

1. **Take TOGAF's shape: interfaces inside the block.** Each building
   block lists the interfaces it supplies and the ones it uses on
   others, in the ABB and SBB form. This matches the standard and
   needs no invention. The cost is that an interface between two
   blocks is described twice, or by one side only, and has no address
   of its own to cite.
2. **Give interfaces items of their own.** The forge would find their
   shape, since TOGAF gives none (F6). Each interface could be cited,
   and both blocks would point to it. The cost is a convention TOGAF
   does not have.
3. **A hybrid.** The block lists its interfaces by name, as TOGAF
   does (F4: "names of the interfaces used"), and each name points to
   an interface item that carries the specification. This keeps
   TOGAF's lists and adds one level.

## Relevance to this project

This is the agent's own inference. TOGAF answers half of what the
brief needs. It gives the shape of a building block: the minimum
content lists in F3 and F4, and the split between a block that names
no product and one that does, which a SAD could reuse. It gives no
shape for an interface as an element. If the SAD treats interfaces as
an element of their own, the forge has to find that shape itself,
whichever of options 2 or 3 it picks. Option 1 would mean the SAD
departs from the brief's premise of two kinds of element. Whichever
way it goes, the claim rests on a copy until the principal reads the
evaluation copy at source [7].

Consult when: the brief or definition of the SAD sets the shape of a
building block or of an interface; someone claims TOGAF prescribes an
interface specification; the forge decides whether ABB and SBB, or
logical and physical, should be two levels of a solution design.

## Sources

1. TOGAF definition, The TOGAF Standard 10th Edition, Introduction,
   chapter 4 (Definitions), The Open Group, undated;
   https://pubs.opengroup.org/togaf-standard/introduction/chap04.html;
   primary; not opened: redirected to a login. Its content is known
   only from a search summary and is not cited for content.
2. The TOGAF Standard 10th Edition, Architecture Content, index, The
   Open Group, undated;
   https://pubs.opengroup.org/togaf-standard/architecture-content/index.html;
   primary; not opened: redirected to a login. Cited only for the fact
   that access is behind a login.
3. Building Blocks (a Vietnamese translation of TOGAF 10th Edition
   Architecture Content, section 5), togaf10th.pages.dev, credited to
   "Dangth" (GitHub dangth/TOGAF-DOCS), © 2025 (footer);
   https://togaf10th.pages.dev/architecture-content/building-blocks/;
   tertiary in form: an unofficial copy and translation of a primary
   text; read through a summarised fetch that paraphrased sections
   5.2, 5.2.1, 5.2.3.1–5.2.3.2 and 5.2.4.1–5.2.4.2 and declined to
   quote; a copy of The Open Group's text, used because the original
   was unreachable.
4. TOGAF Content Framework and Enterprise Metamodel (a Vietnamese
   translation of TOGAF 10th Edition Architecture Content, section 2),
   togaf10th.pages.dev, © 2025 (footer);
   https://togaf10th.pages.dev/architecture-content/enterprise-metamodel/;
   tertiary in form, a copy as [3]; summarised fetch of sections
   2.2–2.6 and Tables 2-1 to 2-3; a copy of The Open Group's text.
5. togaf10th.pages.dev, About, © 2025 (footer);
   https://togaf10th.pages.dev/about; tertiary; summarised fetch, read
   in full for who publishes the copy; the copy's own page.
6. TOGAF Framework: What Is a Building Block in TOGAF?, Good
   e-Learning (Omniplex (Group) Ltd), 2022-11-25 (byline);
   https://goodelearning.com/togaf-framework-what-is-a-building-block-in-togaf/;
   secondary (a TOGAF training provider quoting the standard,
   apparently TOGAF 9-era); summarised fetch, read in full for the
   definition, the ABB and SBB characteristics and the minimum
   specification content; a reproduction of The Open Group's wording.
7. The TOGAF Standard, 10th Edition (C220), The Open Group
   Publications, published 2025-05-19 with Technical Corrigendum 1
   (product page); https://publications.opengroup.org/c220; primary
   (the publisher's own product page); summarised fetch, read in full
   for edition, access and license.
8. TOGAF 10 Deliverables, Artifacts, and Building Blocks: What
   Architects Need to Know, Visual Paradigm, 2026-09-03 (byline);
   https://togaf.visual-paradigm.com/?p=1587; secondary (a vendor's
   hub on a standard its tool supports); summarised fetch, read in
   full; original write-up, cites no section numbers.

## Opened and not used

- The TOGAF Standard, The Open Group, https://www.opengroup.org/togaf:
  off the question beyond the Fundamental Content / Series Guides
  split, which [7] covers better.
- TOGAF 10 root, https://pubs.opengroup.org/togaf-standard/: redirected
  to a login.
- TOGAF 9.2 Building Blocks,
  https://pubs.opengroup.org/architecture/togaf92-doc/arch/chap33.html:
  redirected to a login.
- TOGAF 9.1 Building Blocks,
  https://pubs.opengroup.org/architecture/togaf91-doc/arch/chap37.html:
  redirected to a login.
- TOGAF 9.0 Building Blocks (EPF), pubs.opengroup.org: redirected to a
  login.
- TOGAF 7 Introduction to Building Blocks,
  https://www.opengroup.org/public/arch/p4/bbs/bbs_intro.htm: 404.
- NATO NISP volume 1, section 2.4,
  https://nhqc3s.hq.nato.int/apps/architecture/nisp/volume1/ch02s04.html:
  404.
- Web archive snapshot of the 10th Edition Architecture Content: the
  tool cannot reach web.archive.org.

## Search record

Queries, in order:
1. TOGAF 10 building blocks, ABB and SBB, specification and
   interfaces on pubs.opengroup.org.
2. "togaf-standard" "Architecture Building Block", limited to
   opengroup.org.
3. TOGAF 10th Edition free download, Fundamental Content, metamodel
   interface entity.
4. The exact phrases "Interfaces: chosen set" / "Interfaces:
   implemented".

Pages opened: 16 fetch attempts, 7 of them readable ([3], [4], [5],
[6], [7], [8] and opengroup.org/togaf). The other 9 hit a login
redirect (6), a 404 (2) or a refusal by the tool (1).

Disconfirming query: interfaces are named in the specification of
both kinds of block ([3], [6]), as expected. They are not an entity
of the 10th Edition's metamodel; in [4] they appear only as a
relationship name and an attribute. That half of the expectation
failed.

Why the run ended: the opening budget. The stop rule's "read at
source" was not met, because the 10th Edition at its publisher is
behind a login. The definition and specification content of both
kinds were read in a copy and a secondary page instead.
