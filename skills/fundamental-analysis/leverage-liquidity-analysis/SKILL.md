---
name: leverage-liquidity-analysis
description: Assesses whether a company can meet its obligations - net debt including leases and other debt-like items, net debt to EBITDA, interest cover, cash-flow to debt, debt maturities, available liquidity against the next one to two years' needs, covenants, refinancing and interest-rate exposure - with a stress case where profits fall. Use when a user asks "how indebted is this company?", "can it refinance?", "is there a liquidity risk?", "what is net debt?" or wants solvency ratios. Not for banks' regulatory capital, credit ratings by agencies, profitability (profitability-efficiency-analysis) or valuation.
license: MIT
metadata:
  version: "0.1.1"
---

# Leverage and Liquidity Analysis

Produces a **solvency and liquidity view**: how much the company owes, when it
must pay, what it has to pay with, and how much profit could fall before
trouble starts. Most corporate failures are liquidity failures: the company runs
out of cash before it runs out of profits.

**Never broken:** debt figures come from the balance sheet and the borrowings
note, with their date. Covenant terms are reported only if disclosed; otherwise
*Unknown*.

## When to use

- Before valuing a company with meaningful debt.
- A company faces falling profits, rising rates or large maturities.
- Comparing the balance-sheet strength of peers.

## When not to use

- Banks and insurers: capital rules differ; say this skill does not apply.
- A formal credit rating: say this bundle does not produce ratings.
- Returns on capital → `profitability-efficiency-analysis`.

## Inputs

### Required

| Input | If missing |
|---|---|
| Latest balance sheet and borrowings note | Stop and ask |
| EBITDA, operating profit and interest for the last year | Ask |

### Optional

| Input | What it improves |
|---|---|
| Maturity schedule, undrawn facilities | Liquidity runway |
| Covenant definitions and headroom | Breach risk |
| Fixed or floating split, currencies of debt | Rate and currency exposure |
| Lease and pension notes | Complete net debt |

### Data requirements and alternatives

- Definitions are in `references/credit-metrics.md`.
- **Code or spreadsheet / neither:** all calculations are simple arithmetic.
- **No browsing:** work from supplied notes; list missing ones.
- **No file access:** the user pastes the balance sheet, the debt-maturity
  note and the cash-flow statement.

## Workflow

1. **Build net debt** with every debt-like item shown separately.
2. **Leverage ratios:** net debt / EBITDA, debt / capital, funds from
   operations / debt.
3. **Coverage:** EBIT / interest, EBITDA / interest.
4. **Maturities:** debt due within 12 and 24 months.
5. **Liquidity:** cash plus committed undrawn facilities against maturities,
   interest, minimum capital expenditure and dividends committed, over 12 and 24
   months.
6. **Covenants:** definitions and headroom, if disclosed.
7. **Rates and currency:** effect of a 2-point rise in floating rates; debt in a
   currency different from earnings.
8. **Stress case:** EBITDA down 20% and 40% (defaults); recompute ratios and
   liquidity.
9. **Judge** and list what would change the view.

**Stop and ask the user when:** maturities exceed available liquidity within 12
months, or the auditor's report contains a going-concern statement. Report
these first.

## Methods and decision criteria

```text
Net debt = borrowings + lease liabilities (state if included) − cash and equivalents
           (+ pension deficit, + preferred shares if treated as debt: state choices)
Liquidity runway (months) = (cash + committed undrawn facilities)
                            ÷ monthly cash needs that cannot be deferred
```

*Synthetic example, Year 3:* debt 300, cash 50 → net debt 250; EBITDA 209 → 1.20×;
EBIT / interest = 161 / 18 = 8.9×. If EBITDA falls 40%: 1.99× and 4.3×.

| Measure | Comfortable | Watch | Strained |
|---|---|---|---|
| Net debt / EBITDA | Under 2× | 2-4× | Over 4× |
| EBIT / interest | Over 6× | 3-6× | Under 3× |
| Liquidity vs 24-month needs | Over 1.5× | 1-1.5× | Under 1× |

These bands are rough defaults for an industrial company, changeable by the
user. Stable regulated businesses carry more debt safely; cyclical ones less.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- **Evidence types.** Mark every statement as *Reported fact*, *Reported
  figure* (as published: document, period, publication date, currency,
  units), *Calculated*, *Assumption*, *Forecast* (whose, and dated),
  *Interpretation* or *Unknown*.
- Consistency: if EBITDA excludes lease costs, net debt includes leases.
- Year-end cash may be seasonally high: check interim balance sheets.
- Company "adjusted EBITDA" for leverage often adds back costs: show both.
- Published distress models exist (for example Altman, 1968); use them only with
  coefficients taken from the original source, and only for the kind of company
  they were built on.

## Output

1. **Summary:** leverage level, nearest pressure point, stress result.
2. **Net debt build** with choices stated.
3. **Ratio table:** reported and stressed.
4. **Maturity and liquidity table.**
5. **Covenants,** or *Unknown*.
6. **Rate and currency exposure.**
7. **Unknowns and limitations.**

## Limitations and failure conditions

- Off-balance-sheet obligations (guarantees, supplier finance, take-or-pay
  contracts) may be missing.
- Liquidity can disappear quickly in market stress.
- Ratios at one date say nothing about intra-year peaks in borrowing.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `financial-statement-analysis`, `profitability-efficiency-analysis`,
  `dcf-valuation`, `valuation-multiples`
- Worked example: `examples/company-research/synthetic-company-valuation.md`
