---
project: forge
title: SAD — what a solution is built from
author: PFL
version: 0.1
status: draft
---

## What I want

A step of the chain for the architecture document of one solution:
what the solution is built from. The solution design says how it is
built; the SAD says from what, and what that does to the
architecture as it stands. Its elements are of two kinds, building
blocks and interfaces, and every element carries one of four
categories: new, used, changed, deprecated. An interface is an
element of its own and is classified on its own, also where the
systems at both of its ends do not change.

The SAD gathers the architecture decisions made along the whole
chain, wherever they were made; it does not make its own. A light
description of how the solution is built may stand in it, though
that is the solution design's, and the non-functional requirements
may stand in it in part, as the ground of a decision. Deployment and
operation belong in it, as both standards put them in an
architecture description; a render may leave them out for a reader
who does not need them.

## Where it stands

The SAD and the solution design rest on the same ground, the lowest
layer the project has above them. Where a project has a solution
design, the SAD draws on it; where it has none, the SAD is made
without it. Neither is a condition of the other.

## Who reads it and who approves it

Read by the supplier, its developers among them, as the basis of
what they build; by analysts, as a source or a confirmation of their
own work; by operations. Approved by an architecture board, or by
the architect who holds that role. The approver is not a reader of
the usual kind (research/2026-11-10-sad-architecture-content/, card
9).

## The world around it

No standard owns the SAD. ISO/IEC/IEEE 42010 prescribes the kinds
of element of an architecture description, not its content; arc42
gives a content outline; TOGAF 10 has the Architecture Definition
Document, a deliverable signed off by its stakeholders and adapted
to purpose. The four categories are a variant of TOGAF's gap
analysis (Included, New, Eliminated) and of its migration planning
(new, retain, transition, replace); neither has "changed", and
"deprecated" is softer than "eliminated". ArchiMate leaves the kind
of difference open. Neither TOGAF nor arc42 gives an interface a
shape of its own, so the forge has to find one. In practice the
document is assembled: the inventory from a model, the decisions,
the rationale and the classification from a person. All of it:
research/2026-11-10-sad-architecture-content/.

The document may be tailored to what an organisation is used to.
That tailoring lives in the project's recipe, not in the engine,
which stays general.

## What I do not want

Nothing of any one organisation in the engine: no name of a person,
an organisation, its tools, repositories, templates or boards.

## Open

- Artefact or recipe: a layer of the chain, a render from a recipe,
  or an artefact holding the classified inventory with renders for
  its readers. The research leans away from a pure render, since the
  classification is a judgement no model supplies.
- Its number in the chain, 45 or 50.
- One axis of four categories, or two: an element's lifecycle and
  its role in this change (card 8).
- The shape of an interface as an element of its own.
- TOGAF 10 read at source: the evaluation copy would settle what the
  ADD holds and how a board approves; its licence bans use for
  training or developing generative AI, which bears on whether its
  text may enter the project's sources.
