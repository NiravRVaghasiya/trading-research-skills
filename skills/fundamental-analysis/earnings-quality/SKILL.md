---
name: earnings-quality
description: Judges how far reported earnings reflect lasting, cash-backed performance - cash conversion, accruals, adjusted versus reported profit, recurring "one-off" items, capitalised costs, receivables and inventory against sales, provision releases, share-based pay, tax, auditor and restatement history - and lists red flags with evidence, without alleging fraud. Use when a user asks "are these earnings real?", "why is cash flow lower than profit?", "is adjusted EBITDA reasonable?", "any accounting red flags?" Not for explaining growth (revenue-earnings-analysis), solvency (leverage-liquidity-analysis) or legal or forensic accounting investigations.
license: MIT
metadata:
  version: "0.1.1"
---

# Earnings Quality

Produces a **quality assessment with flagged items**: which parts of profit are
backed by cash and likely to recur, which depend on estimates or company
adjustments, and what to check next. Low-quality earnings are not necessarily
wrong; they are less reliable as a base for valuation.

**Never broken:** a red flag is a reason to look, not a finding of misconduct.
Never state or imply fraud or manipulation; describe the evidence and its
possible explanations.

## When to use

- Operating cash flow trails net income.
- The company emphasises adjusted figures.
- Before using earnings in a valuation.

## When not to use

- Statements not yet checked → `financial-statement-analysis` first.
- Why revenue grew → `revenue-earnings-analysis`.
- A legal or regulatory investigation: say this bundle does not do that.

## Inputs

### Required

| Input | If missing |
|---|---|
| Three statements for three years or more | Ask; one year shows level, not trend |
| Reconciliation of adjusted to reported measures, if the company uses them | Ask; without it adjusted figures are *Unknown* |

### Optional

| Input | What it improves |
|---|---|
| Notes: revenue recognition, provisions, capitalised costs, share-based pay | Locates the source of accruals |
| Auditor's report, key audit matters | Areas of judgement named by the auditor |
| Restatement and auditor change history | Context |

### Data requirements and alternatives

- Measures and the red-flag catalogue are in `references/red-flags.md`.
- **Code or spreadsheet / neither:** arithmetic only.
- **No browsing:** work from supplied documents.
- **No file access:** the user pastes the three statements and the notes on
  adjustments, receivables and provisions.

## Workflow

1. **Cash conversion:** operating cash flow ÷ net income and free cash flow ÷ net
   income, each year.
2. **Accruals** (Methods), with the trend.
3. **Locate the gap:** which working-capital lines and non-cash items explain
   the difference between profit and cash.
4. **Adjusted against reported:** list each adjustment, its size, and whether it
   recurs. Treat share-based pay as a real cost unless there is a reason not to.
5. **Estimates and policy:** capitalised costs, useful-life changes, provision
   and reserve movements, revenue recognition changes.
6. **Red-flag scan** using the reference catalogue.
7. **Auditor and history:** opinion, key audit matters, restatements, auditor
   or finance-director changes.
8. **Normalise earnings,** if asked: show each adjustment as *Assumption*.
9. **Summarise** quality as high, mixed or low, with the evidence for each
   point.

**Stop and ask the user when:** the auditor's opinion is qualified or adverse,
or statements have been restated for errors. Report these first.

## Methods and decision criteria

```text
Cash conversion = operating cash flow ÷ net income
Accruals (cash-flow version) = (net income − operating cash flow) ÷ average total assets
Adjustment gap = (adjusted operating profit − reported operating profit) ÷ reported
Receivables vs sales = growth in receivables − growth in revenue
```

*Synthetic example:* operating cash flow ÷ net income fell from 1.32 to 1.06, and
free cash flow ÷ net income from 0.62 to 0.37. Receivables grew 30% while revenue
grew 12.5%: receivable days rose from 62 to 72. Company "adjusted" operating
profit excluded restructuring and share-based pay in all three years, adding
11.7%, 12.9% and 13.7% to reported operating profit. Reading: mixed quality. The
gap is explained by slower collection and by recurring "one-off" costs.

| Pattern | Reading (default) |
|---|---|
| Cash conversion near or above 1 over several years | Supports quality |
| Accruals high or rising for two or more years | Investigate the lines driving them |
| Adjustments recur every year | Treat them as ordinary costs |
| Receivable or inventory days rising sharply with revenue growth | Possible pull-forward of sales or weaker customers |
| Large provision releases boosting profit | Profit relies on earlier estimates |

Published screening models exist (for example Beneish, 1999). Use one only with
coefficients taken from the original source, and treat its output as one more
reason to look, not a conclusion.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- **Evidence types.** Mark every statement as *Reported fact*, *Reported
  figure* (as published: document, period, publication date, currency,
  units), *Calculated*, *Assumption*, *Forecast* (whose, and dated),
  *Interpretation* or *Unknown*.
- Fast-growing businesses naturally absorb working capital: compare with growth
  before judging.
- Industry matters: compare with peers' normal cash conversion.
- Keep possible innocent explanations next to every flag.

## Output

1. **Quality summary:** high, mixed or low, with the two strongest reasons.
2. **Cash conversion and accruals table** by year.
3. **Bridge** from net income to operating cash flow.
4. **Adjustment table:** item, size, recurring or not, treatment.
5. **Red flags:** evidence, possible explanations, what would resolve each.
6. **Auditor and history.**
7. **Normalised earnings,** if asked, with assumptions.
8. **Unknowns and limitations.**

## Limitations and failure conditions

- Public documents rarely allow certainty about accounting judgements.
- Clean ratios do not exclude problems outside the statements.
- Quality assessments of banks and insurers need specialist methods.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `financial-statement-analysis`, `revenue-earnings-analysis`,
  `management-governance`, `valuation-multiples`
- Worked example: `examples/company-research/synthetic-company-valuation.md`
