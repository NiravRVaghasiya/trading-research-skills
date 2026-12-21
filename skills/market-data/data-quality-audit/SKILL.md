---
name: data-quality-audit
description: Audits a user-supplied market price dataset (OHLCV bars from CSV, Excel, Parquet, JSON or a pasted table) for missing sessions, duplicate or out-of-order timestamps, invalid open-high-low-close values, non-positive or implausible prices, volume problems, unexplained jumps, possible unadjusted splits, mixed units and look-ahead or survivorship risks. Reports every finding with severity and a fitness-for-use verdict, and never changes the data. Use before computing indicators, statistics or backtests from price data, when combining or refreshing data sources, or when results look suspicious. Not for downloading data, automatically cleaning or filling data, tick or order-book data, or company financial statements.
license: MIT
metadata:
  version: "0.2.3"
---

# Data Quality Audit

Produces an audit report on a price dataset: what the data is, which checks
passed, which failed, how serious each problem is, what could be done about
it, and whether the data is fit for the user's intended use. Bad data is the
most common hidden cause of misleading indicators and backtests, and it is
cheap to catch before analysis starts.

**Rule that is never broken:** the audit reads the data and reports. It does
not repair, fill, drop, re-sort or overwrite anything unless the user
explicitly asks, and then only in a new, labelled copy with a change log.

## When to use

- A user shares a price file and wants to analyse or backtest with it.
- Data from two sources, or an old and a refreshed download, will be combined.
- An indicator, return or backtest result looks too good, too bad or odd.
- Another skill or role needs a data check before it starts.

## When not to use

- Getting or downloading data. The user supplies it; this skill audits it.
- Cleaning or reshaping data → use `data-normalization`.
- Deep treatment of gaps, splits or session calendars → use
  `missing-data-analysis`, `corporate-action-adjustments` or
  `market-calendar-sessions`. This skill flags those issues; those
  skills resolve them.
- Tick, quote or order-book data. Some checks here apply, but the audit is
  designed for bars (one row per period). Say so if asked.
- Company financial statements → use `financial-statement-analysis`.

## Inputs

### Required

| Input | Why it is needed | If missing |
|---|---|---|
| The dataset (file, or pasted rows) | It is what is audited | Stop and ask for it |
| A timestamp or date field | Almost every check depends on time order | Stop: without time the data cannot be audited as a price series |
| At least one price field | Price checks | Audit only what exists and say so |
| Intended use (e.g. daily backtest, weekly chart review) | Severity and the verdict depend on it | Ask once; if still unknown, assume "daily-frequency research" and state that assumption |

### Optional

| Input | What it improves |
|---|---|
| Instrument, exchange and currency | Correct calendar, units and plausibility thresholds |
| Source and download date | Provenance and freshness assessment |
| Frequency and timezone | Gap detection; intraday session checks |
| Adjusted or unadjusted? | Split and dividend checks |
| Exchange holiday list or trading calendar | Removes false "missing session" flags |
| Known splits, dividends, symbol changes | Explains jumps instead of flagging them |
| A second source for the same instrument | Cross-checks values against another source |
| Custom thresholds | Replaces the defaults in `references/check-catalogue.md` |

### Data requirements and alternatives

Fields recognised when present: date or timestamp, open, high, low, close,
adjusted close, volume, symbol, exchange, currency. None is assumed. Map the
actual column names to these fields in step 2.

- **No file access:** ask the user to paste the header, the first 20 rows,
  the last 20 rows, the row count, and any rows they suspect. Audit what was
  seen and state that unseen rows were not checked.
- **No code execution:** for up to about 50 rows, check row by row, show
  the work and say that manual checks can contain errors. For more, give the user the spreadsheet formulas in
  `references/check-catalogue.md`, ask them to report the counts and
  flagged rows, and audit from those results. Never estimate a count you
  did not compute.
- **No browsing:** not needed. Do not look up corporate actions or
  calendars unless the host can browse and the user agrees; otherwise list
  them as open questions.

## Workflow

1. **Record the context.** Write down instrument, source, download date,
   frequency, timezone, adjustment status, currency and intended use. Give
   each a data label (see Quality controls). Unknown is an acceptable answer;
   guessing is not.

2. **Inspect the structure without changing it.** If a profile from
   `market-data-inspection` exists, reuse it. Otherwise report row count, column
   names and types, first and last timestamp, and 3-5 sample rows. Map each
   column to a standard field and show the mapping. If a column's meaning is
   ambiguous (e.g. one column called "Price" next to "Adj"), ask.

3. **Protect the original.** Treat the source as read-only. If parsing is
   needed (e.g. text dates to dates), record it as a transformation in the
   report. If anything cannot be parsed, count and list those rows rather
   than dropping them.

4. **Infer or confirm the frequency and the expected sessions.** Use the
   user's calendar if given. Otherwise infer from the data (most common
   spacing; which weekdays appear) and label the result *Estimated*. Expect
   that an inferred calendar will report exchange holidays as missing.

5. **Run the checks** in `references/check-catalogue.md`, group by group:
   - S: structure (parsing, order, duplicates, mixed frequency or timezone)
   - C: completeness (missing sessions, blank values)
   - V: validity (OHLC relationships, non-positive prices, negative volume)
   - P: plausibility (extreme returns, possible splits, flat runs, volume
     spikes, bars on closed days)
   - A: adjustment and unit consistency
   - B: bias and provenance risks (look-ahead, survivorship, unknown source,
     staleness)
   - X: cross-source agreement (only when a second source was provided)

   For each check record: Pass, Flag, **Not run** with the reason, or N/A
   when the check does not apply to this data. Record
   the count of affected rows and up to five example timestamps.

6. **Investigate each flag before judging it.** A 50% one-day drop may be a
   2-for-1 split, a data error or a real crash. Look for supporting evidence
   inside the data (open also gapped? volume changed? adjusted close smooth
   across the date?) and from the user's notes. Describe a cause only as
   *possible* unless the user or a cited source confirms it. Never invent a
   corporate action, halt or news event.

7. **Rate severity** for each flagged check using the rules below and the
   intended use.

8. **Propose remedies; do not apply them.** For each Critical or Major
   finding give one to three options with their trade-offs (e.g. exclude the
   rows, re-download from source, apply a confirmed split factor, mark as
   missing and let the downstream skill handle it). Say which options need a
   user decision. Never recommend forward-filling prices for return or
   backtest calculations without stating that it creates artificial
   zero returns.

9. **Give the verdict** for the stated intended use (see Methods).

10. **Write the report** in the Output structure. If the user then asks for
    fixes, create a new derived copy, list every change (row, field, old
    value, new value, reason), and keep the original untouched. Re-run this
    audit on the new copy before it is used.

**Stop and ask the user when:** no timestamp field can be identified; the
file seems to mix several instruments with no symbol column; column meanings
are ambiguous; or the intended use would change the verdict and is unknown.

## Methods and decision criteria

**Check definitions and default thresholds** are in
`references/check-catalogue.md`. Defaults are screening levels to find rows
worth looking at, not market facts. Tell the user they can change them.

**Severity**

| Severity | Meaning | Examples |
|---|---|---|
| Critical | Makes results for the intended use wrong or meaningless | Unparseable or unsorted timestamps used as-is; unadjusted split in a return series; high below low |
| Major | Materially biases results unless handled | Many missing sessions; duplicate bars; long flat runs; adjusted and unadjusted prices mixed |
| Minor | Small effect; disclose | A few missing sessions in a long history; occasional zero volume |
| Info | Context only | Inferred calendar; unknown download date |

Adjust the default severity to the intended use, and say when you did: a
single missing day barely matters for a monthly trend review but matters for
a daily backtest that trades that day.

**Verdict for the intended use**

| Verdict | When |
|---|---|
| Fit | No Critical or Major findings, and every check the intended use depends on was run |
| Fit with caveats | Major findings that have a remedy the user accepts or that do not affect the intended use; or only checks the use does not depend on were Not run. List each caveat |
| Not fit | Any Critical finding, or a Major finding that affects the intended use and has no accepted remedy |
| Cannot determine | A check the intended use depends on could not be run (e.g. only a sample was seen and the use needs the full series) |

The verdict is a judgement about this dataset and this use only. Do not
replace it with a numeric score.

## Quality and risk controls

- **Data labels.** Label every value in the report: *User-provided*,
  *Retrieved* (from a named source, with access date), *Derived* (computed,
  method shown), *Estimated* (judgement, reasoning shown), *Stale* (older
  than the use needs; date given), *Synthetic*, or *Unavailable*.
- **Coverage.** List every check as Pass, Flag or Not run. Never report
  "no issues" for a check that was not run, or for rows that were not seen.
- **Reproducibility.** State how each count was produced: code, spreadsheet
  formula or manual inspection. If code was run, include it or offer it.
- **Look-ahead.** Ask or infer whether timestamps mark the bar's open or
  close, and whether adjusted prices or revised values contain information
  that was not known on that date. Flag, do not assume.
- **Survivorship.** If the dataset is a list of instruments, ask how the
  list was chosen. A list of today's members applied to the past is a
  survivorship risk.
- **No silent changes, no invented causes, no invented data.**
- **Clean data is not evidence of anything about returns.** Say so if the
  user seems to read a clean audit as support for a strategy.

## Output

1. **Summary:** dataset in one line, verdict for the intended use, and the
   three most important findings.
2. **Dataset profile:** table of instrument, source, download date,
   frequency, timezone, currency, adjustment status, row count, first and
   last timestamp. Each with a data label.
3. **Column mapping:** source column → standard field, plus unmapped columns.
4. **Check results:** table with columns ID, Check, Result (Pass / Flag /
   Not run / N/A), Rows affected, Severity, Example timestamps, Note.
5. **Findings:** one short paragraph per Flag: what was seen, possible
   causes (marked as possible), and why it matters for the intended use.
6. **Proposed remedies (not applied):** per Critical or Major finding.
7. **Bias and provenance risks:** look-ahead, survivorship, source,
   freshness.
8. **Coverage and method:** what was checked and how, what was not and why,
   and any transformations made to read the data.
9. **Questions for the user:** only those whose answers would change the
   verdict.

## Limitations and failure conditions

- Without a second source, the audit finds internal inconsistencies only. A
  wrong but plausible price passes every check. Say this in the report.
- An inferred calendar is approximate; holidays and early closes will create
  false flags, and real missing days on irregular schedules can be missed.
- Intraday data: timezone and daylight-saving changes can create false gaps
  or duplicates. Report them as possible artefacts.
- Continuous futures contain roll jumps; crypto trades every day; some
  instruments have no volume. Adjust expectations and say which checks
  were adapted.
- Survivorship bias cannot be detected from one instrument's file; it can
  only be raised as a question.
- If only part of the data was seen, the verdict applies only to that part.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `market-data-inspection`, `data-normalization`,
  `missing-data-analysis`, `timestamp-integrity`,
  `corporate-action-adjustments`, `market-calendar-sessions`,
  `data-provenance-freshness`
- Role: `agents/data-quality-analyst/ROLE.md`
- Worked example: `examples/market-data/data-quality-audit-synthetic.md`
