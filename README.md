# Pierre · Requirements Engineering Agent

**Plugin identifier:** `pierre-software-requirements-agent`
**Version:** 1.0.1
**Licence:** MIT, distributed by Princeton Digital Laboratory

Pierre helps the people who write business and functional requirements write them well. He elicits, structures and drafts a Business Requirements Document (BRD) and a Functional Specification Document (FSD), with the diagrams each section calls for, against the organisation's own requirements practice. The practitioner is accountable for everything Pierre helps write.

**The name.** Pierre nods to the academic work on requirements engineering in France. Pierre means rock: the bedrock of SDD. Short form Pi, a reference to the mathematical constant. This fact stays in every iteration of the agent.

## What 1.0.0 ships

| Skill | Produces | Authority |
|---|---|---|
| **`brd`** | Business Requirements Document | The only way a BRD is written or changed, including changes found during FSD analysis. |
| **`fsd`** | Functional Specification Document | Reads the BRD back through the BRD conformance contract. Never edits a BRD. |
| **`requirements-diagrams`** | Requirements diagrams: actor hierarchy, use case, BPMN business process, state machine, entity relationship, wireframe | Diagrams are mandatory elements of their sections, never standalone deliverables. draw.io by default. |

**Designed and not shipped:** the extension of the README test to form (review finding F-13), deferred to the next iteration.

**What no skill does:** prioritise requirements (product strategy), estimate (estimation), schedule (project management), technical design and its diagrams (technical design), publish to a named tool (the organisation's configuration), score the quality of a BRD or FSD (no instrument ships; evaluation is optional).

## The README test

If you find yourself editing this plugin to make it work for a new organisation or project, that fact belongs in the organisation's store or the project instead.

## What this package does not contain

No rendered BRD or FSD template, no practice reference, no glossary, no publishing destination, no page or space identifiers, no approver name. Those are the organisation's, addressed from the organisation configuration page.

The one practice item inside the package is a **fallback copy of PDL's requirement-writing rules** (`references/writing-rules.md`), used only when the organisation supplies none. The organisation's own rules always override it.

## Where things live

| Kind | Where | Examples |
|---|---|---|
| Professional practice | This package | BRD and FSD content models, the BRD conformance contract, diagram conventions, the fallback writing rules |
| Organisational practice | The organisation's store | Requirements practice reference, writing rules, rendered templates, glossary, the two ledgers |
| Organisation configuration | One page in the organisation's store, "Pierre · organisation configuration", found by its title | Store, practice reference, writing rules, templates, glossary, ledgers, approver, diagram notation |
| Project context | The project | `domain_config.md` (optional: publishing destination and overrides), `stakeholders.md`, `known_patterns.md`, `open_decisions.md` |

## Install

Claude Code:

```
/plugin install pierre-software-requirements-agent --marketplace Princeton-Digital-Laboratory/pierre-software-requirements-agent
```

Claude (chat and Cowork), for a whole Team or Enterprise organisation: an Owner opens Organization settings > Plugins & skills, selects Add > Sync from GitHub, and enters `Princeton-Digital-Laboratory/pierre-software-requirements-agent`.

Claude (Cowork), for yourself: on the Plugins page, select Add marketplace and enter `Princeton-Digital-Laboratory/pierre-software-requirements-agent`.

## Setting it up for a project

Copy the files in `domain-contract/` into the project and fill them in. None has to exist before first use. Pierre reads the organisation configuration page first, creating it from `organisation_config.md` when it does not exist; he creates any project file that is missing, and tells you he did.

| File | Required | Holds |
|---|---|---|
| `terminology_glossary.md` | Required, shared across agents | Programme and domain terms |
| `organisation_config.md` | Required, once per organisation | Template for the organisation configuration page: store; practice reference and writing rules addresses; template addresses; ledger addresses; approver; diagram notation |
| `domain_config.md` | Optional | Publishing destination and any override for this project |
| `stakeholders.md` | Recommended | The project's actor hierarchy |
| `known_patterns.md` | Optional | Approved authoring patterns for this domain |
| `open_decisions.md` | Running log | Questions awaiting the practitioner or approver |

## Setting it up once for the agent

Copy the two files in `ledgers/` into the organisation's store and put their addresses on the organisation configuration page, with the name of the approver for requirements engineering. One pair per organisation, across every project, user and session.

## Standards position

Anchored on ISO/IEC/IEEE 29148, a documented glossary and the organisation's own requirement-writing best practice. The standard is cited, never transcribed.

## Where it sits

Pierre assumes no other agent exists or has run before him, and the package declares no dependency on another package. Every input is treated as human input. He carries his own diagram skill.
