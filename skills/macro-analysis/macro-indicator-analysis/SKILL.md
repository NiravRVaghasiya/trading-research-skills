---
name: macro-indicator-analysis
description: Analyses economic data releases on inflation, employment and the labour market, and economic growth - headline and core measures, trend versus noise, surprise against a dated consensus, revisions, seasonal adjustment, base effects and breadth - using each figure as it was known on its release date (point-in-time vintages). Use when a user asks "what does this CPI or jobs report mean?", "is inflation coming down?", "is the economy slowing?", "how big was the surprise?" or wants macro data for research or a backtest. Not for what the central bank will do next (central-bank-policy), the yield curve (rates-yield-curve), naming the business-cycle phase (business-cycle-analysis) or market reactions to a scheduled release (event-impact-scenarios).
license: MIT
metadata:
  version: "0.1.1"
---

# Macro Indicator Analysis

Produces an **indicator reading**: what a release says about inflation, the
labour market or growth, how much is trend and how much noise, how it
compared with expectations, and how reliable the figure is likely to be
after revisions. Single monthly figures are noisy and often revised, so the
reading always rests on several measures and several months.

**Never broken:** a historical figure is used as it was **first published on
its release date** unless the purpose is explicitly descriptive. Revised
values were not known to anyone at the time, and using them in a backtest or
a "what did investors know" argument is look-ahead.

## When to use

- Reading a new inflation, jobs or growth release.
- Judging the trend in inflation, employment or output.
- Preparing macro series for research or a backtest.
- "Was that a big surprise?"

## When not to use

- What the central bank will do → `central-bank-policy`.
- Expansion, slowdown or recession as a whole → `business-cycle-analysis`.
- How markets may react to a coming release → `event-impact-scenarios`.
- Forecasting the next figure precisely: this skill reads data; it does not
  produce point forecasts.

## Inputs

### Required

| Input | If missing |
|---|---|
| The indicator values with reference period (the month or quarter measured) | Stop and ask |
| Release date of each value | Ask; without it the series is labelled *Latest vintage only* and must not be used for backtests |
| Country, measure definition, seasonal adjustment basis | Ask; record *Unknown* |

### Optional

| Input | What it improves |
|---|---|
| Consensus forecast with source and date | Surprise measure |
| Earlier vintages (first release, later revisions) | Revision analysis, point-in-time history |
| Components (core, sectors, regions) | Breadth and drivers |
| Survey data (business and household surveys) | Timelier but softer evidence |

### Data requirements and alternatives

- At least 13 months of monthly data for year-on-year rates; 3-5 years to
  judge a trend against history.
- **Code or spreadsheet:** compute changes and annualised rates with formulas.
- **Neither:** the arithmetic is simple enough by hand for a few releases.
- **No browsing:** works from user-supplied figures. Official statistics
  agencies and central-bank data archives are optional sources; archives of
  past vintages exist for some countries (`references/release-vintages.md`).
- **No consensus:** report the change from the previous figure and trend
  only; never invent an expectation.
- **No file access:** the user pastes the release figures with their release
  dates.

## Workflow

1. **Identify each series:** name, agency, reference period, release date,
   units, seasonal adjustment, vintage. Record them before any reading.
2. **Choose the right transformations:** month-on-month, 3- or 6-month
   annualised, year-on-year (Methods). State which one the conclusion uses.
3. **Separate signal from noise:** compare the latest change with the
   series' usual monthly variation. One month inside the usual range is not
   a trend change.
4. **Read the components** for the domain: `references/inflation-measures.md`,
   `references/labour-market-measures.md` or `references/growth-measures.md`.
5. **Check base effects:** a year-on-year rate can fall only because a large
   rise a year earlier drops out. Say so when it does.
6. **Measure the surprise,** if a dated consensus is supplied: actual minus
   consensus, and its size against past surprises.
7. **Check revisions:** how much the earlier months changed in this release,
   and how large revisions to this series usually are.
8. **Cross-check** with related series: payrolls with the household survey and
   claims; output with income and surveys; consumer prices with producer
   prices and wages.
9. **State the reading** with confidence and what would change it.

**Stop and ask the user when:** the series mixes seasonally adjusted and
unadjusted values, the country or definition is unclear, or the user wants
history for a backtest but has only the latest vintage.

## Methods and decision criteria

```text
Month-on-month change     m = X(t) / X(t−1) − 1
Annualised k-month rate   = (X(t) / X(t−k))^(12/k) − 1      (monthly data)
Annualised quarterly rate = (X(q) / X(q−1))^4 − 1            (the US GDP convention)
Year-on-year              = X(t) / X(t−12) − 1
Base effect on YoY next month ≈ m(t+1) − m(t−11)   (new month in, year-ago month out)
Surprise                  = actual − consensus;  standardised = surprise ÷ s.d. of past surprises
```

| Reading | Rule (default) | User can change? |
|---|---|---|
| Trend change | 3-month annualised rate and year-on-year move the same way for at least 3 releases | Yes |
| Noise | Latest change within ±1 s.d. of the past 24 monthly changes | Yes |
| Large surprise | |standardised surprise| ≥ 1 | Yes |
| Breadth | Share of components rising faster than their own 12-month average | Yes |
| Unreliable figure | Usual revision larger than the change being interpreted | No |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- **Vintages.** Every historical value states *first release* or *latest
  vintage (as of date)*. Never mix the two in one series without saying so.
- Reference period is not release date: April data released in May was not
  known in April.
- Do not compare annualised and year-on-year rates as if they were the same.
- Seasonal adjustment and definitions change; note breaks in the series.
- Do not attribute a market move to a release without checking timing
  (`event-impact-scenarios`, `news-research`).

## Output

1. **Reading:** one or two sentences, with confidence.
2. **Series record:** name, agency, period, release date, vintage, units.
3. **Table:** latest, previous, 3-month annualised, year-on-year, consensus
   and surprise (or *Unavailable*), usual range.
4. **Components and breadth.**
5. **Base effects and revisions.**
6. **Cross-checks** with related series.
7. **What would change the reading; limitations.**

## Limitations and failure conditions

- First releases can be revised by more than the monthly change; early
  readings are provisional.
- Surveys and official data can disagree for months.
- Structural changes (pandemics, method changes, large immigration shifts)
  break comparisons with history; say so rather than force a reading.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `business-cycle-analysis`, `central-bank-policy`,
  `market-regime-analysis`, `data-provenance-freshness`, `timestamp-integrity`
