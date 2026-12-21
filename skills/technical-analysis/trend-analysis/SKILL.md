---
name: trend-analysis
description: Assesses whether an instrument is trending, in which direction and how strongly, using moving averages (simple and exponential, slopes, price position, crossovers), ADX and directional movement (+DI/-DI), and swing structure, with explicit parameters, warm-up handling and look-ahead controls. Produces a trend assessment with evidence and stated uncertainty, not a buy or sell signal. Use when a user asks "is this trending?", "what is the trend on the weekly chart?", about moving averages, golden or death crosses, ADX or DMI. Not for momentum oscillators (momentum-analysis), trading-rule design (strategy-research) or pattern-based structure (market-structure-analysis).
license: MIT
metadata:
  version: "0.2.1"
---

# Trend Analysis

Produces a **trend assessment**: direction (up, down, sideways), strength
(strong, moderate, weak or none) and maturity, with the indicator evidence
behind it. Trend is the most common context for other technical readings:
an "overbought" momentum reading means something different in a strong
uptrend than in a range.

**Never broken:** a trend assessment describes the past and present; it is
not a forecast or a trade instruction.

## When to use

- "Is X trending?", "What's the trend on the daily/weekly?"
- Questions about moving averages, crossovers, ADX or DMI.
- Context for momentum, volatility or support/resistance work.

## When not to use

- Speed of moves, overbought/oversold → `momentum-analysis`.
- Higher highs and lower lows as structure → `market-structure-analysis`
  (this skill may use its result).
- Testing a crossover rule → strategy-research and backtesting skills.

## Inputs

### Required

| Input | If missing |
|---|---|
| OHLC bars, adjusted for splits | Stop and ask; closes only allow MAs but not ADX |
| Timeframe | Use the data's frequency |

### Optional

| Input | What it improves |
|---|---|
| User's preferred MA lengths or tool | Matches what they see |
| A benchmark or sector series | Trend of the ratio instrument ÷ benchmark (relative trend) |

### Data requirements and alternatives

- At least 200 bars for a 200-period MA; about 250+ bars for a stable
  ADX(14).
- **Can run code or a spreadsheet:** compute everything there.
  Spreadsheet: SMA `=AVERAGE(E2:E21)` copied down; EMA with the recursion
  in `references/moving-averages.md`.
- **Neither:** short SMAs can be computed by hand and shown; long MAs and
  ADX cannot be done reliably by hand: say so and give the steps.
- **No file access:** the user pastes open, high, low and close bars; state
  how many bars were supplied and which readings that rules out.
- **No browsing:** not needed; the skill reads only the supplied bars. Never
  quote a current price or indicator value from memory.

## Workflow

1. **Check inputs:** adjusted prices, data audited, last bar complete or not.
2. **Moving averages** (`references/moving-averages.md`): compute a short
   and a long MA suited to the timeframe (defaults: 20 and 50 for swing
   analysis; 50 and 200 for long-term). Record price vs each MA, MA order,
   and each MA's slope over a stated lookback (e.g. 10-bar change in %).
3. **ADX and DMI** (`references/adx-dmi.md`): compute ADX(14), +DI, −DI.
   ADX gives strength regardless of direction; the DI comparison gives
   direction.
4. **Swing check:** are recent confirmed swing highs and lows rising,
   falling or mixed? (Use `market-structure-analysis` for rigour.)
5. **Classify** with the decision table below; where evidence conflicts,
   say so and choose "unclear" rather than forcing a label.
6. **Maturity:** how long has the current classification held, and how far
   is price from the long MA in ATR or % terms (stretched or not)?
7. **Report** (Output).

**Stop and ask the user when:** there are fewer bars than the long MA plus its
slope lookback; prices are unadjusted across a split or dividend; or the
evidence conflicts and the user needs a single label (report *unclear* and ask
what the label will be used for).

## Methods and decision criteria

| Evidence | Up | Down | Sideways / unclear |
|---|---|---|---|
| Price vs long MA | Above | Below | Crossing repeatedly |
| Long MA slope | Rising | Falling | Near flat |
| Short vs long MA | Short above | Short below | Intertwined |
| +DI vs −DI | +DI higher | −DI higher | Alternating |
| ADX (strength, convention) | — | — | Below ~20 suggests weak or no trend; above ~25 suggests a trend; these are conventions to be checked per instrument |

Call a trend **strong** only when direction evidence agrees and ADX is
elevated and rising; **moderate** when direction agrees but ADX is middling
or falling; **weak/none** otherwise.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Report parameters, MA type and price field with every value.
- Crossovers are evaluated on closed bars only; the cross date is the bar
  where it was first observable.
- MAs lag: a crossover confirms a move that has already happened. Say this
  when reporting crossovers.
- Different lengths give different answers; if the conclusion changes with
  a nearby parameter (e.g. 45 vs 50), say it is parameter-sensitive.
- Thresholds are conventions; say so.

## Output

1. **Trend assessment:** direction, strength, maturity, timeframe, data end.
2. **Evidence table:** indicator, specification, value, reading.
3. **Conflicts and sensitivity.**
4. **What would change the assessment** (e.g. a close below the 50-period
   MA with ADX falling).
5. **Limitations.**

## Limitations and failure conditions

- In sideways markets MAs whipsaw and crossovers produce repeated false
  signals.
- ADX rises in strong declines as well as rises; it never gives direction.
- Trend labels depend on timeframe: a daily downtrend can sit inside a
  weekly uptrend (see `multi-timeframe-analysis`).

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `technical-indicator-analysis`, `market-structure-analysis`,
  `momentum-analysis`, `multi-timeframe-analysis`
