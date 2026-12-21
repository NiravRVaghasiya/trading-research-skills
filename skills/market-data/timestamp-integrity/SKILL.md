---
name: timestamp-integrity
description: Establishes what each timestamp in a market dataset means and whether it can be trusted - bar-start vs bar-end labelling, session date vs clock time, timezone and daylight-saving handling, epoch units, sort order, duplicate timestamps (exact or conflicting), mixed frequencies, and the time at which each value was actually available. Proposes resolutions for duplicates and timezone problems without applying them, and states the earliest time a signal from each bar could be acted on. Use when an audit flags duplicates, ordering or timezone issues, before merging sources or timeframes, and before any backtest. Not for general data checks (data-quality-audit) or holiday calendars (market-calendar-sessions).
license: MIT
metadata:
  version: "0.1.2"
---

# Timestamp Integrity

Produces a **timestamp specification** for the dataset (what each timestamp
means, in which timezone, and when its data became available) and a
**resolution plan** for duplicate, unordered or ambiguous timestamps.
Misread timestamps are a leading cause of look-ahead bias: a strategy that
"sees" a bar's close at the bar's start time looks far better than any real
trader could do.

**Never broken:** duplicates are never removed and timezones never
converted without a logged, user-approved step. Where the meaning of a
timestamp is unknown, it is reported as unknown, and the most conservative
availability time is used for research.

## When to use

- `data-quality-audit` flagged S2 (order), S3 (duplicates), S4 (mixed
  frequency), S5 (timezone/DST) or B1 (timestamp convention).
- Before merging sources, symbols on different exchanges, or timeframes.
- Before any backtest or signal study.

## When not to use

- Which days are trading days, holidays, early closes →
  `market-calendar-sessions`.
- First-pass checks → `data-quality-audit`.
- Changing bar frequency → `multi-timeframe-data` (it relies on this
  skill's specification).

## Inputs

### Required

| Input | If missing |
|---|---|
| The dataset or its profile | Stop and ask |
| Source documentation or the user's knowledge of the timestamp convention | Infer from evidence (Workflow step 2) and label *Estimated* |

### Optional

| Input | What it improves |
|---|---|
| Exchange and its timezone | Session checks and DST handling |
| Provider's publication delay | Availability time |
| A second source for the same bars | Confirms convention by comparing |

### Data requirements and alternatives

- **Can run code:** test conventions directly (e.g. distribution of
  intraday bar times, duplicate counts per symbol).
- **No code execution:** inspect first and last rows, rows near
  daylight-saving changes and flagged duplicates by hand, or ask the user to
  run these spreadsheet checks (timestamps in column A) and report the
  flagged rows: order `=A3<=A2` (row 3 down); duplicates
  `=COUNTIF($A:$A,A2)>1` (row 2 down).
- **No file access:** the user pastes the first and last rows, rows around
  daylight-saving changes and any flagged rows.
- **No browsing:** not needed; the exchange's time zone and session hours come
  from the user or are labelled *Estimated*.

## Workflow

1. **Collect what is stated.** Timestamp column type, any timezone or
   offset, documentation, the user's knowledge.

2. **Infer the convention from evidence**, using
   `references/timestamp-conventions.md`:
   - Intraday: does the first bar of a session sit at the session open
     (bar-start labels) or one bar later (bar-end labels)?
   - Daily: is the timestamp a session date (no time), midnight in some
     timezone, or a specific close time? A daily bar stamped at a time
     other than midnight often reveals a timezone conversion.
   - Epochs: seconds, milliseconds, microseconds?
   Label inferred conventions *Estimated* and say what evidence was used.

3. **Check timezone and daylight saving.** Are offsets present? For
   intraday data, check rows around clock-change dates in the exchange's
   region: a missing or doubled hour, or session times shifting by one hour
   for some weeks, indicates mishandled DST.

4. **Check order and duplicates.** For each symbol: are timestamps strictly
   increasing? For duplicates, classify each as *exact* (all fields equal),
   *conflicting* (fields differ), or *DST artefact* (repeated local hour in
   autumn). Propose resolutions:
   - Exact → remove the extra copies (logged).
   - Conflicting → needs a rule the user approves (e.g. prefer the source
     with documented methodology) or exclusion of that timestamp.
   - DST artefact → convert to an unambiguous timezone (UTC) using the
     original offsets if present; otherwise flag as unresolvable.

5. **Check frequency consistency.** One frequency per series? Mixed
   frequencies (e.g. daily history with recent intraday rows) must be
   separated, not merged.

6. **State availability time.** For each field, when could a trader have
   known it? A daily close: after the session close, plus any publication
   delay. A bar-start-labelled 1-hour bar: one hour after its timestamp.
   Revised data: at its revision time, not its reference date.

7. **State the earliest executable time** for a signal computed from a
   bar: the bar's availability time or later. A signal from a daily close
   cannot be filled at that same close unless the execution model
   explicitly allows it (e.g. a market-on-close order decided before the
   close, which then cannot use the final close in its rule).

8. **Write the specification and plan** (Output).

**Stop and ask when:** conflicting duplicates exist and the user's intended
use depends on those rows; or the timezone of naive intraday timestamps
cannot be established.

## Methods and decision criteria

| Question | Default when unknown |
|---|---|
| Bar-start or bar-end label? | Treat the bar's data as available at the **end** of the bar |
| Timezone of naive timestamps | Unknown; do not assume local or UTC. For daily session dates, timezone matters only when merging with other data |
| Publication delay | Unknown; for backtests assume data is usable no earlier than the next bar |
| Resolution of conflicting duplicates | None: exclude the timestamp from analysis until the user decides |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Use the most conservative availability time when evidence is weak.
- Keep original timestamps alongside any converted ones.
- Label conventions *User-provided*, *Retrieved* (from documentation, with
  access date) or *Estimated* (inferred, evidence given).
- Record every proposed and applied change in a log.

## Output

1. **Timestamp specification** (table): column, type, convention (bar start,
   bar end, session date), timezone, DST handling, epoch unit, frequency,
   availability time, earliest executable time. Each with a label.
2. **Findings:** ordering problems, duplicates by class with counts and
   examples, DST anomalies, mixed frequencies.
3. **Resolution plan:** proposed actions, approval needed, effect on rows.
4. **Look-ahead notes** for any later backtest.

## Limitations and failure conditions

- Conventions inferred from data alone can be wrong, especially for daily
  data with no time component.
- DST artefacts in naive local timestamps cannot always be resolved: the
  repeated hour is ambiguous.
- Provider publication delays are rarely in the data and must come from
  the user or documentation.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `data-quality-audit`, `market-calendar-sessions`,
  `multi-timeframe-data`, `data-normalization`,
  `data-provenance-freshness`
