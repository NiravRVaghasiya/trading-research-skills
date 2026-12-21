---
name: risk-reward-scenarios
description: Lays out what a planned or open trade can gain or lose - per-unit risk and reward with costs, reward-to-risk ratio, break-even win rate, a scenario table (stop hit, target hit, time exit, partial exit, gap past the stop) in money and R-multiples, and expected value only when the probabilities come from the user or a labelled backtest. Use when a user asks "is this trade worth it?", "what's my risk/reward?", "what win rate do I need?", "what happens if it gaps?" or wants the outcomes of a paper trade before entering. Not for choosing the position size (position-sizing), the probability of a market event (event-impact-scenarios) or portfolio-wide stress tests (portfolio-stress-testing).
license: MIT
metadata:
  version: "0.1.1"
---

# Risk/Reward Scenario Analysis

Produces a **scenario table** for one trade: what each plausible exit costs
or earns, in money and in R (multiples of the planned risk), and the win
rate needed to break even. The aim is to see the trade's arithmetic before
entry, including the outcome a simple reward-to-risk ratio hides: the gap
past the stop.

**Never broken:** no expected value from probabilities the assistant made up.
Without user-supplied or evidence-based probabilities, report the break-even
win rate instead and say that the trade's chance of success is unknown.

## When to use

- Before a paper trade is frozen (`paper-trade-planning`, step 8).
- Comparing two candidate stops or targets for the same setup.
- Reviewing whether a strategy's targets are realistic for its win rate.

## When not to use

- Sizing the position → `position-sizing`.
- Scenarios for a whole portfolio → `portfolio-stress-testing`.
- Estimating how likely a news event is → `event-impact-scenarios`.

## Inputs

### Required

| Input | Why it is needed | If missing |
|---|---|---|
| Direction, entry price, stop price, units | Defines risk | Ask; stop without a stop price |
| At least one exit: target price or time exit | Defines reward | Ask; without one only risk can be shown |

### Optional

| Input | What it improves |
|---|---|
| Costs: spread, slippage, commission, financing | Net figures (default: ask; if unknown, label gross) |
| Past bars | Size of past gaps; typical move within the time exit |
| Win rate and average win/loss from a backtest or paper record | Expected value, with its source |
| User's own probability estimates | Expected value, labelled *Estimated (user)* |

### Data requirements and alternatives

- **No file access:** the user pastes prices and, if wanted, a list of past
  overnight gaps.
- **No code execution:** every figure is a subtraction or division; show
  each one.
- **No browsing:** the skill works from the user's figures only.

## Workflow

1. **Per-unit risk** = abs(entry - stop) + costs on both sides. **Risk
   amount (1R)** = per-unit risk × units. Use the planned stop, not a hoped-for
   one.
2. **Per-unit reward** for each target = abs(target - entry) - costs on both
   sides.
3. **Reward-to-risk ratio** = per-unit reward ÷ per-unit risk.
4. **Break-even win rate** = 1 ÷ (1 + ratio). Say what it means: at a lower
   win rate the trade loses money on average if wins and losses look like
   this plan.
5. **Scenario table.** One row each for: stop hit; each target hit; time
   exit at an unchanged price; partial exit if planned; **gap past the
   stop**, sized from the largest adverse gap in the user's data (or, if no
   data, a gap the user names) and labelled with its source; and any
   scheduled event before the time exit.
6. **Expected value** only with sourced probabilities: EV = Σ (probability
   × outcome). State the source of each probability and its sample size. A
   backtest win rate is *Derived* from that backtest and carries its trial
   count and caveats.
7. **Sense checks:** is the target inside the range the instrument has
   covered in the time exit before (from past bars)? Does the gap row exceed
   the user's maximum loss per trade?

**Stop and ask the user when:** the stop is on the wrong side of the entry;
the target implies a move far beyond any move in the supplied history within
the holding period (ask whether the target is intended); or costs are
unknown and the trade is short-term enough that costs matter (per-unit risk
under 20 times one side's costs).

## Methods and decision criteria

| Quantity | Formula | Unit |
|---|---|---|
| Per-unit risk | abs(entry - stop) + 2 × cost per side | Price units |
| 1R | per-unit risk × units | Currency |
| R-multiple of an outcome | outcome P&L ÷ 1R | R |
| Ratio | per-unit reward ÷ per-unit risk | None |
| Break-even win rate | 1 ÷ (1 + ratio) | Fraction |
| Gap-past-stop loss | (entry - gap open) × units + costs, long; mirror for short | Currency |

**Worked check** (long, costs 0.02 per unit per side): entry 50.00, stop
48.00, target 55.00. Risk 2.00 + 0.04 = 2.04; reward 5.00 - 0.04 = 4.96;
ratio 2.43; break-even win rate 1 ÷ 3.43 = 29%. A 6% gap below 50.00 opens at
47.00: loss per unit 3.00 + 0.04 = 3.04, which is 1.49R, not 1R.

| Default | Value | User can change? |
|---|---|---|
| Gap size | Largest adverse open-to-previous-close gap in the supplied history | Yes |
| Probabilities | None | Yes, user or labelled evidence only |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- The largest past gap is not the largest possible gap. Say so beside the
  gap row.
- A high ratio with a distant target is not "better" by itself: the win
  rate falls as targets move away.
- Report gross and net separately when costs are estimated.
- Never call a trade "favourable" or "worth taking"; report the arithmetic
  and the break-even condition.

## Output

Headed **PAPER - hypothetical, no order sent** when the trade is a paper
trade, and **Hypothetical scenarios - not a forecast** otherwise.

1. **Summary:** 1R in money, ratio, break-even win rate, worst listed
   scenario in R.
2. **Per-unit table:** entry, stop, targets, costs, risk, reward.
3. **Scenario table:** scenario, exit price, P&L, R, source of the
   assumption.
4. **Expected value** with each probability's source, or "not computed: no
   evidence-based probabilities".
5. **Sense checks and limitations.**

## Limitations and failure conditions

- Scenarios are not forecasts. They show consequences, not chances.
- Stops are not guaranteed exits; the gap row is an illustration from past
  data, not a bound.
- Win rates from short records are very uncertain; with 20 trades a 50% win
  rate has a 95% interval of roughly 27% to 73%.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `paper-trade-planning`, `position-sizing`, `gap-risk`,
  `paper-trading-performance`
