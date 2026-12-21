---
name: market-calendar-sessions
description: Builds or checks the trading calendar and session structure for an instrument - trading days, holidays, early closes, session open and close times, timezone, overnight and 24-hour markets, and the actual number of sessions per year - from a user-supplied or official calendar, or inferred from the data and clearly labelled as estimated. Use when gaps must be told apart from holidays, when aligning instruments from different markets, when annualizing statistics, when intraday data must be assigned to sessions, or when the user asks whether a market was open. Not for diagnosing missing data (missing-data-analysis) or timestamp labelling (timestamp-integrity).
license: MIT
metadata:
  version: "0.1.2"
---

# Market Calendar and Session Awareness

Produces a **calendar record** for each instrument: which days it traded,
when sessions opened and closed, and how that affects the analysis. Other
skills use it to tell holidays from missing data, to align markets that
close at different times, to count sessions for annualization, and to place
intraday bars in the right session.

**Never broken:** holiday lists and session times are never invented. They
come from the user, from an official source the user permits, or from the
data itself, labelled *Estimated*.

## When to use

- Separating holidays from genuine gaps (with `missing-data-analysis`).
- Combining instruments from different exchanges or timezones.
- Choosing periods per year for annualizing returns or volatility.
- Assigning intraday bars to sessions, or building daily bars from
  intraday data (with `multi-timeframe-data`).
- "Was the market open on ...?"

## When not to use

- Classifying and treating gaps → `missing-data-analysis`.
- Bar labelling and DST errors in timestamps → `timestamp-integrity`.

## Inputs

### Required

| Input | If missing |
|---|---|
| The instrument or exchange, or the dataset | Ask; without it only an inferred calendar is possible |
| Period of interest | Use the dataset's range |

### Optional

| Input | What it improves |
|---|---|
| Official holiday calendar or session schedule | Replaces inference with facts |
| Early-close dates | Intraday analysis and volume comparisons |
| Known unscheduled closures (e.g. market-wide halts, national events) | Explains gaps |

### Data requirements and alternatives

- **User provides a calendar:** use it; label *User-provided*.
- **Can browse (optional, with agreement):** use the exchange's own
  published calendar; cite the page and access date; label *Retrieved*.
- **Neither:** infer from the data and label *Estimated* (Workflow step 3).
  General patterns in `references/session-conventions.md` help, but are not
  a holiday list.
- **No file access:** the user pastes the dates (or the first and last dates
  and the row count) and any calendar they have.

## Workflow

1. **Identify the market type.** Exchange-traded with a fixed session;
   exchange-traded with near-24-hour electronic sessions (many futures);
   over-the-counter with a conventional day (spot FX); continuous (many
   crypto venues). See `references/session-conventions.md`.

2. **Get the calendar** from the best available source (above). Record
   source and label.

3. **If inferring from data:** take the set of dates present; expected
   weekday pattern from the market type; dates absent from an otherwise
   regular pattern are *candidate holidays or gaps*. When several
   instruments from the same exchange are available, a date missing from
   all of them is more likely a holiday; missing from one only is more
   likely a gap. Label every inferred holiday *Estimated*.

4. **Record sessions.** Regular open and close in exchange local time,
   timezone, any pre- and post-market sessions and whether the data
   includes them, early closes, and for futures the session that spans
   midnight and the date it is assigned to.

5. **Count sessions** per calendar year in the data period. Use the actual
   count for annualization, or state the convention used (e.g. 252 for US
   equities) and its difference from the actual count.

6. **Cross-market alignment** (when needed): list for each instrument its
   close time in UTC. Point out when "same-date" closes are hours apart
   (e.g. an Asian close happens before a European open), because same-date
   returns then do not overlap in time and correlations are understated.

7. **Write the calendar record** (Output) and hand the expected-session
   list to the skill that asked for it.

**Stop and ask when:** the user's question ("was it open?") needs a
definite answer and only an inferred calendar is available: give the
inference, label it, and say how to confirm it.

## Methods and decision criteria

| Decision | Rule |
|---|---|
| Expected trading weekdays | From market type, unless the calendar says otherwise |
| Inferred holiday | Weekday missing in all instruments of the same exchange; still *Estimated* |
| Periods per year | Actual count of sessions in the data per full year, or the stated convention with the difference shown |
| Session assignment of overnight trading | By the exchange's rule if known; otherwise state the rule used |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Labels: *User-provided*, *Retrieved* (source, access date), *Estimated*
  (inferred), *Unavailable*.
- Never state that a specific date was a holiday from memory alone; give it
  as *Estimated* with the evidence, or cite a source.
- Calendars change over time (new holidays, changed hours). Apply the
  calendar that was in force on each date, and say if only a current
  calendar was available.

## Output

1. **Calendar record** (table per instrument): market type, timezone,
   regular session times, extended sessions included or not, day boundary
   for continuous markets, calendar source and label.
2. **Non-trading dates** in the period: date, reason if known, label.
3. **Early closes and unscheduled closures**, if known.
4. **Sessions per year** in the period, and the annualization convention
   recommended.
5. **Cross-market timing notes**, if several markets.

## Limitations and failure conditions

- An inferred calendar cannot tell a holiday from a gap shared by all
  instruments of one source.
- Session times and holidays change; a current schedule applied to old data
  can be wrong.
- Extended-hours data may or may not be included by a provider; volume and
  range comparisons break when it changes.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `missing-data-analysis`, `timestamp-integrity`,
  `multi-timeframe-data`, `data-quality-audit`
