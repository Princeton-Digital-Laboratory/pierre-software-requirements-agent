# Domain config · «organisation»

Where things live. Pierre reads this to find his practice, his templates and his two improvement ledgers.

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
