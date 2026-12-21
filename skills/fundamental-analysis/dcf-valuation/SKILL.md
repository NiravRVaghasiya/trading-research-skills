---
name: dcf-valuation
description: Builds or reviews a discounted cash-flow valuation - forecast drivers, free cash flow to the firm, reinvestment consistent with growth and returns, cost of capital, terminal value by growth or exit multiple, the bridge from enterprise value to value per share, sensitivity tables, scenarios and a reverse DCF showing what the price implies - with every assumption disclosed. Use when a user asks "what is this company worth?", "build a DCF", "check my DCF", "what growth does the price imply?" or wants intrinsic value. Not for market-relative value (valuation-multiples) or a buy or sell decision (investment-thesis).
license: MIT
metadata:
  version: "0.1.2"
---

# Discounted Cash-Flow Valuation

Produces a **value range with its assumptions in plain view**. A DCF is a
structured way to state beliefs about growth, margins, reinvestment and risk.
Its output is only as good as those beliefs, and small changes to the discount
rate or terminal growth move it a lot.

**Never broken:** a DCF value is never given as a single number without its
sensitivity table and the share of value that comes from the terminal value.

## When to use

- Estimating intrinsic value from the company's own economics.
- Testing what a share price implies (reverse DCF).
- Reviewing someone else's model.

## When not to use

- Quick market-relative value → `valuation-multiples`.
- Banks and insurers: use equity cash flows or dividend models; this skill's
  firm-level method does not fit.
- Early-stage companies with no path to positive cash flow: use scenarios, and
  say a single DCF would mislead.

## Inputs

### Required

| Input | If missing |
|---|---|
| Latest statements and net debt | Stop and ask |
| Diluted share count and price with date (for per-share value and reverse DCF) | Ask |
| Forecast assumptions, from the user or proposed by the assistant | Propose, label each *Assumption*, and ask for agreement |

### Optional

| Input | What it improves |
|---|---|
| Company guidance and analyst forecasts, sourced and dated | Anchors for the forecast |
| Risk-free rate and equity risk premium chosen by the user | Cost of capital |
| Peer multiples | Cross-check of the terminal value |

### Data requirements and alternatives

- Formulas, cost of capital and terminal-value rules are in
  `references/dcf-mechanics.md`.
- **Code or spreadsheet:** build the model with formulas and a sensitivity
  table.
- **Neither:** a five-year model by hand is feasible; keep it simple and show
  every line.
- **No browsing:** market inputs (rates, premium, beta) are supplied or labelled
  *Assumption*.
- **No file access:** the user pastes the statements and assumptions; show the
  model as a table.

## Workflow

1. **Base year:** clean figures from `financial-statement-analysis`,
   normalised for one-off items.
2. **Forecast drivers:** revenue growth, operating margin, tax rate,
   reinvestment. Five to ten years, until growth and margins settle.
3. **Check consistency:** reinvestment must fit growth (Methods). Growth without
   investment is the most common DCF error.
4. **Free cash flow to the firm** for each year.
5. **Cost of capital:** state every input and its source.
6. **Terminal value** with growth at or below long-run nominal growth of the
   economy; check the implied exit multiple.
7. **Discount** and add up. State mid-year or end-year timing.
8. **Bridge to equity** and per share (same items as the EV bridge).
9. **Sensitivity:** cost of capital against terminal growth; margin against
   growth.
10. **Scenarios** if outcomes are very uneven: bear, base, bull, with stated
    probabilities only if the user agrees to them.
11. **Reverse DCF:** what growth or margin does the current price require?
12. **Cross-check** with multiples.

**Stop and ask the user when:** the terminal value exceeds 85% of enterprise
value, terminal growth exceeds the cost of capital minus 3 points, or forecast
returns on new capital are far above anything in the company's history.

## Methods and decision criteria

```text
FCFF(t) = NOPAT(t) − reinvestment(t)       NOPAT = EBIT × (1 − tax rate)
Reinvestment = capital expenditure − depreciation + increase in working capital
             ≈ growth in revenue ÷ (sales-to-capital ratio)
Terminal value (growth) = FCFF(n+1) ÷ (WACC − g)
  with FCFF(n+1) = NOPAT(n+1) × (1 − g ÷ ROIC on new capital)
EV = Σ FCFF(t) ÷ (1 + WACC)^(t − 0.5) + TV ÷ (1 + WACC)^(n − 0.5)    (mid-year)
```

*Synthetic example:* revenue 990, growth 9% falling to 5% over five years, operating
margin 16%, tax 25%, sales-to-capital 1.2, WACC 9%, terminal growth 2.5%, terminal
ROIC 12%. EV 1,736, of which 81% is terminal value; less net debt 250 → 15.32 per
share. End-year timing gives 14.57.

| WACC \ terminal growth | 1.5% | 2.5% | 3.5% |
|---|---|---|---|
| 8% | 17.45 | 18.78 | 20.64 |
| 9% | 14.57 | **15.32** | 16.31 |
| 10% | 12.38 | 12.79 | 13.31 |

At a price of 28.00, the same model needs about 29% revenue growth a year for
five years, or a 26% operating margin with the base growth. That is the useful
output: a statement of what the price assumes.

| Check | Default limit |
|---|---|
| Terminal growth | ≤ long-run nominal growth assumed for the economy; never ≥ WACC |
| Terminal value share | Over 75%: warn; over 85%: stop and ask |
| ROIC on new capital in the terminal period | Near WACC unless lasting advantages are documented |
| Implied exit multiple | Within the range of peers' current multiples, or explained |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- **Evidence types.** Mark every statement as *Reported fact*, *Reported
  figure* (as published: document, period, publication date, currency,
  units), *Calculated*, *Assumption*, *Forecast* (whose, and dated),
  *Interpretation* or *Unknown*.
- Currency and inflation consistent: nominal cash flows with a nominal rate.
- Share-based pay as a cost in cash flows, or dilution in shares; not neither.
- Do not tune assumptions until the value matches the price or a target.
- When sources give different inputs (two betas, two risk premiums, restated
  and original figures), state both, say which was used and why, and show
  the value under the other.
- The value is an estimate under assumptions, not a target price or a forecast
  of the share price.

## Output

1. **Value range** per share, base case, terminal share, main sensitivity.
2. **Assumption table:** each driver, value, basis, evidence type.
3. **Forecast table:** revenue, NOPAT, reinvestment, FCFF, discount factor,
   present value.
4. **Cost of capital build.**
5. **Terminal value** and implied exit multiple.
6. **Bridge to equity** and per share.
7. **Sensitivity tables and scenarios.**
8. **Reverse DCF.**
9. **Limitations.**

## Limitations and failure conditions

- Highly sensitive to a few inputs; precision in the output is false precision.
- Past returns may not continue; competition usually erodes them.
- Cost of capital estimates are themselves uncertain by a point or more.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `valuation-multiples`, `financial-statement-analysis`,
  `profitability-efficiency-analysis`, `investment-thesis`
- Worked example: `examples/company-research/synthetic-company-valuation.md`
