# Strategy family cards

| Field | Value |
|---|---|
| Scope | Mechanism, raw-effect diagnostic, typical failure and alternative explanation for ten strategy families |
| Used by | `strategy-family-research` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

Read only the card you need. The "raw effect" is measured without stops,
filters or sizing. All returns are measured **after** the signal time, from
the first price at which a trade was possible. Mechanisms are hypotheses, not
established facts.

## Trend following

- **Mechanism:** slow reaction and gradual repositioning make moves persist.
- **Needs:** long history; several unrelated instruments.
- **Raw effect:** mean next-month return when the past 12-month excess return
  is positive, minus that when it is negative.
- **Also check:** share of total profit from the best few trades; result by
  decade.
- **Breaks in:** ranges and sharp reversals.
- **Obvious alternative:** being long a rising market. Compare with constant
  long exposure of the same average size.

## Momentum (single asset)

- **Mechanism:** as trend, over shorter horizons; continuation after pauses.
- **Needs:** daily closes, realistic costs (turnover is higher than trend).
- **Raw effect:** correlation between the past k-day and next h-day return,
  for a small set of (k, h) fixed in advance.
- **Breaks in:** choppy markets; high costs.
- **Obvious alternative:** positive drift. Subtract the unconditional mean
  return.

## Breakout

- **Mechanism:** leaving a range reveals new demand or supply and triggers
  waiting orders.
- **Needs:** clean highs and lows; correctly rolled futures.
- **Raw effect:** mean path of returns over 1-40 bars after a first close
  beyond the prior N-bar high, against random days in the same instrument.
- **Also check:** frequency of failed breaks (back inside within five bars).
- **Breaks in:** low-volatility ranges.
- **Obvious alternative:** trend. See whether a moving-average state explains
  the same trades.

## Mean reversion

- **Mechanism:** payment for supplying liquidity to urgent sellers or buyers.
- **Needs:** delisted names, event dates, accurate costs.
- **Raw effect:** mean return over the next 1-10 days by group of past-move
  size, each scaled by prior volatility.
- **Also check:** repeat with a one-day delay. If the effect disappears, it
  may be bid-ask bounce that cannot be traded.
- **Breaks in:** crashes and sustained trends.
- **Obvious alternative:** market rebound. Measure returns relative to the
  market.

## Volatility

- **Mechanism:** volatility clusters and can be forecast in part; average
  return may not rise with it.
- **Needs:** daily data including crises.
- **Raw effect:** (a) correlation of this month's and next month's realized
  volatility; (b) next-month mean return by volatility group.
- **Breaks in:** jumps from calm conditions.
- **Obvious alternative:** lower average exposure. Compare at equal average
  exposure.

## Volume flow

- **Mechanism:** heavy participation signals conviction; or, intraday, order
  imbalance is temporary.
- **Needs:** consistent volume; for intraday work, spreads.
- **Raw effect:** forward return by volume-condition group **within** groups
  of similar past price change.
- **Breaks in:** vendor changes, rebalance and expiry days.
- **Obvious alternative:** price alone. The volume condition must add
  something.

## Relative strength

- **Mechanism:** gradual spread of news; persistent flows into leaders.
- **Needs:** point-in-time universe with delisting returns.
- **Raw effect:** next-month return by rank group (fifths) of the 12-month
  return that skips the latest month; look for an orderly rise across groups,
  not only the extremes.
- **Also check:** turnover per month; sector concentration.
- **Breaks in:** sharp market rebounds.
- **Obvious alternative:** sector or market-beta tilt.

## Factor investing

- **Mechanism:** differs by factor: risk premium, behaviour or constraint.
- **Needs:** fundamentals as first reported, with publication dates.
- **Raw effect:** mean monthly spread between top and bottom groups for each
  factor alone, then the correlation between factor spreads.
- **Also check:** results with size and sector held constant.
- **Breaks in:** multi-year periods out of favour.
- **Obvious alternative:** a small-company or sector tilt; one factor carrying
  the composite.

## Market neutral

- **Mechanism:** relative mispricing corrects while common risk is hedged.
- **Needs:** synchronous prices, borrow cost and availability.
- **Raw effect:** for pairs, share of spreads that revert within the trading
  period **after** the selection period; for portfolios, return per unit of
  turnover.
- **Also check:** realized beta, sector and currency exposure.
- **Breaks in:** crowded unwinds, mergers, borrow recalls.
- **Obvious alternative:** hidden factor exposure; false pairs from testing
  many combinations.

## Event driven

- **Mechanism:** investors react slowly, or are forced to trade, around known
  events.
- **Needs:** accurate event date **and time**; the list of all events,
  including those that did not move the price.
- **Raw effect:** average cumulative abnormal return from the first tradable
  price after the event, by size of surprise.
- **Also check:** the same path **before** the event, which exposes wrong
  dates; clustering of events in time.
- **Breaks in:** market-wide shocks.
- **Obvious alternative:** the announcement jump itself, which was not
  tradable.

## Common mistakes

- Judging a family by one finished strategy.
- Counting daily observations of a 12-month signal as independent. Twenty
  years hold about 20 separate 12-month windows per instrument.
- Choosing the horizon that looks best, then reporting it as if it were the
  only one tried.
