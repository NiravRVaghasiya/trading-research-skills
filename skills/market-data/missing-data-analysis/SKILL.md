---
name: missing-data-analysis
description: Analyses gaps in a market price or volume series - separating expected non-trading days from genuinely missing observations, describing where gaps fall (pre-listing, halts, vendor gaps, after delisting, clustered or scattered), estimating how they would distort returns, volatility, correlations, indicators and backtests, and setting out treatment options with their biases for the user to choose. Never fills or drops data by itself. Use when an audit reports missing sessions or blank values, when aligning several instruments with different trading days, or when asked whether to forward-fill, interpolate or drop. Not for general data checks (data-quality-audit) or building trading calendars (market-calendar-sessions).
license: MIT
metadata:
  version: "0.1.2"
---

# Missing-Data Analysis

Produces a **gap analysis** and a **treatment recommendation with
trade-offs**. Missing data is rarely harmless: forward-filling prices
invents zero returns, interpolation uses future prices, and dropping dates
across a portfolio changes which returns are measured. The right treatment
depends on why data is missing and what it will be used for.

**Never broken:** no value is filled, interpolated or deleted without the
user choosing the treatment, and any treated value stays identifiable as
treated.

## When to use

- `data-quality-audit` flagged missing sessions (C1) or blanks (C2).
- Several instruments must be aligned on one date index.
- The user asks whether to forward-fill, interpolate or drop.
- A statistic or backtest looks distorted by gaps.

## When not to use

- Deciding which days are trading days → `market-calendar-sessions` (this
  skill uses its result).
- First-pass data checks → `data-quality-audit`.
- Applying a chosen treatment as part of a schema change →
  `data-normalization` applies it and logs it.

## Inputs

### Required

| Input | If missing |
|---|---|
| The dataset (or audit results listing gaps) | Stop and ask |
| Intended use (e.g. daily backtest, correlation matrix, chart review) | Ask; the recommendation depends on it |

### Optional

| Input | What it improves |
|---|---|
| Trading calendar for each instrument | Separates holidays from real gaps |
| Listing, delisting and halt dates | Explains gaps instead of guessing |
| Other instruments that will be combined | Alignment analysis |

### Data requirements and alternatives

- **Can run code:** compute the gap table exactly and the effect of each
  treatment on the statistics the user cares about.
- **No code execution:** count gaps in a spreadsheet (dates in column A,
  oldest first): `=NETWORKDAYS(A2,A3)-2` in row 3, copied down, gives
  the weekdays missing between consecutive rows (add a holiday range as a
  third argument if one exists); for markets open every day use
  `=A3-A2-1`. Count by hand for short series, and describe
  effects qualitatively using `references/treatment-options.md`. Do not
  state numerical effects that were not computed.
- **No file access:** the user pastes the date column, or the gap list from an
  earlier audit.
- **No browsing:** not needed; holiday calendars are *User-provided*,
  otherwise gaps stay labelled *Unexplained*.

## Workflow

1. **Get the expected timeline** for each instrument from
   `market-calendar-sessions`, the user's calendar, or an inferred calendar
   labelled *Estimated*.

2. **List every gap**: start, end, length in expected sessions, fields
   missing (whole row, or only volume, etc.).

3. **Classify each gap** as one of: *expected* (holiday or weekend wrongly
   counted), *before listing*, *after delisting*, *trading halt or
   suspension*, *source or vendor gap*, *partial row* (some fields blank),
   *unknown*. Mark a classification as *possible* unless the user or a
   cited source confirms it.

4. **Describe the pattern**: total share missing, longest gap, whether gaps
   cluster (e.g. in volatile periods, at the start of history, around
   events). Gaps that cluster in stressed periods matter more, because they
   remove exactly the observations that drive risk statistics.

5. **Assess impact on the intended use** with
   `references/treatment-options.md`: what each gap does to returns,
   volatility, correlations, indicator warm-up and backtest trades.

6. **Present treatment options** for each gap class, with their biases, and
   recommend one for the intended use. Common defaults:
   - Gaps that are expected → remove from the "missing" count; no treatment.
   - Before listing / after delisting → leave missing; never fill.
   - Halts and vendor gaps in a backtest → leave missing, compute returns
     across the gap as one multi-session return, and do not allow trading
     on missing days.
   - Partial rows missing only volume → leave volume missing; never
     assume zero.

7. **Record the decision.** Once the user chooses, hand the treatment to
   `data-normalization` (or apply it to a new copy yourself), mark treated
   values with a flag column, and log it.

**Stop and ask when:** a long gap cannot be explained and the intended use
depends on that period; or the user requests a treatment that creates
look-ahead in a backtest (explain why first).

## Methods and decision criteria

- **Gap length** is counted in expected sessions, not calendar days.
- **Missing share** = missing expected sessions ÷ expected sessions in the
  period, per instrument.
- **Multi-instrument alignment:** compare *intersection* (only dates all
  instruments traded; consistent but drops data) with *union* (all dates;
  keeps data, creates missing values). For correlation, report how many
  overlapping observations each pair has.
- **Severity guide:** follow `data-quality-audit` (Minor below 0.5% missing
  and no gap over 3 sessions; otherwise Major), adjusted to the use.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Never use interpolation or backward-fill for any series used in a
  backtest or signal: both use values from the future.
- Forward-filled prices must be flagged; returns computed over filled days
  are zero by construction and must not be counted as real observations.
- Label values: *User-provided*, *Derived*, *Estimated*, *Synthetic*
  (any filled value is *Estimated* or *Synthetic*, never *User-provided*).
- Report the number of real observations behind every statistic.

## Output

1. **Gap table:** instrument, start, end, sessions missing, fields,
   classification, confidence.
2. **Pattern summary:** missing share, longest gap, clustering.
3. **Impact on the intended use.**
4. **Treatment options and recommendation** with biases.
5. **Decision record** (after the user chooses).

## Limitations and failure conditions

- Without a reliable calendar, holidays and real gaps can be confused.
- The reason for a gap usually cannot be confirmed from the data alone.
- No treatment recovers the missing information; every option trades one
  bias for another.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `data-quality-audit`, `market-calendar-sessions`,
  `data-normalization`, `timestamp-integrity`
