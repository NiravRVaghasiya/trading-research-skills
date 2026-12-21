---
name: performance-attribution
description: Explains a portfolio's return against its benchmark - active return, Brinson-style allocation, selection and interaction effects by sector, asset class or country, currency effects, factor-based attribution using factor exposures, active weights and active share, and multi-period linking - with the benchmark, weights, returns and periods stated and the residual shown, not hidden. Use when a user asks "why did my portfolio beat or lag the benchmark?", "was it allocation or stock selection?", "what is my active share?", "attribution by sector" or compares a portfolio with its benchmark. Not for choosing the benchmark (benchmark-selection), regression-based alpha testing (factor-exposure-analysis) or attribution of paper trades (paper-trading-performance).
license: MIT
metadata:
  version: "0.1.3"
---

# Performance Attribution and Benchmark Comparison

Produces an **attribution report**: portfolio and benchmark returns, active
return, how much came from over- or under-weighting groups (allocation),
from picking better or worse holdings within them (selection), from their
combination (interaction), from currency and from factors; plus active
weights and active share. Attribution describes where the result came from;
it does not show skill without a test of significance.

**Never broken:** attribution effects must add up to the active return, or
the residual is shown and explained. A missing residual hides errors.

## When to use

- Explaining a period's result against a benchmark.
- Comparing holdings with benchmark holdings (active weights, active share).
- Separating allocation, selection, currency and factor effects.

## When not to use

- Which benchmark is fair → `benchmark-selection`.
- Is there alpha after factors, with uncertainty → `factor-exposure-analysis`.
- Tracking error and information ratio only → `risk-adjusted-performance`.

## Inputs

### Required

| Input | If missing |
|---|---|
| Portfolio weights and returns by group (or holding) at the start of each period | Stop and ask |
| Benchmark weights and returns by the same groups | Stop and ask; without them only total active return can be shown |
| Period dates, currency, return type (price or total) | Ask |

### Optional

| Input | What it improves |
|---|---|
| Holding-level data | Active share, holding contributions |
| Currency returns and hedging | Currency effect |
| Factor exposures and factor returns | Factor attribution |
| Transaction costs, fees | Cost drag |

### Data requirements and alternatives

- **Code or spreadsheet:** effects per group with formulas
  (`references/brinson-attribution.md`).
- **No code:** a handful of groups for one period by hand.
- **Many periods:** link effects across periods (reference); simple sums do
  not reconcile with compounded returns.
- **No browsing:** benchmark constituents and weights must be supplied.
- **No file access:** the user pastes portfolio and benchmark weights and
  returns by group.

## Workflow

1. **Align groups:** same classification for portfolio and benchmark; cash
   as its own group.
2. **Check totals:** weights sum to 100%; Σ w × r reproduces each total
   return. Record any gap.
3. **Compute active return** = portfolio − benchmark (arithmetic, state it).
4. **Brinson effects** per group: allocation, selection, interaction.
5. **Currency effect** if portfolios hold foreign assets.
6. **Factor attribution,** if exposures supplied: exposure difference ×
   factor return; residual is specific return.
7. **Active weights and active share** from holdings.
8. **Link periods** if more than one.
9. **Interpret** with significance caveats: one period is not evidence of
   skill.

**Stop and ask the user when:** classifications differ between portfolio and
benchmark, or weights are end-of-period rather than start-of-period.

## Methods and decision criteria

```text
Group g: portfolio weight wp, return rp ; benchmark weight wb, return rb ; benchmark total Rb
Allocation   = (wp − wb) × (rb − Rb)
Selection    = wb × (rp − rb)
Interaction  = (wp − wb) × (rp − rb)
Σ (allocation + selection + interaction) = Rp − Rb
Active share = ½ × Σ |wp,i − wb,i|   over all holdings in either portfolio
```

| Reading | Rule (default) | User can change? |
|---|---|---|
| Closet indexing risk | Active share below 60% with fees of an active fund | Yes |
| Result from allocation | Allocation effect larger than selection in absolute size | No |
| One period | Effects described, not judged as skill | No |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Start-of-period weights only; intra-period trading causes residuals,
  which are shown.
- Same currency, return type and fees basis for portfolio and benchmark.
- Factor exposures from holdings are *Measured*; from regressions,
  *Estimated*.
- Skill claims need a test over many periods (`factor-exposure-analysis`,
  `bootstrap-confidence-intervals`).

## Output

1. **Summary:** active return and its main sources.
2. **Totals:** portfolio, benchmark, active, residual.
3. **Brinson table** by group.
4. **Currency and factor effects.**
5. **Active weights and active share.**
6. **Multi-period linking,** if used.
7. **Interpretation and limits** of what attribution shows.

## Limitations and failure conditions

- Brinson results depend on the grouping chosen.
- Allocation and selection definitions differ between conventions (for
  example where interaction is placed); state the one used.
- A short record cannot separate skill from luck.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `benchmark-selection`, `factor-exposure-analysis`,
  `risk-adjusted-performance`, `return-calculation`, `exposure-concentration`,
  `paper-trading-performance`
- Template: `templates/portfolio-report.md`
