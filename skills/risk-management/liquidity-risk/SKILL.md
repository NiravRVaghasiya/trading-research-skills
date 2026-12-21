---
name: liquidity-risk
description: Assesses liquidity risk - whether positions can be sold or reduced in a stated time without moving the price much - using average daily volume and value traded, participation limits, days to liquidate, bid-ask spreads and estimated market impact, the share of the portfolio that can be exited within one, five or twenty days, and how liquidity shrinks in stress; also funding and redemption liquidity where the user has obligations. Use when a user asks "how long would it take to sell this?", "is my position too big for the market?", "what share of my portfolio is liquid?", "what if volumes halve in a crisis?" or "can I meet a withdrawal?". Not for cost estimates in backtests (slippage-spread-modelling, transaction-cost-modelling) or market-wide funding conditions (credit-liquidity-conditions).
license: MIT
metadata:
  version: "0.1.1"
---

# Liquidity Risk

Produces a **liquidity profile**: days to exit each position at a stated
participation rate, the share of the portfolio that can be exited within
set horizons, estimated exit cost, and how these change if market liquidity
falls. Liquidity is plentiful when it is not needed and scarce when it is.

**Never broken:** liquidity estimates state their volume window and
participation rate, and normal-market figures are always shown beside a
stressed version.

## When to use

- Checking positions against market volume.
- Planning how fast a portfolio could be reduced.
- Testing ability to meet withdrawals, margin calls or other cash needs.

## When not to use

- Trading costs in a backtest → `slippage-spread-modelling`,
  `transaction-cost-modelling`.
- Market-wide funding stress → `credit-liquidity-conditions`.

## Inputs

### Required

| Input | If missing |
|---|---|
| Positions with size and price | Stop and ask |
| Volume history (shares or value traded per day) per instrument | Ask; else *Liquidity unknown* for that position |

### Optional

| Input | What it improves |
|---|---|
| Bid-ask spreads | Exit cost |
| Volatility | Market impact estimate |
| Cash obligations with dates (withdrawals, margin, payments) | Funding check |
| Redemption terms of funds held (notice, gates, lock-ups) | Exit time for funds |

### Data requirements and alternatives

- Use median daily volume over a stated window (default 60 days); the
  average is pulled up by spikes.
- **Code or spreadsheet:** days to liquidate and buckets with formulas.
- **No code:** by hand for a short list.
- **No browsing:** volume must be supplied.
- **No file access:** the user pastes positions and daily volume history, or
  its median.

## Workflow

1. **Compute liquidity per position:** median daily volume, value traded.
2. **Days to liquidate** at the participation rate (Methods).
3. **Bucket the portfolio:** share exitable in 1, 5, 20 days, and more.
4. **Exit cost:** half the spread plus estimated impact (square-root rule,
   labelled *Estimated*).
5. **Stress:** halve volumes and double spreads (default), recompute.
6. **Funds and private assets:** apply redemption terms; mark assets
   without a market *Illiquid* with their stated exit route.
7. **Funding check:** compare cash and liquid assets with dated obligations
   under normal and stress cases.
8. **Report** with limits from the user, if any.

**Stop and ask the user when:** volume data is missing for large
positions, or obligations have no dates.

## Methods and decision criteria

```text
Days to liquidate = position shares ÷ (participation × median daily volume)
Impact (fraction of price) ≈ c × σ_daily × √(shares traded ÷ daily volume)   (c ≈ 1, a rough convention)
Exit cost ≈ ½ spread + impact
```

*Synthetic:* 120,000 shares; median daily volume 200,000; participation 20%.
Days = 120,000 ÷ 40,000 = 3 days. Stress (volume halved): 6 days. Daily
volatility 2%: impact of a one-day trade of 40,000 shares ≈ 2% × √0.2 ≈ 0.9%.

| Reading | Rule (default, illustrative) | User can change? |
|---|---|---|
| Participation | 20% of median daily volume | Yes |
| Illiquid position | More than 5 days to liquidate (normal) | Yes |
| Portfolio liquidity | At least 80% exitable within 5 days, stressed | Yes |
| Funding gap | Obligations within 30 days exceed cash plus 5-day stressed liquid assets | Yes |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Volume on venues the user cannot access does not count; state the venues
  if known.
- Impact formulas are rough conventions; label *Estimated*.
- Funds can gate or suspend redemptions; record the terms, not
  assumptions.
- Selling the liquid part first leaves a less liquid remainder; show the
  remainder.

## Output

1. **Summary:** least liquid positions and portfolio buckets.
2. **Position table:** size, volume, days to liquidate (normal, stressed),
   exit cost.
3. **Portfolio buckets** (normal, stressed).
4. **Funds and illiquid assets** with terms.
5. **Funding check** against obligations.
6. **Limitations.**

## Limitations and failure conditions

- Past volume does not guarantee future volume, especially in stress.
- Large positions known to others can be traded against.
- Over-the-counter instruments may have no volume data at all.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `slippage-spread-modelling`, `transaction-cost-modelling`,
  `position-sizing`, `portfolio-stress-testing`, `leverage-risk`
