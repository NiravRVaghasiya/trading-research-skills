# Building weekly bars and aligning them with daily decisions

| Field | Value |
|---|---|
| Demonstrates | Skill `multi-timeframe-data` 0.1.0 |
| Data | **Synthetic.** The daily file from [data-quality-audit-synthetic.md](data-quality-audit-synthetic.md), after the user's decisions below, adjusted as in [split-dividend-adjustment-synthetic.md](split-dividend-adjustment-synthetic.md) |
| Period and frequency | 14 daily bars → 3 weekly bars |
| Key assumptions | Weeks run Monday–Friday and are labelled by their last trading day; regular session only; decisions taken after the daily close |
| How figures were produced | Python script; one week re-checked by hand |
| Date written | 2026-12-20 |

> This example shows a method. It is not evidence that any strategy or
> security will perform well.

## Scenario

"I want a weekly trend filter for my daily strategy. Build weekly bars and
tell me which weekly bar each day may use."

## Input data

The user's decisions after the audit (all synthetic):

- Duplicate 2026-01-08: keep the close 102.70 (re-download agreed).
- 2026-01-15 high: re-downloaded value 105.00 replaces 104.50.
- 2026-01-13: left missing (cause unknown).
- Split and dividend adjustment applied (factors from the previous example);
  volume before the split multiplied by 2.

Adjusted daily bars (*Derived*):

| Date | Open | High | Low | Close | Volume |
|---|---|---|---|---|---|
| 2026-01-05 | 49.6248 | 50.3691 | 49.2278 | 50.1210 | 240,000 |
| 2026-01-06 | 50.1210 | 50.8158 | 49.8729 | 50.6173 | 220,000 |
| 2026-01-07 | 50.6173 | 51.0143 | 50.1706 | 50.4188 | 210,000 |
| 2026-01-08 | 50.4188 | 51.1135 | 50.3195 | 50.9646 | 260,000 |
| 2026-01-09 | 50.9646 | 51.3616 | 50.6669 | 51.2128 | 250,000 |
| 2026-01-12 | 51.2128 | 51.6594 | 50.9150 | 51.5601 | 236,000 |
| 2026-01-14 | 51.5601 | 51.9075 | 51.1135 | 51.7090 | 0 |
| 2026-01-15 | 51.7090 | 52.1060 | 51.3120 | 52.0068 | 242,000 |
| 2026-01-16 | 52.0068 | 52.4038 | 51.7586 | 52.1556 | 280,000 |
| 2026-01-19 | 52.3045 | 52.8008 | 51.7090 | 52.5030 | 290,000 |
| 2026-01-20 | 52.5030 | 52.9992 | 52.0068 | 52.7015 | 260,000 |
| 2026-01-21 | 52.7015 | 53.1977 | 52.3045 | 52.9000 | 255,000 |
| 2026-01-22 | 52.9500 | 53.6000 | 52.8000 | 53.4000 | 270,000 |
| 2026-01-23 | 53.4000 | 53.9000 | 53.1000 | 53.7000 | 265,000 |

## Walk-through

1. **Source checked:** daily session dates, one adjustment basis throughout,
   one known gap (2026-01-13).
2. **Periods:** calendar weeks Monday–Friday, labelled by the last trading
   day.
3. **Aggregation:** open = first open, high = max, low = min, close = last
   close, volume = sum.
4. **Completeness:** week of 12 January has 4 of 5 expected bars → flagged.
5. **Alignment:** as-of backward join on availability time (Friday's close).

**Hand check, week ending 2026-01-16:** open = 12 Jan open 51.2128; high =
max(51.6594, 51.9075, 52.1060, 52.4038) = 52.4038; low = min(50.9150,
51.1135, 51.3120, 51.7586) = 50.9150; close = 16 Jan close 52.1556; volume
= 236,000 + 0 + 242,000 + 280,000 = 758,000. ✓

## Output

**Weekly bars** (*Derived*)

| Week label | Open | High | Low | Close | Volume | Bars | Status |
|---|---|---|---|---|---|---|---|
| 2026-01-09 | 49.6248 | 51.3616 | 49.2278 | 51.2128 | 1,180,000 | 5/5 | Complete |
| 2026-01-16 | 51.2128 | 52.4038 | 50.9150 | 52.1556 | 758,000 | 4/5 | **Incomplete:** 2026-01-13 missing; high, low and volume may be understated |
| 2026-01-23 | 52.3045 | 53.9000 | 51.7090 | 53.7000 | 1,340,000 | 5/5 | Complete once 23 Jan close is final |

**Alignment rule:** each daily decision uses the latest weekly bar whose
Friday close was final at the decision time.

| Daily decision after the close of | Weekly bar it may use |
|---|---|
| Mon 2026-01-12 to Thu 2026-01-15 | Week ending 2026-01-09 |
| Fri 2026-01-16 | Week ending 2026-01-16 |
| Mon 2026-01-19 to Thu 2026-01-22 | Week ending 2026-01-16 (flagged incomplete) |
| Fri 2026-01-23 | Week ending 2026-01-23 |

**Build record:** source = adjusted synthetic daily bars above; regular
session; weeks Mon–Fri labelled by last trading day; adjustment basis split
and dividend (last event 2026-01-22).

## What to notice

- On Wednesday 21 January the "current week" bar does not exist yet. Using
  the 23 January weekly close then would be look-ahead.
- The missing Tuesday does not just remove a day: it can hide that week's
  true high or low, so the weekly bar carries a flag.
- Resampling was done on adjusted prices. Resampling unadjusted prices
  would have produced a week of 19–23 January containing no split jump,
  but a previous week roughly twice as high: a false 50% weekly fall.
