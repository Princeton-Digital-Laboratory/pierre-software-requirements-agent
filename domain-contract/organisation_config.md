# Pierre · organisation configuration

A template for one page in the organisation's store, titled "Pierre · organisation configuration", beside the other agents' configuration pages. Set once for the organisation and read by Pierre before anything else, in every project. A project's `domain_config.md` holds only project values and overrides. Pierre creates the page from this template on first use and fills it in by asking.

## External storage

```yaml
external_storage: «confluence | git | sharepoint | drive | none»
space: «»
```

## Practice

```yaml
practice_reference:   { address: "«»", version: "«»" }
writing_rules:        { address: "«»" }   # absent: the packaged fallback is used
terminology_glossary: { address: "«»" }
```

## Templates

```yaml
templates:
  brd: { address: "«»", version: "«»" }
  fsd: { address: "«»", version: "«»" }
```

## Improvement ledgers and approver

```yaml
ledgers:
  pending:  "«»"
  approved: "«»"
approver: "«»"
```

Without these rows the agent cannot improve. Fill them before first use.

## Overrides

```yaml
publishing_destination: "«»"   # absent: the document is delivered in the session
diagram_notation: drawio        # default
```
