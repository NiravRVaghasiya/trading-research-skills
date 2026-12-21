---
name: multi-timeframe-data
description: Converts market bars from a lower to a higher timeframe (e.g. minutes to hours, daily to weekly or monthly) with correct open, high, low, close and volume aggregation, session and week boundaries, and handling of incomplete bars, and aligns different timeframes so that a decision at any time uses only higher-timeframe bars that had already closed. Use when building weekly or monthly bars from daily data, daily bars from intraday data, or combining signals from several timeframes, and when checking a multi-timeframe study for look-ahead. Not for creating lower-timeframe data from higher (impossible), for indicator interpretation (technical-analysis skills), or for missing-data treatment (missing-data-analysis).
license: MIT
metadata:
  version: "0.1.3"
---

# Multi-Timeframe Data

Produces **resampled bars** with a record of how they were built, and an
**alignment rule** that joins timeframes without look-ahead. The commonest
multi-timeframe error is using the current week's (or day's) bar before it
has finished: on a Wednesday, "this week's close" does not exist yet.

**Never broken:** a higher-timeframe value is used only after its bar has
closed. Bars built from incomplete data are flagged, not passed off as
complete.

## When to use

- Building weekly or monthly bars from daily data, or hourly or daily bars
  from intraday data.
- A strategy or analysis combines timeframes (e.g. weekly trend filter,
  daily entries).
- Checking someone else's multi-timeframe study for look-ahead.

## When not to use

- Creating finer bars from coarser data: impossible; intrabar paths are
  unknown. Say so.
- Indicator meaning across timeframes → technical-analysis skills.
- Gaps inside the source bars → `missing-data-analysis` first.

## Inputs

### Required

| Input | If missing |
|---|---|
| Source bars with timestamps | Stop and ask |
| Timestamp specification (bar start or end, timezone) | Get it from `timestamp-integrity`, or infer and label *Estimated* |
| Target timeframe(s) | Ask |

### Optional

| Input | What it improves |
|---|---|
| Trading calendar and session times | Correct daily and weekly boundaries (from `market-calendar-sessions`) |
| Week-end and month-end convention preferred by the user | Matches their charts or other tools |
| Adjustment status | Resample from a consistently adjusted series |

### Data requirements and alternatives

- **Can run code:** resample in code, show the code, and output bar counts
  per period.
- **No code execution:** for small datasets, aggregate by hand and show each
  period's source rows. For larger ones, give spreadsheet steps (a period
  key column, then MAX, MIN, SUM and first/last lookups per period). Do not
  claim to have resampled data that was not processed.
- **No file access:** the user pastes the bars for a few periods to aggregate;
  larger sets get spreadsheet steps.
- **No browsing:** not needed; session times and holidays come from the user
  or are labelled *Estimated*.

## Workflow

1. **Check the source.** Timestamp convention, timezone, frequency, gaps,
   and adjustment status. Resample only consistently adjusted prices: an
   unadjusted split inside a week creates a false weekly range.

2. **Define each target period** using `references/resampling-rules.md`:
   - Daily from intraday: by trading session in exchange time, not by UTC
     midnight (unless the market is continuous and the user's convention is
     UTC). State whether extended hours are included.
   - Weekly: the trading days of a calendar week; label by the last trading
     day (state if a different convention is used).
   - Monthly: the trading days of a calendar month; label by the last
     trading day.

3. **Aggregate** each period: open = first open, high = max high, low = min
   low, close = last close, volume = sum. Record the number of source bars
   and the expected number.

4. **Flag incomplete periods**: the current, unfinished period, and periods
   with fewer source bars than expected. Either exclude them or keep them
   with a flag; never treat them as complete.

5. **Align timeframes without look-ahead.** For each lower-timeframe
   decision time, attach the most recent higher-timeframe bar whose
   **availability time** is at or before that decision time (the bar has
   closed and any delay has passed). See the alignment table in the
   reference.

6. **Verify.** Re-compute one or two periods by hand from source rows. Check
   that high ≥ open, close and low ≤ open, close for every resampled bar,
   and that no higher-timeframe value appears before its period ended.

7. **Report** (Output).

**Stop and ask when:** the session boundary for daily bars from intraday
data is unclear; or the user wants to use the current incomplete bar in a
backtest (explain the look-ahead first).

## Methods and decision criteria

| Field | Rule |
|---|---|
| Open | First source open in the period |
| High | Maximum source high |
| Low | Minimum source low |
| Close | Last source close |
| Adjusted close | Last source adjusted close, only if the whole series is adjusted on one basis |
| Volume | Sum |
| VWAP | Σ(price × volume) ÷ Σ volume, using each source bar's VWAP or typical price as stated; label approximation if typical price is used |
| Completeness | Source bars present ÷ source bars expected; flag below 100% |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Labels: resampled bars are *Derived* from the named source.
- Higher-timeframe values become available only at period end plus delay.
- Weekly and monthly bar counts per year should match the calendar; report
  them.
- Indicators on higher timeframes have fewer observations: e.g. a 20-period
  weekly average needs 20 weeks of data; note the warm-up loss.

## Output

1. **Resampled bars** (file, table or instructions) labelled *Derived*.
2. **Build record:** source, timeframe, period definition, session and
   timezone, adjustment basis, extended hours included or not.
3. **Completeness table:** periods with fewer source bars than expected;
   incomplete current period.
4. **Alignment rule** used for joining timeframes, with an example.
5. **Verification:** hand-checked periods and consistency checks.

## Limitations and failure conditions

- Gaps in source data produce resampled bars whose high, low and volume are
  understated; they are flagged, not fixed.
- Conventions for week labels and daily boundaries differ between tools;
  results will not match another tool unless conventions match.
- Resampling cannot recover intrabar order: from daily bars alone it is
  unknown whether the high or the low came first.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `timestamp-integrity`, `market-calendar-sessions`,
  `missing-data-analysis`, `corporate-action-adjustments`,
  `multi-timeframe-analysis`
