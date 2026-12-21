---
name: capital-allocation
description: Evaluates how a company has used its cash over five to ten years - sources and uses, reinvestment and its returns, acquisitions and later impairments, buybacks against valuation and dilution from share-based pay, dividends and their coverage, debt changes - and whether those choices appear to have added value. Use when a user asks "is management good at allocating capital?", "were the acquisitions worth it?", "are buybacks creating value?", "is the dividend safe?" Not for the people and governance behind the choices (management-governance), solvency (leverage-liquidity-analysis) or valuation.
license: MIT
metadata:
  version: "0.1.2"
---

# Capital Allocation

Produces a **record of where the money went and what it earned**. Over a
decade, the choices of what to do with cash often matter more to shareholders
than the operating performance of a single year.

**Never broken:** a judgement on an acquisition or buyback rests on figures
available in the documents, with dates. Hindsight is labelled as hindsight.

## When to use

- Assessing management's record on investment, acquisitions and returns of
  cash.
- Checking whether buybacks reduced the share count or only offset dilution.
- Testing dividend sustainability.

## When not to use

- Board, pay and incentives → `management-governance`.
- Debt capacity → `leverage-liquidity-analysis`.
- Valuing the company → `dcf-valuation`, `valuation-multiples`.

## Inputs

### Required

| Input | If missing |
|---|---|
| Cash-flow statements for five years or more | Ask; with fewer years, report the period and its limits |
| Share count history | Ask |

### Optional

| Input | What it improves |
|---|---|
| Acquisition notes: price paid, goodwill, later impairments | Acquisition record |
| Share prices on buyback dates or average buyback price | Buyback value judgement |
| Segment returns over time | Returns on incremental investment |
| Stated capital allocation policy | Comparison of words and deeds |

### Data requirements and alternatives

- **Code or spreadsheet / neither:** summing cash flows by category is simple
  arithmetic.
- **No browsing:** work from supplied reports.
- **No file access:** the user pastes the cash-flow statement and the notes on
  buybacks, dividends and acquisitions for each year.

## Workflow

1. **Sources and uses table:** operating cash flow, new debt and share issues
   against capital expenditure, acquisitions, dividends, buybacks and debt
   repayment, summed over the period.
2. **Reinvestment:** capital expenditure above depreciation and working-capital
   growth, as a share of operating cash flow.
3. **Incremental return** (Methods).
4. **Acquisitions:** total paid, goodwill created, impairments since, revenue
   and profit added if disclosed.
5. **Buybacks:** amount, net change in share count after share-based pay,
   average price paid against the company's valuation at the time.
6. **Dividends:** payout ratio on earnings and on free cash flow; years
   covered.
7. **Balance sheet:** did debt rise to fund returns of cash?
8. **Compare with stated policy.**
9. **Judge** each category: added value, unclear, or destroyed value, with
   evidence.

**Stop and ask the user when:** large acquisitions lack disclosed prices, or the
period covers a change of strategy that splits the record in two.

## Methods and decision criteria

```text
Incremental ROIC = Δ NOPAT over the period ÷ cumulative net investment over the period
Net investment = capital expenditure − depreciation + Δ working capital + acquisitions
Net share count change = shares now ÷ shares then − 1
Buyback offset ratio = shares bought back ÷ shares issued (pay, options)
Dividend cover (cash) = free cash flow ÷ dividends
```

*Synthetic example,* Years 2-3: buybacks of 31 and 33 reduced diluted shares from
100 to 97 million (−3%), while share-based pay of 6, 8 and 10 continued.
Free cash flow of 40 in Year 3 against dividends of 22 and buybacks of 33: returns
of cash exceeded free cash flow, and debt rose by 10.

| Finding | Reading (default) |
|---|---|
| Incremental ROIC above cost of capital | Reinvestment appears to have added value |
| Large impairments of past acquisitions | Overpayment recognised in hindsight |
| Buybacks barely reduce share count | Mostly offsetting share-based pay |
| Returns of cash above free cash flow for years | Funded by debt or reserves: sustainability question |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- **Evidence types.** Mark every statement as *Reported fact*, *Reported
  figure* (as published: document, period, publication date, currency,
  units), *Calculated*, *Assumption*, *Forecast* (whose, and dated),
  *Interpretation* or *Unknown*.
- Incremental returns over short periods are noisy, and benefits of investment
  often arrive with delay.
- Separate what was knowable at the decision from what happened afterwards.
- When sources disagree (for example management's account and the cash-flow
  statement), prefer the audited filing, report both figures and the gap,
  and never average them.
- A buyback at a high valuation may still be reasonable if the alternatives
  were worse; record the alternatives considered.

## Output

1. **Summary:** where the money went and whether it appears to have earned its
   cost.
2. **Sources and uses table.**
3. **Reinvestment and incremental return.**
4. **Acquisition record.**
5. **Buyback and dilution record.**
6. **Dividend coverage.**
7. **Policy against practice.**
8. **Unknowns and limitations.**

## Limitations and failure conditions

- Disclosure of acquisition results is usually incomplete.
- Value created or destroyed cannot be measured precisely from outside.
- Past management may not be present management.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `management-governance`, `profitability-efficiency-analysis`,
  `leverage-liquidity-analysis`, `revenue-earnings-analysis`
- Worked example: `examples/company-research/synthetic-company-valuation.md`
