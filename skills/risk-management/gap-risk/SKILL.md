---
name: gap-risk
description: Assesses gap risk - the chance that a price jumps past a stop or limit with no chance to trade in between - from overnight and weekend gaps, scheduled events (earnings, economic releases, central-bank decisions), trading halts and market closures, measuring the historical gap distribution of an instrument, the loss beyond the stop at stated gap sizes, and the portfolio's exposure to positions held through known event dates. Use when a user asks "what if it gaps through my stop?", "should I hold through earnings?", "how big are overnight gaps in this stock?", "what is my weekend risk?" or "which positions have events this week?". Not for setting the stop or size (position-sizing), intraday slippage on normal fills (slippage-spread-modelling) or event scenario mapping (event-impact-scenarios).
license: MIT
metadata:
  version: "0.1.1"
---

# Gap Risk

Produces a **gap-risk report**: how large and how frequent gaps have been
for each position, which positions are held through known events, and the
loss beyond each stop if a gap of a stated size occurs. A stop order becomes
a market order once triggered; in a gap it fills at the next available
price, which may be far worse.

**Never broken:** a stop is never described as limiting loss to the stop
distance. Every planned loss is shown with a gap loss beside it.

## When to use

- Before holding positions overnight, over weekends or through events.
- Reviewing stops for realism.
- Listing a portfolio's event calendar exposure.

## When not to use

- Choosing stop and size → `position-sizing` (it uses this skill's gap
  sizes).
- Normal execution costs → `slippage-spread-modelling`.
- Mapping outcomes of a coming event → `event-impact-scenarios`.

## Inputs

### Required

| Input | If missing |
|---|---|
| Positions with size, entry or current price, and stop (if any) | Stop and ask |
| Daily OHLC history for each instrument | Ask; else use stated hypothetical gaps only |

### Optional

| Input | What it improves |
|---|---|
| Event calendar (earnings dates, releases, meetings), dated and sourced | Event exposure |
| Intraday data | Halts and fast moves within the day |
| Options implied moves around events | Market estimate of event gap size |

### Data requirements and alternatives

- **Code or spreadsheet:** gap series O(t) ÷ C(t−1) − 1 and its percentiles.
- **No code:** use the largest few gaps visible in supplied data, or
  hypothetical gaps.
- **No browsing:** event dates must be supplied; otherwise *Event calendar
  unavailable*.
- Use adjusted prices; unadjusted splits look like huge gaps.
- **No file access:** the user pastes positions, stops and dated open and
  close prices.

## Workflow

1. **Compute gaps:** open versus previous close for each day; separate
   weekend and holiday gaps, and event-day gaps if dates are known.
2. **Summarise** the distribution: frequency of gaps beyond 2%, 5% and 10%;
   the 95th and 99th percentile; the largest.
3. **Check stops:** for each position, the gap size needed to jump the stop,
   and how often a gap at least that large (against the position) occurred.
4. **Loss beyond the stop** at stated gap sizes (Methods).
5. **Event exposure:** list positions held through known events in the
   horizon; for each, the implied or historical event-day move.
6. **Aggregate:** total portfolio loss if all event positions gap at their
   historical 95th percentile together (an assumption, labelled).
7. **Report** with the alternatives the user may consider (smaller size,
   no holding through the event, options hedges) as options, not advice.

**Stop and ask the user when:** prices are unadjusted around corporate
actions, or the event calendar source is unknown.

## Methods and decision criteria

```text
Gap_t = O_t ÷ C_{t−1} − 1
Fill in a gap (long position, stop S, open O < S): fill ≈ O   (worse if no liquidity at the open)
Loss beyond stop = shares × (S − O) × multiplier
Event gap estimate = implied move (straddle ÷ price) or historical event-day |return|
```

*Synthetic:* long 200 shares, close 50.00, stop 47.00. Opening gap −12% to
44.00: fill about 44.00; planned loss 600, actual 1,200. Historical data
shows 3 gaps of −6% or worse in 750 sessions (0.4% of days), all on earnings
days.

| Reading | Rule (default) | User can change? |
|---|---|---|
| Stop unreliable | Gaps larger than the stop distance in at least 1% of sessions | Yes |
| Event-heavy | More than 20% of portfolio risk in positions with an event in the horizon | Yes |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Gap history is a sample; the largest past gap is not the largest
  possible.
- Halts and closures (exchange outages, trading suspensions) can last days;
  note them where known.
- Options-implied moves include risk premiums.
- Alternatives are listed with their costs and are the user's choice.

## Output

1. **Summary:** positions with the largest gap exposure.
2. **Gap statistics** per instrument.
3. **Stop reliability** per position.
4. **Loss beyond stop** at stated gap sizes.
5. **Event calendar exposure.**
6. **Joint gap assumption** and total.
7. **Options for reducing gap risk; limitations.**

## Limitations and failure conditions

- Gap distributions are fat-tailed and change with market conditions.
- Event calendars change (dates moved, unscheduled announcements).
- Instruments with short histories give little evidence of their tails.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `position-sizing`, `earnings-event-research`,
  `event-impact-scenarios`, `liquidity-risk`, `corporate-action-adjustments`
