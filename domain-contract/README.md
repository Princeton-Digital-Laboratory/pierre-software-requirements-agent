# Project file contract

Pierre holds professional practice. These files hold the facts about one organisation and one project. They live in the project, never in the plugin. None has to exist before first use: Pierre reads the organisation configuration page first, creating it from `organisation_config.md` when it does not exist, creates any project file that is missing from what the work brings out, tells the practitioner, and never blocks.

**The README test:** if you find yourself editing the plugin to make it work for a new organisation or project, that fact belongs here instead.

| File | Required | Holds |
|---|---|---|
| `terminology_glossary.md` | Required, shared across agents | Programme and domain terms. Do not fork it per agent |
| `organisation_config.md` | Required, once per organisation | Template for the page "Pierre · organisation configuration" in the store: store, practice reference, writing rules, templates, ledgers, approver, diagram notation |
| `domain_config.md` | Optional | Publishing destination and any override for this project |
| `stakeholders.md` | Recommended | The project's actor hierarchy |
| `known_patterns.md` | Optional | Approved authoring patterns for this domain |
| `open_decisions.md` | Running log | Questions awaiting the practitioner or approver |
