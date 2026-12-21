# Skills

A **skill** is a reusable set of instructions that teaches an AI assistant
one research task end to end: what it needs, the steps, the checks and what
it delivers.

## Layout

```text
skills/<category>/<skill-name>/
├── SKILL.md          required
├── references/       optional: detail the skill loads only when needed
├── assets/           optional: small templates or sample files
└── scripts/          optional: helper scripts; the skill must work without them
```

The category folder only groups skills. It is not a skill and has no
`SKILL.md`. To use a skill, copy the `<skill-name>` folder, not the category
folder (see [COMPATIBILITY.md](../COMPATIBILITY.md)).

Categories:

| Category | Covers |
|---|---|
| `market-data` | Loading, checking and preparing price data |
| `technical-analysis` | Chart-based methods and indicators |
| `quantitative-analysis` | Returns, volatility, correlation, risk-adjusted ratios, tail risk and portfolio risk maths |
| `strategy-research` | Turning ideas into testable rules and comparing them |
| `backtesting` | Designing and running historical simulations |
| `statistical-validation` | Testing whether results are robust or luck |
| `fundamental-analysis` | Company, financial statement and valuation research |
| `macro-analysis` | Economy, rates, currencies, commodities and regimes |
| `news-and-sentiment` | News, sources, events and sentiment |
| `portfolio-management` | Construction, sizing, rebalancing and attribution |
| `risk-management` | Exposure, limits and risk controls |
| `paper-trading` | Hypothetical trades, journals and reviews |
| `research-reporting` | Turning analysis into structured reports, and auditing them |
| `knowledge-management` | Research journal, hypotheses, evidence, forecasts and decisions, kept in plain documents |
| `research-coordination` | Planning multi-step research and choosing skills and roles |

## Standard `SKILL.md` structure

Frontmatter follows [CONTRIBUTING.md](../CONTRIBUTING.md#4-skill-metadata).
The body has these sections, in this order:

1. Title and one-paragraph purpose
2. When to use / When not to use
3. Inputs: required, optional, data requirements and alternatives
4. Workflow (numbered steps, including when to stop and ask)
5. Methods and decision criteria
6. Quality and risk controls
7. Output
8. Limitations and failure conditions
9. Related (optional further reading)

Start from [authoring/skill-template.md](../authoring/skill-template.md).
[`market-data/data-quality-audit`](market-data/data-quality-audit/SKILL.md)
is a complete example. Keep `SKILL.md` under 500 lines and move long
detail into the skill's own `references/` folder.
