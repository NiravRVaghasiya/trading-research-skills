---
name: volatility-targeting
description: Designs and reviews volatility targeting - scaling a position, strategy or portfolio so its estimated volatility stays near a target - with a stated volatility estimator and window, the one-period lag between estimate and exposure, leverage and exposure caps, rebalancing bands, turnover and cost, and the behaviour when volatility jumps faster than the estimate. Use when a user asks "how do I target 10% volatility?", "how much exposure at this volatility?", "should I scale down when volatility rises?" or reviews a volatility-scaled backtest. Not for estimating volatility itself (volatility-estimation), sizing one trade from a stop (position-sizing) or the volatility-managed exposure strategy rules (strategies/volatility/volatility-managed-exposure.md).
license: MIT
metadata:
  version: "0.1.1"
---

# Volatility Targeting

Produces a **targeting plan**: the target, the estimator, the exposure it
implies now, the caps and bands, and how the scheme behaves in sudden
volatility jumps. Volatility targeting stabilises risk only as well as
volatility can be estimated in advance; it reacts after volatility
changes.

**Never broken:** exposure at time t uses a volatility estimate from data up
to t−1 (or the close before trading). Using the same period's volatility to
scale that period's return is look-ahead and is flagged in any backtest.

## When to use

- Setting exposure to hold a target volatility.
- Reviewing a volatility-scaled strategy or backtest.
- Deciding caps and bands for a scaling rule.

## When not to use

- Estimating volatility → `volatility-estimation`.
- Sizing one trade around a stop → `position-sizing`.
- The defined strategy rules → `volatility-managed-exposure` strategy file
  (this skill supports research on it).

## Inputs

### Required

| Input | If missing |
|---|---|
| Return history of the asset or portfolio, dated | Stop and ask |
| Target volatility (annualised) | Ask; else show 8%, 10% and 15%, labelled illustrative |
| Maximum exposure (leverage cap) | Ask; default 100% (no leverage) |

### Optional

| Input | What it improves |
|---|---|
| Estimator choice (window, EWMA decay) | Match with the user's research |
| Rebalance band | Turnover control |
| Costs and financing rate | Net effect |

### Data requirements and alternatives

- **Code or spreadsheet:** rolling or EWMA volatility and scaled exposure
  with formulas.
- **No code:** compute today's exposure by hand from a supplied volatility
  estimate; historical behaviour needs a spreadsheet.
- **No browsing:** works from supplied returns.
- **No file access:** the user pastes returns or a volatility estimate, and
  the target.

## Workflow

1. **Fix the estimator:** window or decay, frequency, annualisation (state
   √252 or other).
2. **Compute exposure:** target ÷ estimated volatility, capped (Methods).
3. **Apply the band:** trade only if the new exposure differs from the
   current by more than the band.
4. **Check timing:** estimate from data before the decision; execution at
   the next opportunity.
5. **Measure realised result** (if history): realised volatility of the
   scaled series by year against the target; turnover; costs; leverage use.
6. **Test jumps:** what happens on the largest volatility spikes in the
   sample? Report the realised volatility in the month after each spike.
7. **Report** with caveats.

**Stop and ask the user when:** the target needs leverage above the cap most
of the time, or the estimator uses the same period's data.

## Methods and decision criteria

```text
σ̂_t   = annualised volatility estimate using returns up to t−1
Exposure e_t = min( e_max , σ_target ÷ σ̂_t )
EWMA variance: σ̂²_t = λ σ̂²_{t−1} + (1 − λ) r²_{t−1}   (λ = 0.94 daily is a common choice)
Trade only if |e_t − e_current| > band
```

*Synthetic:* target 10%, estimated volatility 16%, cap 100%: exposure 62.5%.
If volatility falls to 8%, uncapped exposure would be 125%; with the cap it
is 100%, and realised volatility will run below target.

| Reading | Rule (default) | User can change? |
|---|---|---|
| Target missed | Realised yearly volatility outside target ±30% | Yes |
| Cap binding often | Exposure at the cap more than 25% of the time | Yes |
| Band | 10 points of exposure | Yes |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Look-ahead check on every backtest (never-broken rule).
- Leverage above 100% needs financing cost and a user decision
  (`leverage-risk`).
- Targeting volatility does not control gap or tail losses.
- Any return improvement from scaling in a backtest is a research claim
  needing validation, not a property of the method.

## Output

1. **Current exposure** and the inputs behind it.
2. **Plan:** target, estimator, cap, band, timing.
3. **Historical behaviour,** if computed: realised volatility by year,
   turnover, costs, time at cap.
4. **Jump test.**
5. **Limitations.**

## Limitations and failure conditions

- Volatility can jump within a day; the estimate lags.
- Caps prevent reaching the target in calm markets.
- Frequent rescaling costs money; bands trade precision for cost.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `volatility-estimation`, `position-sizing`, `leverage-risk`,
  `risk-budgeting`
- Strategy: `strategies/volatility/volatility-managed-exposure.md`
