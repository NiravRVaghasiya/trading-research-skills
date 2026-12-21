---
name: data-normalization
description: Converts user-supplied market price data into a consistent standard layout - standard column names and types, sorted timestamps with a stated timezone, one symbol column, consistent price units and currency - as a new derived copy with a full transformation log, leaving the original untouched. Use when combining files or sources, before analysis that expects a standard schema, or when the user asks to clean up, reshape, convert units or reformat price data. Not for deciding how to fill missing data (missing-data-analysis), adjusting for splits and dividends (corporate-action-adjustments), or changing bar frequency (multi-timeframe-data).
license: MIT
metadata:
  version: "0.1.2"
---

# Data Normalization

Produces a **normalized copy** of a price dataset in a standard layout, plus
a **transformation log** that lets anyone trace every value back to the
original. Normalization makes data from different files and sources
comparable; done carelessly it quietly changes the data, so every step here
is explicit and reversible.

**Never broken:** the original data is never overwritten. Every change is
logged. Values are reformatted, not invented: no filling, smoothing or
adjusting happens in this skill.

## When to use

- Combining files from different sources, periods or symbols.
- A later skill or the user needs the standard schema.
- The user asks to "clean up", reshape, rename, convert units or convert
  timezones in price data.

## When not to use

- Filling or dropping missing values → `missing-data-analysis` decides;
  this skill applies only a treatment the user has chosen.
- Split, dividend or other corporate-action adjustment →
  `corporate-action-adjustments`.
- Daily to weekly, minute to hourly, etc. → `multi-timeframe-data`.
- Duplicate timestamps or timezone ambiguity not yet resolved →
  `timestamp-integrity` first.

## Inputs

### Required

| Input | If missing |
|---|---|
| The dataset | Stop and ask |
| A column mapping (from `market-data-inspection`, or confirmed here) | Build it first and confirm doubtful columns with the user |
| Target timezone choice | Default: keep the exchange's local time and also state the offset; ask if the user needs UTC |

### Optional

| Input | What it improves |
|---|---|
| Audit results (`data-quality-audit`) | Known problems are not mistaken for normalization errors |
| Currency conversion rates with their timestamps | Needed only if the user wants one currency |
| Desired output format (CSV, XLSX, Parquet, table in chat) | Matches what the user can open |

### Data requirements and alternatives

- **Can run code:** normalize in code, output the new file and the code
  used, so the step can be re-run.
- **No code execution:** for small tables, produce the normalized table
  directly and show the log. For large files, give the user step-by-step
  spreadsheet instructions (rename headers, convert units with a helper
  column, sort) and ask them to confirm the result. Do not claim a large
  file was normalized if it was not.
- **No file output:** present the normalized data as a table (small data)
  or provide the steps and the log only.
- **No file access:** the user pastes the header and a sample of rows; for
  more data, give the steps and the log only.
- **No browsing:** not needed; field meanings come from the user or the file's
  own header and notes.

## Workflow

1. **Confirm the starting point.** Profile and mapping available? Any
   unresolved Critical findings from an audit (e.g. unparseable or
   conflicting duplicate timestamps)? If so, resolve those first or record
   that they remain.

2. **Choose the target schema.** Use `references/standard-schema.md` unless
   the user needs a different one. Agree long vs wide layout. Default:
   long, one row per symbol per timestamp.

3. **Plan the transformations** and show the plan before applying it when
   any step changes values (units, currency, timezone). Typical steps:
   rename columns; set types; parse timestamps with the recorded format;
   attach or convert timezone; sort; reshape wide to long; convert minor to
   major currency units; add a `symbol` column when the file holds one
   instrument; add a `source` column when merging.

4. **Apply to a new copy.** Never modify the original.

5. **Log every step** in the log format in
   `references/standard-schema.md`: step, fields, rule, rows affected,
   reversible (yes/no), reason.

6. **Reconcile.** Compare original and normalized: row counts (explain any
   difference), first and last timestamp per symbol, and for a few sampled
   rows, original value → normalized value. Any unexplained difference is a
   defect: stop and fix it.

7. **Deliver** the normalized data (or instructions), the log and the
   reconciliation. Recommend re-running `data-quality-audit` on the result
   when it will be used for analysis.

**Stop and ask when:** a conversion needs information the user has not
given (currency rates, the source timezone); a mapping is uncertain; or the
plan would remove rows.

## Methods and decision criteria

| Decision | Rule |
|---|---|
| Timezone | Keep a timezone on every timestamp. Converting naive timestamps needs the source timezone: never assume it |
| Unit conversion | Only with a stated factor and reason (e.g. pence → pounds, ÷100). Apply to O, H, L, C and adjusted close; not to volume in shares |
| Currency conversion | Needs a rate per timestamp, taken at a time no later than the price it converts (e.g. same-day close for a daily close). One fixed rate for a whole history changes returns: allowed only if the user accepts it and it is logged |
| Duplicates | Exact duplicates may be removed as a logged step. Conflicting duplicates are not resolved here |
| Rounding | Keep source precision; do not round |
| Row removal | Only rows that are not data (repeated headers, blank lines, footers), each logged. Anything else needs the user's decision |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Label the output dataset *Derived* from the named original; keep labels
  of the source values (*User-provided*, *Retrieved*).
- Reconcile counts and samples after every run (step 6).
- Keep the original value available for any value that changed (e.g. a
  `close_original` column, or the log plus the untouched source file).
- Do not normalize away evidence: a 100× price jump is a finding for
  `data-quality-audit`, not something to fix silently by dividing.

## Output

1. **Normalized dataset** (file, table or instructions), labelled *Derived*.
2. **Transformation log** (table).
3. **Reconciliation:** row counts before and after with reasons, date
   ranges, sampled before→after values.
4. **Open items:** unresolved issues and decisions needed.

## Limitations and failure conditions

- Normalization cannot make inconsistent sources consistent: different
  closing conventions or adjustment methods remain and must be documented.
- Timezone conversion of naive timestamps is only as good as the stated
  source timezone.
- Currency conversion adds the rate's own data quality and timing risk.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `market-data-inspection`, `data-quality-audit`,
  `timestamp-integrity`, `missing-data-analysis`,
  `corporate-action-adjustments`, `multi-timeframe-data`
