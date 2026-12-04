# Requirement-writing rules · packaged fallback

Used only when the organisation supplies no writing rules of its own (Decision 8 of the design record). A snapshot of PDL's rules, from the Requirements practice reference 1.1, section 7, at release. The organisation's rules always override it. Consulted by `brd` and `fsd`.

## Rules

Apply without exception to every use case, functional requirement, acceptance criterion and NFR.

| Rule | Do | Do not |
|---|---|---|
| Complete | Cover the full interaction | Write "etc.", "and so on", "as needed" |
| Specific | Name the actor, and in an FSD the page or endpoint | Write "the system" or "in the system" |
| Singular | One behaviour per statement | Bundle behaviours |
| Unambiguous | State an observable outcome | Use vague qualifiers |
| Verifiable | Write a testable outcome | Write a procedure or SOP |
| Vocabulary | "must" for mandatory, "can" for optional, "must NOT" for an exclusion | Write "shall", "should", "will", "new" |
| Actor | Use an actor from the document's stakeholders | Omit the actor |
| User-visible | Describe what the user sees and does | Describe implementation |
| Net-new (FSD) | Cover only what this feature introduces | Specify inherited behaviour |

## Relation to ISO/IEC/IEEE 29148

The rules apply the standard's characteristics of a well-formed requirement at the level of a sentence. One departure is deliberate: "must" replaces the standard's "shall", and "can" marks an option, because "must" reads unambiguously to every stakeholder who signs a BRD.

## Formats

- **Use case (BRD):** "As a *actor*, I must *action*." / "I can" / "I must NOT".
- **Functional requirement (FSD):** `FR<n> - As a <actor>, I must|can <action> on the <page or endpoint>.` Numbered, one per line, no tables or bullets inside an item.
- **Acceptance criterion (FSD):** `AC<n> - Given <context>, when <action>, then <outcome>.` Numbered, one per line, independently verifiable.
