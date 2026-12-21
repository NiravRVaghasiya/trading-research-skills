# Moving averages

| Field | Value |
|---|---|
| Scope | Simple and exponential moving averages, slope, price position and crossovers |
| Used by | `trend-analysis` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## What it measures

The average price over a trailing window: a smoothed estimate of the
prevailing price level, used to judge trend direction and how far price has
moved from it.

## Inputs and assumptions

Close prices (adjusted for splits; usually also dividends for long
histories). Equally spaced bars. Length n in bars, not days.

## Formula

```text
SMA(n, t) = (C(t) + C(t−1) + ... + C(t−n+1)) / n
EMA(n, t) = α × C(t) + (1 − α) × EMA(n, t−1),   α = 2 / (n + 1)
            seeded with SMA(n) at the n-th bar
Slope over k bars (%) = MA(t) / MA(t−k) − 1
Distance from MA (%) = C(t) / MA(t) − 1
```

Spreadsheet (closes in column E from row 2): SMA(20) in row 21:
`=AVERAGE(E2:E21)`. EMA(20): row 21 `=AVERAGE(E2:E21)`, row 22
`=(2/21)*E22+(1-2/21)*F21`, copied down.

## Interpretation

- Price above a rising MA: upward trend context; below a falling MA:
  downward.
- Short MA above long MA: recent prices higher than older ones.
- Crossover: the short MA crosses the long MA; a "golden cross" (50 over 200)
  and "death cross" (50 under 200) are names for one parameter choice, not
  special events.
- EMA reacts faster than an SMA of the same length; it also whipsaws more.

## Failure modes

- Whipsaw in ranges: repeated crossovers with no follow-through.
- Lag: an MA turns after the price has turned; by a crossover, much of the
  move is past.
- Single-bar outliers move an SMA twice: when they enter and when they
  leave the window.

## Timeframe and regime sensitivity

Length must suit the bar frequency: a 50-bar MA is about 10 weeks on daily
bars and about a year on weekly bars. In trending regimes MAs track well; in
mean-reverting regimes they mislead.

## Look-ahead and chart traps

- Use only closed bars; a crossover on an unfinished bar can disappear.
- Do not use centred MAs (which use future data) in any historical test.
- An MA plotted with an offset (shifted forward) on a chart is not the
  value known at that time.
