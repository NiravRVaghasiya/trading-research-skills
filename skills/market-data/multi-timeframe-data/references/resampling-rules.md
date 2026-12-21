# Resampling and alignment rules

| Field | Value |
|---|---|
| Scope | Period definitions for resampling bars, and how to join timeframes without look-ahead |
| Used by | `multi-timeframe-data` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## Period definitions

| Target | Default definition | Alternatives to state if used |
|---|---|---|
| Hourly from minutes | Clock hours in exchange time, or hours from the session open | Session-anchored hours (e.g. 09:30–10:30) differ from clock hours (09:00–10:00) |
| Daily from intraday | One trading session in exchange time; regular hours only | Including extended hours; UTC days for continuous markets |
| Weekly from daily | Trading days Monday–Friday of one calendar week; labelled by the last trading day in that week | Labelled by the week's Friday or Sunday date regardless of holidays |
| Monthly from daily | Trading days of one calendar month; labelled by the last trading day | Labelled by the calendar month-end date |

A short week (holiday) is still a complete week if every expected session is
present.

## Spreadsheet method (no code)

With daily data in A (date), B (open), C (high), D (low), E (close), F
(volume), rows sorted oldest first:

1. Period key in G. Weekly: `=A2-WEEKDAY(A2,3)` (the Monday of the week).
   Monthly: `=EOMONTH(A2,0)`.
2. For each distinct key: open = open on the first row with that key; high
   `=MAXIFS(C:C,G:G,key)`; low `=MINIFS(D:D,G:G,key)`; close = close on the
   last row with that key; volume `=SUMIFS(F:F,G:G,key)`; count of rows
   `=COUNTIF(G:G,key)`.
3. Compare each count with the expected sessions for that period.

## Alignment without look-ahead

Join each lower-timeframe row to the latest higher-timeframe bar that was
**available** at that row's decision time.

| Daily decision made at the close of... | Weekly bar that may be used (weeks end Friday) |
|---|---|
| Monday | Week ending the previous Friday |
| Wednesday | Week ending the previous Friday |
| Friday | The week ending that Friday, only if the decision is taken after Friday's close is final; otherwise the previous week |
| Next Monday | Week ending the previous Friday (the one just completed) |

General rule, in code terms: an "as-of backward" join on availability time
(period end + publication delay), never on the period's label or start.

**Common errors**
- Joining on the week's start date: Monday rows see that week's future
  close.
- Forward-filling a monthly value from the first of the month: the month's
  close is used for the whole month before it happened.
- Computing an indicator on the higher timeframe including the current
  incomplete bar, then using it intraday as though complete.
