---
name: technical-indicator-analysis
description: Computes technical indicators correctly and interprets a set of them together - choosing indicators that answer the user's question, stating parameters and smoothing methods, handling warm-up periods, avoiding look-ahead and repainting, checking calculations, recognising when several indicators measure the same thing, and writing a balanced technical summary that is never a buy or sell instruction. Use when a user asks for an indicator reading, a "technical view" built from several indicators, or a check of indicator values from a charting tool. Use the trend, momentum, volatility and volume analysis skills for the formulas and interpretation of each indicator family. Not for strategy rules (strategy-research) or backtests.
license: MIT
metadata:
  version: "0.1.3"
---

# Technical Indicator Analysis

Produces **verified indicator values** and a **technical summary** that
states what the indicators show, how much they agree, and what they cannot
tell. Indicators are deterministic transformations of past prices and
volume. They describe; they do not predict. Most indicator errors are
mechanical (wrong smoothing, too little history, using the current
unfinished bar) or interpretive (counting three versions of the same
momentum signal as three confirmations).

**Never broken:** an indicator reading is not a recommendation to buy or
sell, and no indicator value is reported that was not calculated.

## When to use

- "What do the indicators say about X?" or "Give me a technical view."
- Checking indicator values from a chart or another tool.
- Choosing which indicators suit a question.

## When not to use

- Formulas and interpretation of a single family → `trend-analysis`,
  `momentum-analysis`, `volatility-analysis`, `volume-analysis`.
- Turning readings into trading rules → strategy-research skills.
- Unchecked data → `data-quality-audit` first.

## Inputs

### Required

| Input | If missing |
|---|---|
| Price bars (OHLC; volume for volume indicators) with timestamps | Stop and ask |
| The question (trend? momentum? volatility? overall view?) | Ask; default to trend, momentum and volatility for an overall view |
| Timeframe | Use the data's frequency and say so |

### Optional

| Input | What it improves |
|---|---|
| Preferred parameters or charting tool | Values match what the user sees |
| Values the user already has | Lets the calculation be checked |
| Audit and adjustment status | Confidence in inputs |

### Data requirements and alternatives

- **History:** enough bars for every indicator to stabilise (see
  `references/calculation-pitfalls.md`); exponential and Wilder-smoothed
  indicators need several times their period.
- **Can run code or a spreadsheet:** compute all values there and show the
  method. This is the preferred path.
- **Neither:** compute by hand only what is feasible (e.g. a 5-bar average,
  one RSI step from given averages) and show each step. Otherwise say the
  indicator cannot be computed here, and offer the formula and spreadsheet
  steps. Never estimate an indicator value by eye or from memory.
- **No file access:** the user pastes the bars each indicator needs; state how
  many bars were supplied and which readings that rules out.
- **No browsing:** not needed; the skill reads only the supplied bars. Never
  quote a current price or indicator value from memory.

## Workflow

1. **Frame the question** and pick at most one or two indicators per
   family that answer it (Methods). More indicators add noise, not
   evidence.

2. **Check the inputs:** adjusted prices for split-affected history, no
   unresolved data defects, timestamp convention known.

3. **State the specification** of each indicator: formula variant,
   parameters, smoothing method, price field, seeding rule. Use the family
   skill's reference card.

4. **Compute**, discarding the warm-up period. Mark the latest bar
   *incomplete* if its period has not closed, and do not interpret it as
   final.

5. **Verify:** recompute one value by hand or by a second method; compare
   with user-supplied values and explain differences (usually smoothing or
   seeding; see the reference).

6. **Interpret each family** using its skill: what the value measures, its
   context (regime, timeframe), and its known failure modes.

7. **Combine** across families. Note agreement and disagreement. Count
   indicators from the same family as one piece of evidence.

8. **Write the summary** (Output) with limitations.

**Stop and ask when:** the user wants a trade recommendation (explain the
bundle's boundary and offer the analysis instead); or history is too short
for the requested indicators.

## Methods and decision criteria

| Family | Answers | Typical choice |
|---|---|---|
| Trend | Direction and strength of the prevailing move | Moving averages; ADX/DMI |
| Momentum | Speed of change; stretched conditions | RSI or Stochastic (not both); MACD or ROC |
| Volatility | Size of typical moves; expansion or contraction | ATR; Bollinger bandwidth |
| Volume | Participation; confirmation of price moves | Relative volume; OBV or MFI; VWAP intraday |

**Redundancy rule:** RSI, Stochastic, ROC and MACD are all functions of
recent price changes; they are highly correlated and do not independently
confirm each other.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Report parameters with every value: "RSI(14, Wilder) = 63.2", not
  "RSI = 63".
- Look-ahead: indicators use only bars that had closed at the evaluation
  time; channels and levels used as triggers exclude the current bar.
- Repainting: values that change after the fact (e.g. swing points confirmed
  later, centred moving averages) must be marked and not used as if known
  at the time.
- Avoid cherry-picking: if indicators were tried and dropped, say so.
- State that conventional thresholds (e.g. RSI 70/30) are conventions, not
  laws.

## Output

1. **Question, instrument, timeframe, data end time** (and whether the last
   bar is complete).
2. **Indicator table:** name, specification, value, recent change, label.
3. **Reading by family:** one or two sentences each, with context.
4. **Combined view:** agreement or conflict, and what would change it.
5. **Limitations:** data, warm-up, regime, and that this is not a trade
   signal.

## Limitations and failure conditions

- Indicators lag by construction; they summarise the past.
- The same indicator can read differently across tools because of smoothing
  and seeding; small differences are not errors.
- Readings that worked in one regime often fail in another (e.g.
  overbought readings persist in strong trends).

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `trend-analysis`, `momentum-analysis`, `volatility-analysis`,
  `volume-analysis`, `multi-timeframe-analysis`, `data-quality-audit`,
  `signal-evaluation`
- Worked example: `examples/technical-analysis/rsi-atr-donchian-synthetic.md`
