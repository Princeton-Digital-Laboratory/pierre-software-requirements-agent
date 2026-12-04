# FSD · content model

What a Functional Specification Document must contain to be complete. Sections and order are those of 0.2.0, plus one addition: every UI page carries its own data dictionary (Decision 17 of the design record, CR-07). The organisation's template renders this model.

An FSD states how the system fulfils the business requirements, from the user's point of view. It contains no technical design. It specifies only net-new behaviour: anything inherited from a component library, an upstream feature or the existing product is not specified again.

Optional sections are included when their inclusion question is answered yes, and omitted at the author's judgement otherwise. An omitted section takes its diagram with it.

## Conformance contract

No skill in 1.0.0 reads an FSD back, so no contract is required. A skill that starts reading FSDs back needs one written here first, before it is built.

## Introduction

**Required.** One paragraph: what the feature does, the area or module it belongs to, and which BRD use cases it implements. Links the BRD, or states "No BRD, elicitation-based".

## 1. Context

**Required.**

- **1.1 Document purpose.** Fixed statement: how the business requirements in the BRD are fulfilled; technical implementation belongs to technical design.
- **1.2 Scope.** The use cases in scope, named from the BRD or defined here when there is no BRD. The ticket. What is out of scope wherever there is room for doubt. Covers exactly what the ticket scopes.
- **1.3 Assumptions.** Assumptions made in analysis; open questions flagged.
- **1.4 Dependencies.** Upstream tickets or FSDs, and the behaviour inherited from them.

## 2. Stakeholders

**Required.** Carried from the BRD. Feature-level role distinctions only where permissions differ. With no BRD, elicited.

## 3. Scope definition

**Required.**

- **Diagram:** use case diagram distinguishing use cases covered here from those deferred. Drawn after sections 5 and 6, so it stays consistent with them.

## 4. Data model

**Optional.** Include when the feature introduces or changes entities, attributes or relationships.

- **Diagram:** entity-relationship diagram, only the entities this FSD introduces or changes, cardinality on every relationship.
- **Data dictionary:** Field, Type, Description, Constraints, Mandatory. One row per new or changed attribute, named with the glossary's term.

## 5. Workflows

**Optional.** Include when the feature involves a multi-step process, an approval chain, state transitions or an integration.

- **Diagram:** BPMN process diagram, one per workflow.

## 6. State machine

**Optional.** Include when the BRD defines a state machine for the subject, the feature adds states or transitions, or elicitation reveals a lifecycle.

- **Diagram:** state diagram, carried from the BRD and extended only where this FSD adds behaviour.

## 7. Interface specification

**Required.** One numbered subsection per UI page or API endpoint. No top-level section per interface.

**UI page, three parts in this order:**

1. **Wireframe** (diagram), labelled with page name, navigation path, roles with access and mode (read-only, edit, create).
2. **Control-Action-Response table:** Control, Type, Action, Response. The Action column names the UI event (On load, On click, On input, On blur, On change, On check, On uncheck, On submit, On select, On focus, On keypress, On scroll, On hover), never the user's intent. Several rows for a control with several event states. The On load row states what is pre-populated. Every control in the wireframe has at least one row.
3. **Data dictionary:** Field, Type, Description, Constraints, Mandatory. One row per field the page shows or captures, named with the glossary's term. A field defined in section 4 carries the same name, type and constraints here.

**API endpoint:** description, request table, example request, example response, error responses.

**Complete when** every UI page has all three parts and every control and field in its wireframe appears in its table and its data dictionary.

## 8. Functional requirements

**Required.** Numbered list, one per line, no tables or bullets inside an item: `FR<n> - As a <actor>, I must|can <action> on the <page or endpoint>.` Net-new behaviour only; writing rules applied without exception.

## 9. Acceptance criteria

**Required.** Numbered list, one per line: `AC<n> - Given <context>, when <action>, then <outcome>.` Each independently verifiable. Together they cover the happy path, validation errors, edge cases and permission boundaries. Every functional requirement has at least one.

## 10. Non-functional requirements

**Required.** Carried from the BRD, plus any the feature adds, each with its source.

## 11. Out of scope

**Required.** Behaviours, edge cases and related features considered and excluded.

## 12. Related documents

**Required.** The BRD first, then tickets, dependent FSDs, the component library reference and standards referenced.
