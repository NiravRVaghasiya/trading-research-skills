# Timestamp conventions

| Field | Value |
|---|---|
| Scope | How market data timestamps are commonly labelled, how to tell conventions apart, and how daylight saving creates errors |
| Used by | `timestamp-integrity` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

Conventions differ between providers and can change over time. Treat every
pattern below as a hypothesis to confirm with documentation or the user.

## Bar labelling

| Convention | Meaning of a 10:00 label on a 1-hour bar | Data available at |
|---|---|---|
| Bar start | Trades from 10:00 to 11:00 | 11:00 |
| Bar end | Trades from 09:00 to 10:00 | 10:00 |

**Telling them apart.** Take a market with a known session open, e.g. 09:30
local. With bar-start labels and 30-minute bars, the first bar of the day
is labelled 09:30. With bar-end labels it is labelled 10:00. The last bar of
the day shows the mirror image.

## Daily bars

| Stamp seen | Likely meaning | Check |
|---|---|---|
| Date only (2025-03-14) | Session date | Normal; timezone matters only when merging |
| Midnight UTC | Session date stored as a UTC date-time | Converting to a western timezone can move the date back one day |
| A fixed non-midnight time (e.g. 05:00 or 21:00 UTC) | Close time or session date converted between timezones | Ask; compare with the exchange close in UTC |
| Varies by an hour across the year | Local close converted to UTC across DST changes | Consistent with a real close time; confirm |

Markets that trade around the clock (many crypto venues, FX) need an
explicit "day" boundary: commonly 00:00 UTC for crypto, and 17:00 New York
time for spot FX. Providers differ; record the boundary used.

## Epoch timestamps

Seconds, milliseconds, microseconds or nanoseconds since 1970-01-01 00:00
UTC. For present-day dates these have about 10, 13, 16 and 19 digits.
Convert the first and last value and check they are plausible.

## Daylight saving

| Effect | What it looks like |
|---|---|
| Spring forward | One local hour does not exist; a gap appears in local-time intraday data, or session bars shift one hour in UTC |
| Fall back | One local hour happens twice; naive local timestamps repeat (duplicates that are not errors) |
| Different change dates across regions | For a few weeks each year the offset between two markets differs by an hour. Example: the United States changes on the second Sunday in March and first Sunday in November; the European Union on the last Sundays of March and October |

Store timestamps with an explicit offset or in UTC, and keep the exchange
timezone as metadata.

## Availability and revisions

| Data type | Value refers to | Available at |
|---|---|---|
| Trade bar | The bar's period | Bar end, plus provider delay |
| Daily close | Session date | After the closing process (auction) completes, plus delay |
| Settlement price (futures) | Session date | When the exchange publishes it, which can be after the close |
| Economic or revised series | Reference period | Release or revision time, not the reference date |

Backtests must index decisions by availability time, not reference time.
