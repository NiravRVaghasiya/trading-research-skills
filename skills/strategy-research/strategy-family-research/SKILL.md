---
name: strategy-family-research
description: Researches a family of trading strategies - trend following, momentum, breakout, mean reversion, volatility, volume flow, relative strength, factor investing, market neutral or event driven - by stating its mechanism, measuring whether the underlying effect exists in the user's data, running family-specific diagnostics, and choosing the simplest rule set worth specifying. Use when a user asks "does momentum work in this market?", "research mean reversion for ETFs", "trend or breakout for futures?" or wants to study a style before building a strategy. Not for exact rules (strategy-rule-specification), one signal's predictive power (signal-evaluation) or a full backtest.
license: MIT
metadata:
  version: "0.1.0"
---

# Strategy Family Research

Produces a **family research note**: whether the effect a family relies on is
visible in the user's market and data, how strong and stable it is, and which
simple variant, if any, deserves a full specification. Testing the raw effect
first avoids a common trap: tuning rules around an effect that is not there.

**Never broken:** a family's reputation is not evidence. Findings are reported
only for the data examined, and tests that were not run are listed as not
run.

## When to use

- "Does mean reversion exist in this set of ETFs?"
- Choosing a style that fits a market, horizon and cost level.
- Understanding what usually breaks strategies of a given type.

## When not to use

- The idea is not yet placed in a family → `strategy-ideation`.
- A specific signal's accuracy → `signal-evaluation`.
- Comparing finished strategies → `strategy-comparison`.

## Inputs

### Required

| Input | If missing |
|---|---|
| Family or style | Ask; or propose from horizon and market using the table in Methods |
| Market and instruments | Ask |
| Price history (and volume, fundamentals or event dates where the family needs them) | Deliver the research plan only, marked "not tested" |

### Optional

| Input | What it improves |
|---|---|
| Cost estimate per side | Whether the effect could be worth trading |
| Benchmark | Separates the effect from market exposure |
| Data already examined | Honest split between exploration and testing |

### Data requirements and alternatives

- Cross-sectional families (relative strength, factors, residual reversal)
  need many instruments with membership as known at the time.
- **Can run code or a spreadsheet:** compute the diagnostics there.
- **Neither:** give the plan, the formulas and a small hand calculation;
  state that the effect has not been measured.
- **No file access:** the user pastes a return table; large universes cannot
  be studied this way.
- **No browsing:** published findings are *User-provided* or unverified.

## Workflow

1. **Open only the card needed** in `references/family-cards.md`. Restate the
   mechanism and what must be true for it to work in this market.
2. **Check fitness:** horizon, data, shorting, turnover against cost. If it
   fails, say so before computing anything.
3. **Check the data:** audited, adjusted, synchronous where several
   instruments are compared, survivorship status known.
4. **Split the history:** an exploration part for this skill, and a reserved
   part that stays closed.
5. **Measure the raw effect** with the card's diagnostic, using no stops,
   filters or sizing. Report size, uncertainty and number of independent
   observations.
6. **Compare with costs:** average effect per trade against a round trip.
7. **Test stability:** by sub-period, by instrument, and in the regimes where
   the mechanism predicts it should weaken.
8. **Rule out the obvious alternative** named on the card (often plain market
   exposure).
9. **Recommend one** of: specify the simplest variant; gather more data;
   drop the family for this market.

**Stop and ask the user when:** the required data type is missing, or the
universe contains only instruments that exist today.

## Methods and decision criteria

| Horizon and market | Families to consider first |
|---|---|
| Intraday, very liquid | Volume flow (VWAP), only with measured spreads |
| Days, liquid equities | Mean reversion, event driven |
| Weeks to months, single assets | Trend following, momentum, breakout, volatility |
| Months, many securities | Relative strength, factor investing |
| Hedged, needs shorting | Market neutral |

This is a starting order, not a rule.

| Finding | Recommendation |
|---|---|
| Right sign, interval excludes zero, above costs, present in most sub-periods | Specify the simplest variant |
| Right sign, wide interval | Inconclusive: more data or more instruments |
| Present only in one sub-period, one instrument or before costs | Do not specify; record why |
| Wrong sign or near zero | Drop for this market; log it |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Data snooping: log every horizon, filter and universe examined.
- Look-ahead and survivorship checks from the card, marked passed, failed or
  not checked.
- Overlapping windows are dependent: use non-overlapping windows, or adjust
  standard errors.
- Never extend a finding to another market, period or cost level.

## Output

1. **Conclusion** in two sentences, with its confidence and scope.
2. **Mechanism and fitness** for this market.
3. **Raw-effect table:** horizon, effect, interval, independent n, effect ÷
   round-trip cost.
4. **Stability table:** by sub-period, instrument and regime.
5. **Alternative explanation** and its test result.
6. **Recommendation** and the variant to specify, if any.
7. **Not checked, limitations, trial count.**

## Limitations and failure conditions

- A raw effect is not a strategy: fills, sizing and capacity are untested.
- Families overlap (breakout and trend often hold the same positions), so two
  "findings" may be one.
- With a short history, "inconclusive" is the usual honest answer.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `signal-evaluation`, `strategy-rule-specification`,
  `strategy-regime-analysis`
- Example definitions for each family: `strategies/README.md`
