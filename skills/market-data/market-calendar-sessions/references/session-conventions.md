# Session conventions by market type

| Field | Value |
|---|---|
| Scope | General session patterns used to reason about calendars. Not a holiday list and not a substitute for an exchange's official calendar |
| Used by | `market-calendar-sessions` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

Exchanges change hours and holidays. Before relying on any time below for a
specific date, confirm it with the exchange's published schedule.

## Market types

| Type | Typical pattern | Calendar issues |
|---|---|---|
| Cash equities on an exchange | One main session on weekdays, closed on national and exchange holidays; some markets have a midday break; pre- and post-market sessions may exist | Holidays, early closes, extended-hours data included or not |
| Exchange-traded futures | Often near-24-hour electronic trading on weekdays, with a daily maintenance break; a session that starts in the evening is usually assigned to the next trading date | Which date an overnight session belongs to; settlement time differs from last trade |
| Spot FX (over the counter) | Trades around the clock on weekdays; a common convention runs the week from Sunday about 17:00 to Friday 17:00 New York time, with the "day" ending at 17:00 New York | Day boundary differs by provider; thin trading around the weekly open |
| Crypto assets on most venues | Trade every day, around the clock | No holidays; day boundary is a convention (often 00:00 UTC); each venue has its own prices |
| Bonds and other OTC instruments | Dealer markets with conventional hours and their own holiday calendars | Prices may be evaluated or indicative, not traded |

## Examples of regular session hours

Widely published regular hours, stated in local exchange time. Verify for
the dates in question.

| Exchange | Regular session (local time) | Notes |
|---|---|---|
| New York Stock Exchange, Nasdaq | 09:30–16:00 US Eastern | Scheduled early closes (13:00) occur on some days around holidays |
| London Stock Exchange | 08:00–16:30 UK time | A closing auction follows continuous trading |

## Periods per year

| Market | Common convention | Note |
|---|---|---|
| US equities, daily | 252 | Actual counts vary by year, typically about 250–253 |
| Weekday markets in general | 250–260 | Depends on the holiday calendar |
| Markets open every day | 365 | Leap years have 366 |
| Weekly bars | 52 | Some years have 53 week-ends |
| Monthly bars | 12 | — |

Prefer the actual session count from the data; state the convention when
one is used.

## Asynchronous closes

Daily closes on different exchanges happen at different moments. A
"same-date" pair of returns from Tokyo and New York covers different hours,
so news after the Tokyo close appears in Tokyo's *next* return. Measured
same-day correlation is then too low and next-day correlation too high.
Remedies include using weekly returns or aligning by close time.
