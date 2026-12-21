---
name: market-data-inspection
description: Opens and inspects a user-supplied market data file or pasted table (CSV, Excel/XLSX, Parquet, JSON or similar) and produces a dataset profile - format, encoding, columns, types, row count, symbols, date range, likely frequency, timezone and adjustment status - plus a mapping of source columns to standard market-data fields. Changes nothing. Use as the first step whenever a user shares price, volume or other market time-series data, or asks "what is in this file?". Not for judging data quality in depth (use data-quality-audit), cleaning or reshaping data, or fetching data from the internet.
license: MIT
metadata:
  version: "0.1.2"
---

# Market Data Inspection

Produces a **dataset profile**: a short, factual description of what a
market data file contains and how its columns map to standard fields. Every
later skill depends on reading the data correctly, and most reading mistakes
(wrong delimiter, day/month swapped, milliseconds read as seconds, a price
column that is actually adjusted) are silent. This skill makes them visible
before any analysis.

This bundle supplies no market data. The user provides it.

**Never broken:** inspection does not change, re-save or "fix" the file.
Parsing choices are recorded so they can be checked.

## When to use

- A user shares a price, volume or other market time-series file or table.
- Before `data-quality-audit`, `data-normalization` or any analysis skill.
- The user is unsure what a file contains or where it came from.

## When not to use

- Checking data for errors in depth → `data-quality-audit`.
- Converting to a standard layout → `data-normalization`.
- Company financial statements → `financial-statement-analysis`.
- Downloading data: this skill works on what the user supplies.

## Inputs

### Required

| Input | If missing |
|---|---|
| The file, or pasted rows | Stop and ask for it |

### Optional

| Input | What it improves |
|---|---|
| What the user believes the data is (instrument, source, frequency) | Lets the profile confirm or contradict the belief |
| Source and download date | Starts the provenance record (see `data-provenance-freshness`) |
| Locale of the source (e.g. European number format) | Correct parsing of dates and decimals |

### Data requirements and alternatives

- **Can read the file directly:** inspect it in full.
- **Cannot read this format** (e.g. Parquet or XLSX without the right
  tools): say so plainly. Ask the user to export to CSV, or paste the header,
  the first 20 and last 20 rows, and the row count. Profile what was seen and
  mark everything else *Not seen*.
- **No code execution:** profile small files by reading them; for large
  files, ask the user for the row count, first and last dates and distinct
  symbols (a spreadsheet can give these) and record them as *User-provided*.
- **No browsing:** not needed; the skill works only on the supplied file or
  paste.

## Workflow

1. **Identify the format.** Note file type, and for text files the
   delimiter, decimal and thousands separators, encoding, header row and any
   preamble lines. For format-specific traps (Excel date serials, epoch
   units, nested JSON, Parquet timezones) see `references/file-formats.md`.

2. **Parse without guessing silently.** Read dates with an explicit format
   when it can be determined. If a date like `03/04/2025` could be either
   day-first or month-first, look for a value above 12 in each position to
   settle it; if nothing settles it, ask. Record every parsing choice.

3. **List the columns.** For each: name, inferred type, number of blanks,
   example values.

4. **Map columns to standard fields** (date/timestamp, open, high, low,
   close, adjusted close, volume, symbol, exchange, currency, and any extras
   such as VWAP or open interest). Use `references/column-synonyms.md`. Mark
   each mapping *Certain* (unambiguous name and values) or *Probable*
   (needs confirmation). Ask about any column that would change results if
   mapped wrongly, especially a single "Price" or "Close" column that might
   be adjusted.

5. **Describe the shape.** Long (one row per symbol per time) or wide (one
   column per symbol)? Count rows, distinct symbols, first and last
   timestamp per symbol.

6. **Infer frequency and timezone.** Frequency from the most common spacing
   between timestamps. Timezone from explicit offsets or metadata only;
   otherwise record *Unknown*, and note any clues (e.g. daily bars stamped
   at 05:00 can suggest a UTC conversion of a US close).

7. **Look for adjustment clues.** An adjusted-close column; a price that
   halves overnight with no change in an adjusted column; documentation from
   the user. Record *Adjusted*, *Unadjusted*, *Mixed* or *Unknown*.

8. **Write the profile** (Output). Recommend the next skill:
   usually `data-quality-audit`.

**Stop and ask when:** the date format is ambiguous; the file appears to
contain several instruments without a symbol column; or a price column's
meaning is unclear.

## Methods and decision criteria

| Decision | Rule |
|---|---|
| Frequency | Most common positive spacing between consecutive timestamps (per symbol). Daily data on weekday markets shows mostly 1-day and 3-day gaps |
| Epoch numbers | 10 digits ≈ seconds, 13 ≈ milliseconds, 16 ≈ microseconds since 1970-01-01 UTC, for present-day dates. Confirm by converting the first and last value |
| Day-first vs month-first | Settled only by a value above 12, or by the user |
| Mapping confidence | *Certain* only when both the name and the values fit (e.g. "High" ≥ "Low" on sampled rows) |

## Quality and risk controls

- Label every value: *User-provided*, *Retrieved* (source, access date),
  *Derived* (method shown), *Estimated* (reasoning shown), *Stale*,
  *Synthetic*, *Unavailable*. Rows or files not seen are *Not seen*.
- Report observations, not judgements. "Close fell 50% on 2024-06-10" is an
  observation; "a 2-for-1 split" is a hypothesis to check in
  `corporate-action-adjustments`.
- Do not claim the data is real-time, complete or from a particular vendor
  unless the user or the file says so.

## Output

1. **Profile table:** file name and format; parsing choices; row count;
   symbols; first and last timestamp; inferred frequency; timezone;
   adjustment status; source and download date if known. Each with a label.
2. **Column table:** source column, standard field, confidence, blanks,
   example values.
3. **Observations:** anything unusual noticed while reading.
4. **Not seen / not determined:** what could not be inspected and why.
5. **Questions for the user** and **recommended next step**.

## Limitations and failure conditions

- A profile describes the file, not whether its values are true.
- Inferred frequency and timezone can be wrong; they are labelled
  *Estimated* unless the file states them.
- Files the host cannot read can only be profiled from user excerpts.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `data-quality-audit`, `data-normalization`,
  `data-provenance-freshness`, `timestamp-integrity`
