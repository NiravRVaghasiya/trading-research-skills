---
name: profitability-efficiency-analysis
description: Calculates and interprets profitability and efficiency ratios - gross, operating and net margins, return on assets, return on equity, return on invested capital, DuPont decomposition, asset turnover, receivable, inventory and payable days and the cash conversion cycle - against the company's own history and peers, with every definition stated. Use when a user asks "how profitable is this company?", "what is its ROIC?", "why is ROE high?", "is working capital getting worse?" or wants margins compared. Not for debt and solvency (leverage-liquidity-analysis), accounting red flags (earnings-quality) or valuation (valuation-multiples).
license: MIT
metadata:
  version: "0.1.1"
---

# Profitability and Efficiency Analysis

Produces a **ratio table with definitions and a reading**: how much profit the
company earns on its sales and on the capital it uses, how efficiently it turns
assets and working capital into revenue, and whether that is improving.

**Never broken:** a ratio is never shown without its definition and inputs.
Two companies' ratios are compared only when computed the same way.

## When to use

- Measuring returns on capital and margins over time.
- Explaining a high or low return on equity.
- Spotting working-capital deterioration.

## When not to use

- Can the company pay its debts? → `leverage-liquidity-analysis`.
- Are profits overstated? → `earnings-quality`.
- Statements not yet cleaned → `financial-statement-analysis`.

## Inputs

### Required

| Input | If missing |
|---|---|
| Income statement and balance sheet, three years or more | Ask; averages need opening balances |
| Tax rate for NOPAT | Use the effective rate, labelled *Calculated* |

### Optional

| Input | What it improves |
|---|---|
| Peer figures computed the same way | Relative position |
| Lease and goodwill details | Like-for-like invested capital |
| Segment assets | Returns by segment |

### Data requirements and alternatives

- Definitions and variants are in `references/ratio-definitions.md`.
- **Code or spreadsheet:** compute every ratio with visible formulas.
- **Neither:** feasible by hand for a few years.
- **No browsing:** peer data only if supplied.
- **No file access:** the user pastes the income statement and balance sheet
  for each year.

## Workflow

1. **Fix definitions** from the reference file and state them in the output.
2. **Use average balances** (opening plus closing, divided by two) for returns
   and turnover; state it.
3. **Margins:** gross, EBITDA, operating, net, for each year.
4. **Returns:** ROA, ROE, ROIC with and without goodwill.
5. **DuPont:** split ROE into margin, turnover and leverage.
6. **Working capital:** receivable, inventory and payable days; cash conversion
   cycle.
7. **Compare** with the company's history and, if available, peers.
8. **Explain the main changes** from the statements and notes.
9. **Compare ROIC with a stated cost of capital,** labelled *Assumption*.

**Stop and ask the user when:** the company is a bank or insurer (these ratios
do not apply in the usual form), or a large acquisition makes averages
meaningless without a pro-forma adjustment.

## Methods and decision criteria

```text
NOPAT = operating profit × (1 − tax rate)
Invested capital = debt + lease liabilities + equity − cash   (financing view)
ROIC = NOPAT ÷ average invested capital
ROE  = net income ÷ average equity = net margin × asset turnover × (assets ÷ equity)
Receivable days = receivables ÷ revenue × 365
Inventory days  = inventory ÷ cost of sales × 365
Payable days    = payables ÷ cost of sales × 365
Cash conversion cycle = receivable days + inventory days − payable days
```

*Synthetic example, Year 3:* NOPAT = 161 × 0.75 = 120.75; invested capital 763 → 840,
average 801.5; ROIC = 15.1%. ROE 19.1% = 10.8% margin × 1.063 turnover × 1.666
leverage. Receivable days rose from 59.3 to 71.9 in two years while inventory days
fell: the cycle lengthened from 89.7 to 102.8 days.

| Finding | Reading (default) |
|---|---|
| ROIC above the cost of capital for several years | Value-creating in the past; ask why with `competitive-positioning` |
| High ROE from leverage, not margin or turnover | Return depends on debt |
| Margin up, receivable days up sharply | Check revenue recognition with `earnings-quality` |
| Ratios jump in an acquisition year | Recompute on a pro-forma basis or exclude the year |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- **Evidence types.** Mark every statement as *Reported fact*, *Reported
  figure* (as published: document, period, publication date, currency,
  units), *Calculated*, *Assumption*, *Forecast* (whose, and dated),
  *Interpretation* or *Unknown*.
- Peer ratios from data providers often use different definitions: recompute
  or label the difference.
- Year-end balances can be window-dressed; averages help, quarterly averages
  help more.
- Negative or tiny equity makes ROE meaningless: say so and use ROIC.

## Output

1. **Summary:** level and direction of returns, main driver.
2. **Ratio table** by year, with definitions.
3. **DuPont table.**
4. **Working-capital table.**
5. **Peer comparison,** if available, with definition notes.
6. **Explanations** of the main changes.
7. **Limitations and unknowns.**

## Limitations and failure conditions

- Accounting values of assets can be far from replacement cost; old asset
  bases inflate returns.
- Expensed intangible investment (research, brand) understates invested
  capital and overstates ROIC.
- Ratios describe the past.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `financial-statement-analysis`, `leverage-liquidity-analysis`,
  `competitive-positioning`, `earnings-quality`
- Worked example: `examples/company-research/synthetic-company-valuation.md`
