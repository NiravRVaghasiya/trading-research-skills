# Data quality audit of a synthetic daily price file

| Field | Value |
|---|---|
| Demonstrates | Skill `data-quality-audit` 0.2.0 |
| Data | **Synthetic.** Made up for this example, with defects planted on purpose. Instrument "SYNTH" does not exist |
| Period and frequency | 15 daily rows, 2026-01-05 to 2026-01-23 |
| Key assumptions | Weekday-only market; no holiday list provided; prices in one currency |
| How figures were produced | Python script applying the check definitions in the skill's check catalogue; key counts re-checked by hand |
| Date written | 2026-12-20 |

> This example shows a method. It is not evidence that any strategy or
> security will perform well.

## Scenario

"Here is a daily price file for SYNTH. I want to backtest a daily strategy
on it. Is the data OK?"

## Input data

All values *Synthetic*. Columns as supplied: Date, Open, High, Low, Close,
Volume.

| Row | Date | Open | High | Low | Close | Volume |
|---|---|---|---|---|---|---|
| 2 | 2026-01-05 | 100.00 | 101.50 | 99.20 | 101.00 | 120000 |
| 3 | 2026-01-06 | 101.00 | 102.40 | 100.50 | 102.00 | 110000 |
| 4 | 2026-01-07 | 102.00 | 102.80 | 101.10 | 101.60 | 105000 |
| 5 | 2026-01-08 | 101.60 | 103.00 | 101.40 | 102.70 | 130000 |
| 6 | 2026-01-08 | 101.60 | 103.00 | 101.40 | 102.90 | 130000 |
| 7 | 2026-01-09 | 102.70 | 103.50 | 102.10 | 103.20 | 125000 |
| 8 | 2026-01-12 | 103.20 | 104.10 | 102.60 | 103.90 | 118000 |
| 9 | 2026-01-14 | 103.90 | 104.60 | 103.00 | 104.20 | 0 |
| 10 | 2026-01-15 | 104.20 | 104.50 | 103.40 | 104.80 | 121000 |
| 11 | 2026-01-16 | 104.80 | 105.60 | 104.30 | 105.10 | 140000 |
| 12 | 2026-01-19 | 52.70 | 53.20 | 52.10 | 52.90 | 290000 |
| 13 | 2026-01-20 | 52.90 | 53.40 | 52.40 | 53.10 | 260000 |
| 14 | 2026-01-21 | 53.10 | 53.60 | 52.70 | 53.30 | 255000 |
| 15 | 2026-01-22 | 52.95 | 53.60 | 52.80 | 53.40 | 270000 |
| 16 | 2026-01-23 | 53.40 | 53.90 | 53.10 | 53.70 | 265000 |

## Walk-through

1. **Context.** Instrument SYNTH (*User-provided*); source, download date,
   currency and adjustment status *Unknown*; frequency daily (*Estimated*
   from spacing); intended use: daily backtest (*User-provided*).
2. **Structure.** 15 rows, 6 columns, all mapped with certainty (names and
   values fit). No symbol column; the user confirms one instrument.
3. **Original protected.** Dates parsed as ISO `YYYY-MM-DD`; nothing else
   changed.
4. **Calendar.** No holiday list: weekdays assumed (*Estimated*). Any
   holiday will therefore appear as a gap.
5. **Checks run** (results below).
6. **Investigation.**
   - The Jan 8 duplicates differ only in close (102.70 vs 102.90): a
     *conflicting* duplicate. S2 also fires on row 6 because a duplicate is
     "not later" than the row before; it is the same problem, not a sorting
     error.
   - Jan 19: close/previous close = 52.90 / 105.10 = 0.50333, within 2% of
     1/2. The open shows the same ratio (52.70 / 105.10 = 0.50143) and
     volume roughly doubles (140,000 → 290,000). Consistent with a
     *possible* 2-for-1 split; a crash of about 50% is also possible. Not
     confirmed.
   - Jan 15: high 104.50 is below the close 104.80. A one-row V1 failure is
     probably a data error, but its cause is unknown.
   - Jan 13 (a Tuesday) is missing: holiday or gap is unknown.
   - Jan 14 volume is 0 on a day with a price range: suspicious.
7. **Severity** set for a daily backtest (below).
8. **Remedies proposed**, none applied.
9. **Verdict:** Not fit.

## Output

**1. Summary.** SYNTH, 15 daily rows (*Synthetic*). **Verdict for a daily
backtest: Not fit.** Top issues: possible unadjusted 2-for-1 split on
2026-01-19 (would show as a −49.67% return); conflicting duplicate on
2026-01-08; invalid high on 2026-01-15.

**2. Dataset profile**

| Item | Value | Label |
|---|---|---|
| Instrument | SYNTH | User-provided |
| Source / download date | Unknown | Unavailable |
| Frequency | Daily, weekdays | Estimated |
| Timezone | Not stated; session dates only | Unavailable |
| Currency | Unknown | Unavailable |
| Adjustment status | Unknown; evidence of an unadjusted split | Estimated |
| Rows | 15 | Derived |
| First / last date | 2026-01-05 / 2026-01-23 | Derived |

**3. Column mapping:** Date→timestamp, Open→open, High→high, Low→low,
Close→close, Volume→volume. All *Certain*. No unmapped columns.

**4. Check results**

| ID | Check | Result | Rows | Severity | Examples | Note |
|---|---|---|---|---|---|---|
| S1 | Timestamps parse | Pass | 0 | — | — | |
| S2 | Time order | Flag | 1 | (see S3) | 2026-01-08 | Caused by the duplicate |
| S3 | Duplicate timestamps | Flag | 2 rows, 1 date | Critical | 2026-01-08 | Conflicting close |
| S4 | Mixed frequency | Pass | 0 | — | — | Spacing 1, 2 or 3 days |
| S5 | Timezone/DST | N/A | — | — | — | Daily session dates |
| C1 | Missing sessions | Flag | 1 | Major | 2026-01-13 | 1 of 15 expected sessions (6.67%), above the 0.5% Minor limit; may be a holiday |
| C2 | Blank values | Pass | 0 | — | — | |
| C3 | History coverage | Flag | — | Major | — | 15 sessions is far too short for a backtest |
| V1 | OHLC relationship | Flag | 1 (6.67%) | Critical (above 1% of rows) | 2026-01-15 | High < close |
| V2 | Non-positive price | Pass | 0 | — | — | |
| V3 | Negative volume | Pass | 0 | — | — | |
| V4 | Zero volume | Flag | 1 | Minor | 2026-01-14 | Price moved on a zero-volume day |
| P1 | Extreme return | Flag | 1 | Info → see P2 | 2026-01-19 | −49.67% |
| P2 | Possible split | Flag | 1 | Major until explained | 2026-01-19 | Ratio 0.50333 |
| P3 | Flat run | Pass | 0 | — | — | Longest run 1 |
| P4 | Volume spike | Not run | — | — | — | Needs 20 prior rows; only 15 exist |
| P5 | Bar on closed day | Pass | 0 | — | — | |
| A1 | Adjusted ratio | Not run | — | — | — | No adjusted column |
| A2 | Mixed units | Pass | 0 | — | — | No 100× shift; currency unknown |
| A3 | Multiple instruments | Pass | — | — | — | User confirmed one instrument |
| B1 | Timestamp convention | Pass | — | — | — | Session dates; daily close known after the close |
| B3 | Survivorship | N/A | — | — | — | Single instrument |
| B4 | Source and freshness | Flag | — | Info | — | Source unknown |

**5. Findings.** As in walk-through step 6.

**6. Proposed remedies (not applied)**

| Finding | Options |
|---|---|
| Possible split 2026-01-19 | (a) Confirm with the user or issuer; if confirmed, build an adjusted series with `corporate-action-adjustments`. (b) If not a split, keep as a real move and document it |
| Conflicting duplicate 2026-01-08 | (a) Re-download and compare. (b) Keep one row by a rule the user approves. (c) Exclude the date |
| Invalid high 2026-01-15 | (a) Re-download. (b) Exclude the row's high and low from range-based calculations |
| Short history | Obtain a longer history before any backtest |

**7. Bias and provenance risks.** Unknown source and adjustment basis. No
survivorship issue for a single instrument. Daily close usable only after
the session ends.

**8. Coverage and method.** All checks computed with a script implementing
the catalogue definitions; S3, V1 and P2 re-checked by hand. P4 and A1 not
run (reasons above). Inferred weekday calendar.

**9. Questions for the user.** Was there a 2-for-1 split on 2026-01-19? Was
2026-01-13 a holiday? Which close is right for 2026-01-08?

## What to notice

- One problem (the duplicate) set off two checks. Investigating flags
  before counting them avoids double-reporting.
- The split check did not say "split". It said the data is consistent with
  one, and showed the evidence.
- Severity started from the catalogue defaults, then considered the use:
  zero volume (V4) stays Minor because this backtest uses prices only; for
  a volume-based strategy it would be raised.
- A clean audit would still not have made 15 rows enough for a backtest.

The example continues in
[split-dividend-adjustment-synthetic.md](split-dividend-adjustment-synthetic.md).
