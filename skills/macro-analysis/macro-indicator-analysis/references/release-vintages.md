# Release dates, revisions and data vintages

| Field | Value |
|---|---|
| Scope | How macro data is published and revised, and how to build point-in-time history |
| Used by | `macro-indicator-analysis` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## Terms

| Term | Meaning |
|---|---|
| Reference period | The month or quarter the figure measures |
| Release date | When the figure was first published (date and, if known, time and time zone) |
| Vintage | The whole series as it stood on one date |
| First release | The value in the first vintage that contains that period |
| Latest vintage | The value in today's series, after all revisions so far |
| Benchmark revision | A periodic re-estimate against fuller data that can change years of history |

## Why it matters

A model tested on today's series uses values nobody had at the time. Growth
that was first reported as weak may now show as strong, and a recession
signal that looks clean today may have been invisible in real time. Results
built on the latest vintage overstate what was knowable.

## Typical patterns (check the agency's own calendar)

| Series type | Usual pattern, for example in the United States |
|---|---|
| Quarterly GDP | Advance estimate about a month after the quarter ends, then second and third estimates, then annual and comprehensive revisions |
| Monthly payrolls | First published early in the following month; the two previous months are revised in each release; annual benchmark revision |
| Consumer prices | Published around mid-month for the previous month; non-seasonally-adjusted index rarely revised; seasonal factors revised yearly |
| Unemployment rate | Monthly; seasonal factors revised yearly |
| Surveys (business, household) | Usually small or no revisions; released early |

Other countries differ: many euro-area series have a flash estimate followed
by a final one. Never assume a release lag; read it from the agency's
calendar or the user's data.

## Building a point-in-time series

1. For each decision date d, take the latest vintage published on or before
   d. Each period's value is what that vintage showed.
2. If only first releases are available, use "first release, available from
   its release date". This is the usual compromise.
3. If only the latest vintage exists, lag each value by the usual release
   delay **and** label the series *latest vintage, revision look-ahead
   remains*. Results from it are exploratory.

*Synthetic example:* a quarterly growth figure for Q1 was first published at
0.2% on 28 April and revised to 0.6% on 27 July. A rule run on 1 May must use
0.2%. Using 0.6% on 1 May is look-ahead.

## Sources of past vintages

Some public archives keep past vintages, for example the Federal Reserve Bank
of St. Louis's ALFRED archive and the Federal Reserve Bank of Philadelphia's
Real-Time Data Set for Macroeconomists for the United States. Availability
for other countries varies. They are optional; the user may supply vintages
instead.

## Background

- Croushore, D. and Stark, T. (2001). "A real-time data set for
  macroeconomists." *Journal of Econometrics*, 105(1), 111-130.

## Common mistakes

- Treating the reference period as the date the value was known.
- Downloading a series today and calling it "historical data as investors saw it".
- Ignoring that seasonal factors are revised too.
- Mixing the release time zone with the market's time zone.
