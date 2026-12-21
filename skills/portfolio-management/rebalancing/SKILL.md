---
name: rebalancing
description: Designs and reviews portfolio rebalancing rules - calendar, tolerance-band (threshold), hybrid and cash-flow rebalancing - measuring drift from target weights, the trades needed to return to targets or to the band edge, transaction costs, taxes as a user-supplied constraint, and the trade-off between tracking the target and trading too often; and can compare rules on historical data with honest timing. Use when a user asks "do I need to rebalance?", "how far have my weights drifted?", "monthly or threshold rebalancing?", "what trades bring me back to target?" or "how much does rebalancing cost?". Not for choosing the targets themselves (portfolio-construction), signal-driven trading rules (strategy-research) or placing orders.
license: MIT
metadata:
  version: "0.1.1"
---

# Rebalancing

Produces a **rebalancing plan**: current drift from targets, whether the
rule says to trade, the list of hypothetical trades and their estimated
cost, and, if asked, a comparison of rules over history. Rebalancing
controls risk drift; it costs money and, in taxable accounts, may create tax.

**Never broken:** the plan lists hypothetical trades for the user to review.
It never states that trades were placed, and tax effects are noted only from
rules the user supplies.

## When to use

- Checking drift against target weights.
- Calculating trades to bring a portfolio back to target.
- Choosing or comparing rebalancing rules.

## When not to use

- Setting targets → `portfolio-construction` or `risk-budgeting`.
- Trades driven by signals → strategy-research skills.
- Live order placement → outside this bundle.

## Inputs

### Required

| Input | If missing |
|---|---|
| Holdings with quantities and prices (dated), or current weights | Stop and ask |
| Target weights | Stop and ask |
| The rule (calendar, bands, hybrid) or a request to compare rules | Ask; default 5-point absolute bands, illustrative |

### Optional

| Input | What it improves |
|---|---|
| Cost per trade (commission, spread) | Net benefit |
| Cash flows (deposits, withdrawals) | Rebalancing with cash first |
| Tax lots and rules the user supplies | Tax-aware trades |
| Minimum trade size | Fewer tiny trades |
| Return history | Rule comparison |

### Data requirements and alternatives

- **Code or spreadsheet:** weights, drift and trades are simple formulas.
- **No code:** the same by hand for a short holdings list; rule
  comparisons over history need a spreadsheet or code.
- **No browsing:** uses supplied prices; stale prices are flagged.
- **No file access:** the user pastes holdings, prices and target weights.

## Workflow

1. **Value the portfolio:** quantity × price per holding, with price dates;
   flag prices older than the user's tolerance as *Stale*.
2. **Compute drift:** current weight minus target, absolute and relative.
3. **Apply the rule:** which holdings breach their band, or is it a
   calendar date?
4. **Use cash flows first:** direct deposits to underweights and
   withdrawals from overweights before selling.
5. **Compute trades:** to target (full) or to the band edge (partial), as the
   rule says; round to lot sizes; drop trades below the minimum.
6. **Estimate costs** and, if the user supplied rules, tax effects.
7. **Show the result:** weights after trades and remaining drift.
8. **Compare rules** if asked (Methods), on history, with costs.

**Stop and ask the user when:** targets do not sum to 100%, prices are
missing or stale for large holdings, or tax rules are needed but not given.

## Methods and decision criteria

```text
Weight wᵢ = valueᵢ ÷ total value
Absolute drift = wᵢ − targetᵢ ;  relative drift = (wᵢ − targetᵢ) ÷ targetᵢ
Trade to target (value) = targetᵢ × total value − valueᵢ
Turnover = Σ |trade value| ÷ 2 ÷ total value
```

| Rule | Trades when | Strength | Weakness |
|---|---|---|---|
| Calendar | Fixed dates (monthly, quarterly, yearly) | Simple, predictable | Trades when not needed; ignores large moves between dates |
| Absolute band | |drift| > X points | Trades only when needed | Small holdings rarely breach |
| Relative band | |relative drift| > Y% | Works for small weights | Many trades in volatile small holdings |
| Hybrid | Check on dates, trade only if beyond band | Fewer trades | Two parameters |

*Synthetic:* target 60/40; equities rose so the portfolio is 66/34 on 100,000.
Absolute band 5 points: breached by 6. Trade to target: sell 6,000 equities,
buy 6,000 bonds; turnover 6%. Trade to band edge: sell 1,000, buy 1,000.

Rule comparisons over history: report tracking of target (average absolute
drift), turnover, costs and the return difference, over several periods; the
return difference is usually small and period-dependent, so do not claim one
rule "adds return".

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Trades are hypothetical; never "executed".
- Prices from different times make weights wrong; record each date.
- Rule comparisons: decide on dates using prices known then; costs
  included; parameters not tuned on the same history without saying so.
- Tax effects only from user-supplied rules; otherwise *Not assessed*.

## Output

1. **Summary:** trade or not, and why.
2. **Drift table:** holding, value, weight, target, drift, breach.
3. **Hypothetical trades:** holding, direction, amount, estimated cost.
4. **After-trade weights** and remaining drift.
5. **Rule comparison,** if asked.
6. **Stale prices, missing data, limitations.**

## Limitations and failure conditions

- Rebalancing sells recent winners; in strong trends it lags a drifting
  portfolio.
- Costs and taxes can outweigh small drift corrections.
- Illiquid holdings may not be tradable at the quoted price
  (`liquidity-risk`).

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `portfolio-construction`, `risk-budgeting`,
  `transaction-cost-modelling`, `liquidity-risk`
