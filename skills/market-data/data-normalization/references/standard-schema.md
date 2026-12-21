# Standard schema and transformation log

| Field | Value |
|---|---|
| Scope | The default target layout for normalized bar data, and the format of the transformation log |
| Used by | `data-normalization` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## Standard bar schema (long layout)

One row per symbol per bar. Only `timestamp`, `symbol` and at least one
price field are required; include the others when the source has them.

| Column | Type | Meaning |
|---|---|---|
| `timestamp` | date or date-time **with timezone** | Bar label. State the convention in the dataset notes: bar start, bar end, or session date |
| `symbol` | text | Instrument identifier as given by the source; record the identifier type |
| `open` | decimal | First price of the bar |
| `high` | decimal | Highest price |
| `low` | decimal | Lowest price |
| `close` | decimal | Last price, or the settlement price if stated |
| `adj_close` | decimal | Adjusted close; state the adjustment basis |
| `volume` | decimal | Quantity traded; state the unit |
| `currency` | text, ISO 4217 code | Price currency in **major** units (e.g. GBP, not pence) |
| `source` | text | Where the row came from; required when merging sources |

Extra columns keep their original names in lower-case snake case (e.g.
`open_interest`, `vwap`).

**Dataset notes** travel with the data (a header block, sidecar file or the
report): timestamp convention, timezone, adjustment basis, volume unit,
identifier type, source and retrieval date, and the name of the original
file.

**Wide layout** (one column per symbol) is acceptable for a single field
such as closes for many symbols. Record which field it holds and keep the
same notes.

## Transformation log

One row per step, in order.

| # | Step | Fields | Rule | Rows affected | Reversible | Reason |
|---|---|---|---|---|---|---|
| 1 | Rename | all | `Date`→`timestamp`, `Close`→`close`, ... | all | Yes | Standard names |
| 2 | Parse timestamp | timestamp | format `%d/%m/%Y`, day-first confirmed by user | all | Yes | Text dates |
| 3 | Attach timezone | timestamp | Europe/London (stated by user) | all | Yes | Naive timestamps |
| 4 | Unit conversion | open, high, low, close | ÷100, GBX→GBP | all | Yes | Pence to pounds |
| 5 | Remove non-data rows | — | repeated header lines | 2 | Yes (rows listed) | Not data |

Rows removed or values changed are listed (row reference, old value, new
value) in an appendix or a separate file when there are many.
