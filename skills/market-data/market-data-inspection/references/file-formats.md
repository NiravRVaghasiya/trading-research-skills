# File formats: reading traps

| Field | Value |
|---|---|
| Scope | Format-specific problems that silently corrupt market data when it is read. Not a tutorial on any software |
| Used by | `market-data-inspection` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

Not every assistant can read every format. When a format cannot be read,
say so and ask the user for a CSV export or pasted rows.

## CSV and other delimited text

| Trap | What happens | How to check |
|---|---|---|
| Delimiter | Semicolon or tab files read as one column | Count fields in the header and first rows |
| Decimal comma | In many European locales `1.234,56` means 1234.56; files often use `;` as delimiter | Look for commas inside numbers and `;` between fields |
| Thousands separators | `1,234` read as text, or as 1.234 | Check volume columns for separators |
| Encoding and byte-order mark | First column name gets invisible characters, so mapping fails | Inspect the first header name |
| Preamble lines | Title or disclaimer lines above the header | Look at the first 5 raw lines |
| Ambiguous dates | `03/04/2025` is 3 April or 4 March | Find a value above 12 in each position, or ask |
| Number-like codes | Codes such as `000001` lose leading zeros if read as numbers | Read symbol columns as text |

## Excel (XLSX, XLS)

| Trap | What happens | How to check |
|---|---|---|
| Date serials | Dates stored as numbers (days since a base date). Two systems exist: 1900 (default on Windows) and 1904 (older Mac files), 1,462 days apart | Convert the first and last value and compare with what the user expects |
| 1900 leap-year quirk | The 1900 system counts a non-existent 29 Feb 1900; only matters for dates before March 1900 | Ignore for modern data, mention if history is that old |
| Displayed vs stored values | Cells show rounded prices but store more digits, or the reverse | Read stored values, not formatted text |
| Several sheets | Data split across sheets, or a summary sheet read by mistake | List all sheet names |
| Auto-conversion | Values already changed by a spreadsheet before export (codes turned into dates, leading zeros dropped) | Ask the user how the file was produced |
| Formulas | Cells may hold formulas whose cached results are stale | Note it; prefer values |

## Parquet

| Trap | What happens | How to check |
|---|---|---|
| Needs a reader | Binary columnar format; cannot be read as text | If no tool can read it, ask for CSV |
| Timezone in type | Timestamps may be stored with a timezone or as "naive" local time | Read the column type and metadata |
| Time unit | Seconds, milliseconds, microseconds or nanoseconds | Check the declared unit; convert first and last value |
| Partitioned datasets | Data split across many files or folders (e.g. by date or symbol) | Ask whether the file is one part of a set |

## JSON

| Shape | Example | Note |
|---|---|---|
| Records | `[{"t": ..., "o": ..., "c": ...}, ...]` | One object per bar |
| Columns | `{"t": [...], "o": [...], "c": [...]}` | Arrays must have equal length; check |
| Nested | `{"symbol": "X", "bars": [...]}` | Record the path to the data and any metadata (symbol, currency, timezone) at the outer level |

Common traps: epoch timestamps in seconds vs milliseconds; numbers stored as
strings; short keys (`o`, `h`, `l`, `c`, `v`) whose meaning should be
confirmed from the source's documentation; error messages or rate-limit
notices saved in place of data.

## Pasted tables

Pasted text loses types and sometimes columns. Confirm the column count per
row, and treat the result as a sample unless the user says it is complete.
