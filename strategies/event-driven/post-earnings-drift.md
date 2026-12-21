# Post-earnings drift

| Field | Value |
|---|---|
| ID | post-earnings-drift |
| Family | event-driven |
| Version | 0.1.1 |
| Status | Defined |
| Last reviewed | 2026-12-20 |

> **Status meaning.** *Defined*: rules written, not tested. *Under
> research*: testing in progress, see linked evidence. *Rejected*: failed
> validation, kept for the record. No status means "proven". Inclusion in
> this catalogue says nothing about profitability.

## Market hypothesis

Investors may under-react to earnings news, so prices keep moving in the
direction of a large surprise for several weeks. **Falsified if** returns
after the entry date do not rise with the size of the surprise out of sample.

## Scope

| Item | Value |
|---|---|
| Asset classes | Listed equities with regular earnings reports |
| Bar frequency | Daily, triggered by events |
| Typical holding period | Up to one quarter |
| Universe | Point-in-time, liquid names |

## Required data

| Data | Frequency | Notes |
|---|---|---|
| Earnings per share, as first reported | Quarterly | Adjust old figures for splits only; never use restated values |
| Announcement date **and time** | Event | Before open, during, or after close |
| Total-return prices and a market index | Daily | With delistings |

## Signal rules

Surprise: SUE = (EPS(q) − EPS(q−4)) / s, where s is the standard deviation of
the same seasonal difference over the previous eight quarters (excluding q).
Skip the name if s = 0 or any quarter is missing.

**Reaction session A:** the announcement day if released before the open;
otherwise the next session. If the time is unknown, use the session after the
announcement date. Abnormal return AR = stock return − index return on
session A, close to close.

**Entry (long):** at the close of session A, SUE ≥ u and AR > 0.
**Entry (short):** not used in this version.
**Exit (first that occurs):** `hold` sessions after entry; or the close before
the next scheduled announcement.
**Signal timing:** known at the close of session A; earliest execution is the
open of session A+1.

## Position sizing

Equal slots: 1 / `slots` of equity per event.

## Portfolio constraints

50 slots; at most 20% of equity per sector; when full, new events are skipped
in order of arrival (highest SUE first within a day); no leverage.

## Risk controls

- Announcements cluster in a few weeks: cap new entries at 20% of equity per
  day.
- Exit before the next report, so a second surprise is not held by accident.

## Parameters

| Parameter | Meaning | Default | Research range | Notes |
|---|---|---|---|---|
| u | Surprise threshold | 1.5 | 1.0-2.5, step 0.5 | |
| hold | Sessions held | 60 | 20-60, step 10 | |
| AR filter | Market agrees | AR > 0 | On / off | Report both |

## Execution assumptions

[Shared conventions](../README.md#shared-conventions) apply. Cost figures are
*Estimated* placeholders: replace them with your own.

| Item | Assumption |
|---|---|
| Order type and timing | Market order at the earliest execution time stated under Signal rules |
| Fees (per side) | 5 bps |
| Slippage and spread (per side) | 15 bps; spreads widen around reports |
| Liquidity | Order ≤ 2% of 20-day average daily volume |
| Rebalancing | None; entries and exits by event |

## Expected market regimes

Better: many names with limited analyst coverage and calm markets. Worse:
market-wide shocks that swamp company news.

## Known weaknesses and failure conditions

- Announcement times are often missing or wrong in data files; one day's
  error captures the jump itself and creates a false profit.
- The published effect has been widely studied and may have shrunk in large
  companies.
- Overlapping holding periods make trades dependent: the effective sample
  is smaller than the trade count.

## Benchmarks

- Equal-weighted universe, or the index, at the same exposure dates.
- The same rule on reports with small surprises (|SUE| < 0.5).

## Validation requirements

Before Status can move past *Defined*:

- [ ] Data audited (skill `data-quality-audit`).
- [ ] Out-of-sample or walk-forward test with stated split.
- [ ] Costs and slippage included at stated levels, plus a higher-cost case.
- [ ] Parameter sensitivity across the research range.
- [ ] Results compared with the benchmarks.
- [ ] Independent audit of the backtest.
- [ ] Announcement times checked against primary sources on a sample.
- [ ] Average path of abnormal returns after entry, for all SUE groups.
- [ ] Standard errors adjusted for overlapping events.

## Example configuration

Defaults. *Synthetic:* EPS 1.10 against 0.92 a year earlier; s = 0.10 → SUE =
0.18 / 0.10 = 1.8 ≥ 1.5. Released after Tuesday's close → session A is Wednesday;
stock +4.0%, index +0.5% → AR = +3.5% > 0 → buy at Thursday's open, exit no
later than 60 sessions after that.

## Related

- Skills: `earnings-event-research`, `timestamp-integrity`, `data-provenance-freshness`, `strategy-family-research`
- Rule conventions: [strategies/README.md](../README.md#shared-conventions)
- Background on the hypothesis (not evidence for these exact rules):
  - Bernard, V. and Thomas, J. (1989). "Post-Earnings-Announcement Drift: Delayed Price Response or Risk Premium?" *Journal of Accounting Research*, 27, 1-36.
