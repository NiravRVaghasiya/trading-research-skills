# Strategies

A **strategy definition** states trading or investment rules precisely
enough that two people would test the same thing. It is not a skill and not a
recommendation. Inclusion here says nothing about profitability.

## Layout

`strategies/<family>/<strategy-id>.md`, one file per strategy.

Families: `trend-following`, `momentum`, `breakout`, `mean-reversion`,
`volatility`, `volume-flow`, `relative-strength`, `factor-investing`,
`market-neutral`, `event-driven`.

## Header block

Every strategy file starts with:

```markdown
# <Strategy name>

| Field | Value |
|---|---|
| ID | <strategy-id> |
| Family | <family> |
| Version | 0.1.0 |
| Status | Defined / Under research / Rejected |
```

**Status** reflects only recorded evidence. "Defined" means the rules are
written down and nothing more. A strategy is never marked as proven.

## Required sections

Market hypothesis; intended assets and timeframes; required data; entry
rules; exit rules; position sizing; risk controls; parameters with ranges;
execution assumptions; expected market regimes; known weaknesses and failure
conditions; benchmarks; validation requirements; a worked example or example
configuration.

Keep **signal rules**, **position sizing**, **portfolio constraints** and
**execution assumptions** in separate sections so each can be changed and
tested on its own.

Start from [authoring/strategy-template.md](../authoring/strategy-template.md).

## Shared conventions

Every definition uses these unless the file says otherwise. They are part of
the rules.

**Timing**
- Bar t is complete at its close. C(t), H(t), L(t), O(t) and V(t) are its
  values.
- A signal from bar t uses data up to and including close t, and is executed
  at the **next** open. No signal is filled at the price that created it.
- "Month-end" and "week-end" mean the last session of that period in the
  instrument's trading calendar.

**Prices**
- Signals use prices adjusted for splits and, where the holding period is
  long, distributions. Share counts and fees use the prices actually traded.
- Indicators follow the formulas in the technical-analysis skills: Wilder
  smoothing for RSI, ATR and ADX; EMA with α = 2 / (n + 1); values from the
  warm-up period are discarded.

**Positions**
- E(t) is total equity (cash plus positions) at close t. Units are rounded
  down. One position per instrument; signals in the same direction while in a
  position are ignored.
- Exits are processed before entries. If both occur for one instrument on one
  bar, the exit wins and there is no new entry on that bar.
- Uninvested money earns the stated cash rate, or zero if none is given.

**Fills**
- Missing open or trading halt: an entry is cancelled; an exit waits for the
  next available open. Log both.
- A stop checked on closes fills at the next open, which may be worse than
  the stop level.
- Positions open at the end of the data are valued at the last close and
  reported as open.

**Costs**
- Cost figures in the files are *Estimated* placeholders to make the rules
  complete. They are not quotes. 1 bp = 0.01%.

## Catalogue

All entries have status **Defined**: the rules are written and nothing has
been tested. The order carries no ranking.

| Family | Strategy | Direction | Decision frequency |
|---|---|---|---|
| trend-following | [Monthly trend filter](trend-following/monthly-trend-filter.md) | Long / cash | Monthly |
| trend-following | [Moving-average crossover](trend-following/sma-crossover.md) | Long / cash | Daily |
| trend-following | [Weekly trend, daily pullback](trend-following/weekly-trend-daily-pullback.md) | Long / cash | Daily with weekly filter |
| momentum | [Time-series momentum](momentum/time-series-momentum.md) | Long / short, or long / cash | Monthly |
| momentum | [MACD signal-line crossover](momentum/macd-signal-crossover.md) | Long / cash | Daily |
| relative-strength | [Cross-sectional relative strength](relative-strength/cross-sectional-relative-strength.md) | Long | Monthly |
| relative-strength | [Sector rotation](relative-strength/sector-rotation.md) | Long / cash | Monthly |
| breakout | [Donchian channel breakout](breakout/donchian-breakout.md) | Long / short, or long / cash | Daily |
| mean-reversion | [Short-term reversal](mean-reversion/short-term-reversal.md) | Long / cash | Daily |
| mean-reversion | [Bollinger Band reversion](mean-reversion/bollinger-band-reversion.md) | Long / cash | Daily |
| mean-reversion | [RSI pullback](mean-reversion/rsi-pullback.md) | Long / cash | Daily |
| volatility | [Volatility-managed exposure](volatility/volatility-managed-exposure.md) | Long, variable size | Weekly |
| volatility | [ATR channel with trailing stop](volatility/atr-channel-trailing-stop.md) | Long / cash | Daily |
| volume-flow | [Money-flow confirmation](volume-flow/money-flow-confirmation.md) | Long / cash | Daily |
| volume-flow | [Intraday VWAP reversion](volume-flow/intraday-vwap-reversion.md) | Long / short, flat overnight | 5 minutes |
| market-neutral | [Pairs spread reversion](market-neutral/pairs-spread-reversion.md) | Long / short | Daily |
| market-neutral | [Residual reversal (statistical arbitrage)](market-neutral/residual-reversal-stat-arb.md) | Long / short | Daily |
| market-neutral | [Beta-neutral low-beta](market-neutral/beta-neutral-low-beta.md) | Long / short | Monthly |
| factor-investing | [Multi-factor composite](factor-investing/multi-factor-composite.md) | Long | Quarterly |
| event-driven | [Post-earnings drift](event-driven/post-earnings-drift.md) | Long / cash | By event |

To research one of these, use the skills in `skills/strategy-research/`:
`strategy-family-research` for the underlying effect, `signal-evaluation` for
the entry rule, then `parameter-research` and
`strategy-robustness-assessment`.
