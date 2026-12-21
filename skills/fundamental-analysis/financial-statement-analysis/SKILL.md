---
name: financial-statement-analysis
description: Reads and analyses a company's income statement, balance sheet and cash-flow statement together - standardising periods, currency and units, checking that the three statements link, building common-size and trend tables, and explaining the main movements from the notes. Use when a user shares an annual report or financial statements, asks "analyse this balance sheet", "what happened to cash flow?", "walk me through the income statement" or needs clean figures before ratios or valuation. Not for ratio interpretation in depth (profitability-efficiency-analysis, leverage-liquidity-analysis), accounting red flags (earnings-quality) or growth drivers (revenue-earnings-analysis).
license: MIT
metadata:
  version: "0.1.0"
---

# Financial Statement Analysis

Produces a **clean, linked set of statements** and an explanation of what
changed and why. Every later ratio and valuation depends on this step being
right: same periods, same units, the right sign, the same accounting basis.

**Never broken:** reported figures are copied exactly, with document and page.
Any reclassification is shown as a separate, labelled adjustment; the reported
figure stays visible.

## When to use

- Before any ratio, quality or valuation work on a company.
- A user pastes or uploads statements and asks what they show.
- Two sources give different figures for the same item.

## When not to use

- Only a ratio is wanted and clean figures exist →
  `profitability-efficiency-analysis` or `leverage-liquidity-analysis`.
- Suspected manipulation → `earnings-quality`, after this skill.
- Price data problems → market-data skills.

## Inputs

### Required

| Input | If missing |
|---|---|
| The three statements for at least two years (three to five preferred) | Ask; with one statement, analyse it and list what cannot be checked |
| Period end, currency, units | Ask; never assume thousands or millions |

### Optional

| Input | What it improves |
|---|---|
| Notes to the accounts | Explains movements, leases, debt, one-offs |
| Segment note | Where profit and assets sit |
| Interim reports | Recent trend; label as unaudited |

### Data requirements and alternatives

- Line items and linkages are listed in `references/statement-line-items.md`.
- **Can run code or a spreadsheet:** build the tables there, with formulas.
- **Neither:** a two-year table by hand is feasible; longer histories are not.
- **No file access:** the user pastes statements; ask for the notes needed.
- **No browsing:** work from supplied documents.

## Workflow

1. **Record the basis:** entity, standard, period ends, currency, units,
   restated or as first published.
2. **Transcribe** each statement with document and page. Keep the company's
   line names.
3. **Standardise** into a consistent layout (reference file). Show every
   reclassification as an adjustment.
4. **Check the links** (Methods). Explain or flag every break.
5. **Common-size:** income statement as % of revenue; balance sheet as % of
   total assets.
6. **Trends:** year-on-year changes; largest movements in each statement.
7. **Explain** the five largest movements from the notes: acquisitions,
   disposals, currency, one-off items, accounting changes.
8. **Cash versus profit:** compare operating cash flow with net income and
   free cash flow with net income; list the drivers of the gap.
9. **Summarise** what changed, what explains it, and what remains unexplained.

**Stop and ask the user when:** units or currency are unclear, periods differ
in length (for example after a change of year end), or statements do not link
and the notes do not explain it.

## Methods and decision criteria

**Linkage checks**

```text
Assets = liabilities + equity                                  every balance sheet
Closing cash (balance sheet) = opening cash + net cash flow ± currency effect
Equity change = net income + other comprehensive income − dividends
                − buybacks + share issues + share-based pay ± other
Operating cash flow ≈ net income + non-cash charges − increase in working capital
```

*Synthetic example, Year 3 (millions):* net income 107, depreciation 48,
share-based pay 10, working capital rose by 52 (receivables +45, inventory +12,
payables +5): operating cash flow = 107 + 48 + 10 − 52 = 113. Capital expenditure
73 gives free cash flow 40, only 37% of net income.

| Check | Reading (default) |
|---|---|
| Links hold within rounding | Proceed |
| Break under 1% of the total, explained by rounding or currency | Note and proceed |
| Unexplained break | Do not compute ratios on the affected item until resolved |
| Operating cash flow below net income for two or more years | Pass to `earnings-quality` |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- **Evidence types.** Mark every statement as *Reported fact*, *Reported
  figure* (as published: document, period, publication date, currency,
  units), *Calculated*, *Assumption*, *Forecast* (whose, and dated),
  *Interpretation* or *Unknown*.
- Do not mix fiscal periods, currencies or accounting standards without a
  stated conversion.
- Signs: be explicit whether costs and outflows are shown as negative.
- For back-tests, use figures as first published with their publication date,
  not later restatements.
- Never fill a missing line with an estimate without labelling it.

## Output

1. **Basis table:** entity, standard, periods, currency, units, sources.
2. **Standardised statements** with reported figures and adjustments.
3. **Linkage check results.**
4. **Common-size and trend tables.**
5. **Main movements explained,** with note references.
6. **Cash versus profit.**
7. **Unexplained items and missing information.**

## Limitations and failure conditions

- Statements follow accounting rules, not economics: leases, pensions,
  acquisitions and intangibles can make similar businesses look different.
- Annual figures hide seasonality and timing within the year.
- Without the notes, many movements cannot be explained.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `profitability-efficiency-analysis`, `leverage-liquidity-analysis`,
  `earnings-quality`, `revenue-earnings-analysis`
- Worked example: `examples/company-research/synthetic-company-valuation.md`
