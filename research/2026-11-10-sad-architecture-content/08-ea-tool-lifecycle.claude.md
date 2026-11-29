---
date: 2026-11-10
project: forge
topic: lifecycle states of elements in EA tools
status: immutable
engine: claude
model: claude-opus-5-5
usage: —
run: tmp/research/2026-11-10-sad-architecture-content/08-ea-tool-lifecycle
derived_from: research/2026-11-10-sad-architecture-content/00-plan.md, card 8; no attached notes; web sources [1] to [6] below
---

# EA tools classify elements by life phase and by disposition; the role in one change is a separate, thinner mechanism

## In short

The three vendors whose documentation could be opened (Ardoq,
ServiceNow, SAP LeanIX) all give an element a lifecycle phase over
its whole life. Ardoq uses Implementing, Live, Phasing Out, Retired
[1]. ServiceNow uses stage and status pairs from Ideation through
Design/Build and Operational to End of Life [5]. SAP LeanIX keeps a
fact sheet lifecycle and, since 2025, a separate vendor lifecycle
[3]. ServiceNow also records a planned disposition per application,
"invest, sustain, migrate, or retire" [4]. That is a variant of
TIME, not TIME itself. No Gartner page on TIME was reached, so the
model's origin is not verified here. Of the four categories,
new, used and deprecated map fairly well onto lifecycle phases.
"Changed" has no lifecycle counterpart in any source opened, which
is my inference. The disconfirming query was not settled from opened
pages. Ardoq offers "differential analysis" of a scenario against
mainline but documents no added/removed/changed labels [6].
SAP LeanIX's per-transformation "impacts" (Introduction,
Discontinuation, Decommissioning) appeared only in search snippets,
because its documentation pages redirect to a portal that could not
be read. Confidence is moderate. Every reading went through a
summarising fetch, and several primaries (Sparx, Alfabet, ArchiMate,
SAP Help) refused the fetch.

## Question

**Card 8: lifecycle states of elements in EA tools.**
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
- **Known items:** none named.
- **Disconfirming query:** EA tools classify elements over their
  life but not by their role in one change; expected: some tools
  carry an impact or change state per project.
- **Stop rule:** at least three vendors' documentation read at
  source; about ten to fifteen pages opened.

Baseline to beat: the common belief that "new / used / changed /
deprecated" is a standard EA-tool vocabulary that a repository
supplies directly, and that TIME is a lifecycle scheme. The note has
to show what the tools actually carry and where the four categories
fit or do not.

## Key findings

**F1. Every vendor opened gives an element a lifecycle phase over
its whole life. The phase names differ by vendor.**
[consensus across three vendors; vendor documentation; summarised
fetch]
Ardoq's Lifecycle Phase list field runs in time order Implementing,
Live, Phasing Out, Retired. Date-range fields cover Evaluation,
Development, Live and a sub-phase Mainstream, described as "a
sub-phase of Live and relates to the period for which the component
is in a 'steady-state'" [1]. The field "can be applied to anything
which you would like to create roadmaps and manage lifecycles" [1],
so it is not limited to applications.

ServiceNow defines stage/status pairs for intangible/logical
entities. Ideation (Under Evaluation, Pilot), Purchase, Inventory,
Design (Chartered, Design, Build), Deploy (Test), Operational (In
Use, End of Support, Pending Retirement), End of Operation (On
Hold), End of Life (Retired, Obsolete) [5]. Pending Retirement
reads: "scheduled for decommissioning but remains operational until
a replacement is implemented" [5]. The values carry Yokohama release
definitions dated 2025-05-07. The Brazil-release page of standard
values (2026-09-10) defers the list to a "CSDM life-cycle terms"
topic and does not repeat it [2].

SAP LeanIX: the official announcement opened [3] confirms that a
fact sheet lifecycle exists and is separate from a vendor lifecycle.
It also renames the vendor phases: "Active (Vendor) -> Active", "End
of Life (Vendor) -> End of (Standard) Support". The fact sheet
phases themselves (Plan, Phase in, Active, Phase out, End of life)
were seen only in search snippets of a community post and
third-party pages. They are not confirmed from an opened LeanIX
documentation page.

**F2. Tools separate two lifecycles: the organisation's own use of
an element and the supplier's support of it.**
[single source for the explicit split; vendor announcement;
summarised fetch]
SAP LeanIX states that its change affects "the vendor lifecycle, not
the lifecycle of the fact sheet itself" [3]. ServiceNow's status
"End of Support" (vendor or internal IT no longer support it) sits
inside its Operational stage [5], which is the same distinction
within one scheme. This matters for "deprecated", which can mean
either one.

**F3. TIME-like dispositions are a separate attribute from the
lifecycle phase in at least one tool. The wording varies from
Gartner's.**
[single source; vendor documentation; summarised fetch]
ServiceNow's Application Rationalization page offers "invest,
sustain, migrate, or retire" as the choices for each application,
set as its "planned disposition" [4]. That is not tolerate/eliminate
as TIME words it. The same page filters on lifecycle status
separately: applications "marked as Retired or in End of Life" are
hidden from the views [4]. So disposition (intent about an element)
and lifecycle (its present phase) are two fields. Ardoq's lifecycle
page does not mention TIME [1].

**F4. The originator's statement of TIME was not reached.**
[gap; no primary]
Gartner's own page was not found or opened. The only pages found
were vendor blogs, consultancy slide sellers and a university page,
and the one vendor wiki page tried returned 404. Search snippets
attribute the axes to business value and technical fit. That is
snippet-only and not used here as a finding.

**F5. The per-change mechanism the tools document is a branch or
scenario compared against the current state, or a planned
transformation. Labelled change states were not confirmed from an
opened page.**
[single source opened; vendor documentation; summarised fetch]
Ardoq Scenarios provide "additional support for differential
analysis between your designs and the original 'mainline' data"
[6]. The opened page does not say whether components are marked
added, removed or changed [6]. The disconfirming query therefore did
not confirm the expected per-project impact state from an opened
page. It also did not disconfirm it: see Unexpected for the SAP
LeanIX lead.

**F6. How the four categories map is my inference from F1 to F5,
not a statement of any source.**
[inference of this agent]
- **New** ≈ Ardoq Implementing; ServiceNow Ideation/Design/Deploy
  [1][5].
- **Used** ≈ Live / Operational–In Use [1][5].
- **Deprecated** ≈ Phasing Out / Pending Retirement, or a disposition
  of retire/eliminate [1][4][5]. These are distinct things, a phase
  and an intent.
- **Changed** has no lifecycle phase anywhere opened. It describes an
  element's role in one change, not its life, and would come from a
  scenario diff or transformation impact (F5), not from the
  lifecycle field.

So a repository could plausibly supply new, used and deprecated per
element. "Changed" would need the change-level mechanism.

## Unexpected

SAP LeanIX "impacts" may be exactly the per-change state the card
expected. Search-result snippets (not opened, so not a finding)
attribute to the LeanIX documentation page "Working with impacts" a
mapping such as interface set to active → Introduction, set to phase
out → Discontinuation, set to end of life → Decommissioning. The
snippets also mention predefined transformations ("Decommission
Application", "Introduce New Interface") that move fact sheets
through lifecycle phases. If true, the tool records a change as a
planned lifecycle transition per element, which is a "role in one
change" vocabulary expressed through lifecycle phases. The pages at
docs-eam.leanix.net now redirect to help.sap.com/docs/leanix/ea/,
which returned no readable content to the fetch. Worth a manual read
before the brief relies on it.

The card treats TIME as one of the classifications to match against
the four categories. [4] suggests that, in tools, TIME-like values
are a planned disposition, a decision about an element's future,
rather than a state. That makes TIME an input to "deprecated" at
most, and not a peer of the lifecycle.

## Not found

- Gartner's own statement of TIME: no gartner.com page surfaced. The
  LeanIX wiki page on it returned 404.
- Sparx Systems Enterprise Architect status types (Proposed,
  Approved, Implemented, Mandatory, Validated per snippets): every
  sparxsystems.com page tried returned 403. Not confirmed.
- Software AG/Alfabet application lifecycle documentation: both URLs
  tried returned 404.
- ArchiMate 3.1 specification, chapter 13 (Plateau, Gap): redirected
  to a login. The snippet says a gap is a "statement of difference
  between two plateaus". The spec's own text was not read.
- Bizzdesign: no official documentation on lifecycle attributes
  found, only reviews.
- No opened source names "new / used / changed / deprecated" as a
  set.

## Options

1. **Treat the four categories as the project's own vocabulary,
   mapped to tools by a recipe.** The brief says they derive from
   lifecycle phase plus change role, citing F1 and F6. This keeps
   the forge tool-neutral, at the cost of a mapping table per tool.
2. **Adopt a tool's lifecycle vocabulary verbatim.** This gives
   direct repository supply for new, used and deprecated, but there
   is no common vocabulary across vendors (F1) and it says nothing
   for "changed".
3. **Split into two axes:** lifecycle phase of the element (from the
   repository) and role in this change (added / changed / removed /
   unchanged, from the design itself). This matches how the tools
   separate the lifecycle field from scenarios or transformations
   (F3, F5). It costs a second field.

## Relevance to this project

My recommendation is option 3, framed in the brief as two things.
First, an element's lifecycle, which a repository can supply but
under vendor-specific names. Second, its role in the change at hand,
which belongs to the design document itself. It rests on F1, F3 and
F5 and on my inference in F6 that "changed" has no lifecycle home.
I chose it over option 2 because no common vendor vocabulary exists,
and over option 1 because one flat list of four mixes a state with a
role. This bears on artefact against recipe: the change role is
authored content (artefact), while the lifecycle names could be
rendered per tool (recipe). That last step is my inference. The SAP
LeanIX impacts lead could strengthen it and should be read first.

Consult when: deciding where "new / used / changed / deprecated"
come from in the solution architecture brief; designing a field or
section for element status; mapping the forge's vocabulary to an EA
repository; citing TIME (and noting that its origin is unverified
here).

## Sources

1. "Advanced Lifecycle Management", Ardoq Help Center, Jon Scott,
   2026-07-13 (byline),
   https://help.ardoq.com/en/articles/44045-advanced-lifecycle-management
   — primary (vendor documentation); summarised fetch; original.
2. "CSDM life cycle standard values", ServiceNow documentation,
   release Brazil, updated 2026-09-10 (structured data on page),
   https://www.servicenow.com/docs/r/servicenow-platform/common-service-data-model-csdm/csdm-life-cycle-standard-values.html
   — primary; summarised fetch; original.
3. SAP LeanIX product update announcement on vendor lifecycle phase
   renaming, SAP LeanIX, 2025-07-18 (byline date),
   https://updates.leanix.net/announcements/ann_7RbMRPeZd7Wam
   — primary (vendor release note); summarised fetch; original.
4. "Rationalize business applications" (Application Portfolio
   Management), ServiceNow documentation, release Brazil, updated
   2026-09-10 (structured data),
   https://www.servicenow.com/docs/r/application-portfolio-management/eaw-rationalize-business-applications.html
   — primary; summarised fetch; original.
5. "Life cycle value definitions for intangible/logical entities",
   ServiceNow documentation, release Yokohama, updated 2025-05-07
   (structured data),
   https://www.servicenow.com/docs/r/Ir~NPf1dr8MGFXQE6QlBoQ/WCJlzhgtnjMBDw6fBmXfqQ
   — primary; summarised fetch; original.
6. "Introducing Scenarios: model alternative futures and analyze the
   impact of change", Ardoq Help Center, Kristine Marhilevica,
   2026-01-06 (byline),
   https://help.ardoq.com/en/articles/44014-introducing-scenarios-model-alternative-futures-and-analyze-the-impact-of-change
   — primary; summarised fetch; original.

Every quotation above is as the summarising fetch returned it. It
was not checked against the raw page.

## Opened and not used

- https://documentation.alfabet.com/en/AppMan_CapApp_Life.html —
  404, nothing read.
- https://documentation.alfabet.com/11-3/AppMan_CapApp_Life.html —
  404, nothing read.
- https://sparxsystems.com/enterprise_architect_user_guide/16.0/statustypes.htm
  — 403, nothing read.
- https://sparxsystems.com/enterprise_architect_user_guide/10/modeling_basics/statustypes.html
  — 403, nothing read.
- https://docs-eam.leanix.net/docs/working-with-impacts — redirect
  to help.sap.com.
- https://help.sap.com/docs/leanix/ea/impacts — only the page title
  came back (script-rendered portal).
- https://docs-eas.leanix.net/docs/transformations and
  https://docs-eam.leanix.net/docs/transformations — redirects to
  help.sap.com, not followed further.
- https://pubs.opengroup.org/architecture/archimate31-doc/chap13.html
  — redirect to a login.
- https://www.leanix.net/en/wiki/ea/gartner-time-model — 404.

## Search record

Queries, in order:
1. LeanIX lifecycle phases documentation.
2. Gartner TIME model.
3. Sparx element status and ArchiMate plateau/gap.
4. LeanIX transformations and impacts (the disconfirming query).
5. help.sap.com LeanIX lifecycle phases.
6. ServiceNow APM lifecycle and TIME.
7. Bizzdesign lifecycle status.
8. gartner.com TIME.
9. ServiceNow CSDM lifecycle values.
10. Ardoq scenarios added/removed/changed (disconfirming, second
    vendor).

17 fetch attempts in all; 6 returned content ([1] to [6]).

The disconfirming query found the following. Ardoq documents
scenario-against-mainline differential analysis without labelled
change states [6]. SAP LeanIX transformation "impacts" with
Introduction/Discontinuation/Decommissioning appeared in snippets
only; the documentation was unreadable after its move to SAP Help.
So the expectation is neither confirmed nor refuted from opened
pages.

The run ended on the opening budget. The stop rule's "three vendors
at source" was met narrowly: Ardoq, ServiceNow, and SAP LeanIX
through a release note only, not its documentation.
