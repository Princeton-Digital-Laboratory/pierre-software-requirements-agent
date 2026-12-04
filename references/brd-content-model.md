# BRD · content model

What a Business Requirements Document must contain to be complete. Sections and order are those of 0.2.0. The organisation's template renders this model; any template that keeps the sections below, in this order, under these labels, is substitutable without retuning `brd` or `fsd`.

A BRD states what the business needs. It contains no wireframes, configuration design, Control-Action-Response tables, functional requirements or technical design. That boundary is absolute.

Optional sections are included when their inclusion question is answered yes, and omitted at the author's judgement otherwise. An omitted section takes its diagram with it.

## Conformance contract

`fsd` reads a BRD back. Every BRD carries these elements, labelled consistently, whatever the template looks like (Decision 5 of the design record):

1. Scope of the solution
2. Stakeholders, with the actor hierarchy diagram
3. Use cases, with the use case diagram
4. Business process, with its diagram, when the section is present
5. State machine, with its diagram, when the section is present
6. Non-functional requirements

A BRD missing a required element, or a present optional element without its diagram, does not conform; `fsd` says so before drafting against it.

## Section inclusion

| Question | If yes, include |
|---|---|
| Do workflows cross several stakeholders, involve approval chains, or include an external system? | 4. Business process |
| Does the subject govern a business object with a defined lifecycle? | 5. State machine |
| Does the subject exchange data with external parties or systems? | 6. Document and data exchange |

## Preamble

**Required.** One paragraph placing the subject in the application's functional architecture: the module or area it belongs to, and any regulatory or jurisdictional context. Links the architecture reference where one exists.

**Complete when** a reader who knows the application can say where this subject sits.

## 1. Context

**Required.**

- **1.1 Document purpose.** Fixed statement: the document establishes the business needs; it does not cover functional specifications or technical design.
- **1.2 Scope of the solution.** *Conformance element 1.* What is in scope and what is explicitly out. The primary interfaces to adjacent areas. Where a regulation applies: the regulation, the governing body and the parties in scope.

**Complete when** every adjacent area named is marked in or out.

## 2. Stakeholders

**Required.** *Conformance element 2.*

- **Diagram:** actor hierarchy, with only the actors this BRD needs.
- One subsection per stakeholder: definition and responsibilities scoped to this BRD, no generic boilerplate. Actors come from the project's `stakeholders.md`; a subject-specific role is added only where needed.

**Complete when** every actor named in section 3 appears here, at the level of specificity the subject needs.

## 3. Use cases

**Required.** *Conformance element 3.*

- **Diagram:** use case diagram; one per major stakeholder group where a single diagram would be illegible.
- Use cases as user stories, in the vocabulary of the writing rules: "As a *actor*, I must *action*." (mandatory), "I can" (optional), "I must NOT" (explicit exclusion).
- Sub-sections where a group has several use cases. Extends and includes relationships in prose. The ticket linked under each use case where known.

**Complete when** every use case names an actor from section 2 and follows the writing rules.

## 4. Business process

**Optional** (inclusion question above). *Conformance element 4 when present.*

- **Diagram:** BPMN process diagram, one per process.
- One subsection per process: a numbered narrative referencing the diagram, with decision points, exception paths and steps that are out of scope.

**Complete when** every decision point in the diagram appears in the narrative.

## 5. State machine

**Optional** (inclusion question above). *Conformance element 5 when present.*

- **Diagram:** state diagram.
- One subsection per state: entry condition; mapping to any external lifecycle standard, or an explicit "none"; classification (transitory, active, terminal); outgoing transitions. Domain-specific transitory states are named as such.

**Complete when** every state in the diagram has its subsection and every transition its trigger.

## 6. Document and data exchange

**Optional** (inclusion question above).

Each exchange with an external party or system: format, direction and triggering event.

## 7. Non-functional requirements

**Required.** *Conformance element 6.*

Numbered `NFR<n>`. Each references the standard, design principle or architectural constraint it comes from, linked where possible.

**Complete when** every NFR names its source.

## 8. Related documents

**Required.** Functional architecture, related BRDs and FSDs; tickets and epics; external standards referenced.
