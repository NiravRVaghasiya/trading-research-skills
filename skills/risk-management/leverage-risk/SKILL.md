---
name: leverage-risk
description: Measures and stress-tests leverage - gross and net exposure relative to equity, borrowing and margin, derivatives notional and delta exposure, short positions, financing cost, the price move that would trigger a margin call or forced liquidation, and how losses, volatility and margin requirements can rise together into forced selling. Use when a user asks "how leveraged am I?", "how far can prices fall before a margin call?", "is 2x leverage safe for this portfolio?", "what does leverage do to my drawdown?" or "what do my futures and options really expose me to?". Not for the exposure breakdown by sector or issuer (exposure-concentration), scaling to a volatility target (volatility-targeting) or counterparty failure (counterparty-risk).
license: MIT
metadata:
  version: "0.1.1"
---

# Leverage Risk

Produces a **leverage report**: exposure relative to equity measured
several ways, financing cost, distance to margin calls and forced
liquidation, and how leverage magnifies drawdowns under stated stress.
Leverage multiplies both outcomes and adds a new way to lose: being forced
to sell at the worst time.

**Never broken:** margin terms and financing rates come from the user's
broker documents or statements; they are never assumed as fact. Where
unknown, illustrative terms are labelled and the result marked
*Illustrative*.

## When to use

- Measuring leverage from positions, borrowing and derivatives.
- Distance to a margin call.
- Assessing a plan to add leverage.

## When not to use

- Exposure by sector, issuer, currency → `exposure-concentration`.
- Scaling exposure to volatility → `volatility-targeting`.
- Risk that the broker or counterparty fails → `counterparty-risk`.

## Inputs

### Required

| Input | If missing |
|---|---|
| Positions (long, short, derivatives) with values or notional and delta | Stop and ask |
| Account equity and any borrowing | Stop and ask |
| Margin requirements (initial, maintenance) and financing rate | Ask; else illustrative terms, labelled |

### Optional

| Input | What it improves |
|---|---|
| Volatilities and correlations | Leveraged volatility and drawdown estimates |
| Broker rules on margin increases | Stress realism |
| Stress scenarios | Forced-selling analysis (`portfolio-stress-testing`) |

### Data requirements and alternatives

- All core measures are arithmetic; no code needed.
- **Code available:** simulate leveraged paths with margin rules.
- **No browsing:** terms must come from the user.
- **No file access:** the user pastes positions, borrowing and margin terms.

## Workflow

1. **Measure exposure:** long, short, derivative (delta-adjusted notional).
2. **Compute leverage measures** (Methods) on equity.
3. **Financing cost:** borrowed amount × rate; short borrow fees if known.
4. **Margin distance:** the portfolio move that brings equity to the
   maintenance requirement; repeat for a single largest position falling
   alone.
5. **Leveraged risk:** volatility × leverage; drawdown magnification; the
   loss that would wipe out equity.
6. **Stress:** apply stress scenarios with margin requirements raised
   (default +50%) and liquidity reduced; check whether forced selling
   occurs and at what loss.
7. **Report** with clear alternatives (lower leverage levels) as options.

**Stop and ask the user when:** derivative positions lack delta or
notional, or margin terms are unknown and the question is about margin
calls.

## Methods and decision criteria

```text
Gross leverage = (Σ|long| + Σ|short| + Σ|derivative exposure|) ÷ equity
Net leverage   = (Σ long − Σ short ± derivative exposure) ÷ equity
Loss that wipes out equity (simple, long-only, leverage L): price fall = 1 ÷ L
Margin call (long, borrowing B, position value V, maintenance m):
  call when (V' − B) ÷ V' < m  ⇒  V' < B ÷ (1 − m)
```

*Synthetic:* equity 100,000, borrowing 100,000, position 200,000 (2× gross).
Maintenance 25%. Call when V' < 100,000 ÷ 0.75 = 133,333: a fall of 33.3%.
Equity is gone at a 50% fall. A 20% fall costs 40% of equity.

| Reading | Rule (default, illustrative) | User can change? |
|---|---|---|
| Margin distance small | A call triggered by a move smaller than a 2-standard-deviation monthly move | Yes |
| Leverage high | Gross above 2× equity | Yes |
| Forced selling | Stress loss plus higher margin exceeds excess equity | No |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Brokers can raise margin requirements without notice in stress; show the
  effect.
- Leveraged returns compound differently: daily-rebalanced leveraged
  products drift from L × the index return over longer periods.
- Options exposure changes with price (gamma); delta exposure is a snapshot.
- Leverage alternatives are presented as options; the decision is the
  user's.

## Output

1. **Summary:** leverage, distance to margin call, main risk.
2. **Exposure and leverage table.**
3. **Financing cost.**
4. **Margin distance** (portfolio and single position).
5. **Leveraged volatility and drawdown magnification.**
6. **Stress and forced-selling check.**
7. **Limitations.**

## Limitations and failure conditions

- Margin rules and financing terms vary and change.
- Gaps can jump past a margin call into a loss larger than equity.
- Linear measures understate option risk in large moves.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `exposure-concentration`, `portfolio-stress-testing`,
  `liquidity-risk`, `gap-risk`, `counterparty-risk`, `risk-limits`
