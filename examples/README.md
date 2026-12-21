# Examples

**Examples** show a skill, strategy or template used from start to finish,
so readers can see what good output looks like.

## Layout

`examples/<area>/<example-name>.md`

Areas: `market-data`, `technical-analysis`, `quantitative-analysis`,
`strategy-research`, `backtesting`, `statistical-validation`, `company-research`,
`macro-analysis`, `news-and-sentiment`, `portfolio-analysis`,
`research-coordination`, `paper-trading`.

## Rules

Every example starts with a label block:

```markdown
| Field | Value |
|---|---|
| Demonstrates | <skill, strategy or template> |
| Data | Synthetic / Real (source, licence, retrieval date) |
| Assumptions | <key assumptions> |
| Date written | YYYY-MM-DD |
```

- Prefer **synthetic** data. Name it as synthetic in the file name or title
  and never present it as a real market.
- Use real data only with a named source and a licence that allows
  redistribution.
- Show the calculations, or say which figures were computed and how, so a
  reader can reproduce them.
- An example demonstrates a method. It is not evidence that a strategy works.

Start from [authoring/example-template.md](../authoring/example-template.md).
