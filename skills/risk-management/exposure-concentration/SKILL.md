---
name: exposure-concentration
description: Measures a portfolio's exposures and concentration from its holdings - gross and net exposure by asset class, sector, industry, country, currency and issuer; look-through of funds where holdings are supplied; holdings-based style and factor characteristics; and concentration measures such as top-N weight, Herfindahl index, effective number of holdings and share of risk in the largest names - and checks them against the user's limits, separating measured from estimated exposure. Use when a user asks "what am I exposed to?", "am I too concentrated?", "sector and country breakdown", "how much is in my top 10?", "what is my currency exposure?" or "check my exposures against limits". Not for return-regression factor exposure (factor-exposure-analysis), risk contributions (portfolio-risk-decomposition) or correlation between holdings (correlation-risk).
license: MIT
metadata:
  version: "0.1.1"
---

# Exposure and Concentration Analysis

Produces an **exposure report**: what the portfolio holds when broken down
by every relevant dimension, how concentrated it is, which exposures are
measured from holdings and which are estimated, and where limits are
breached. A portfolio of many funds can be far more concentrated than it
looks once the funds are looked through.

**Never broken:** exposure built from actual holdings is labelled
*Measured*; exposure from fund descriptions, regressions or classifications
assumed by the assistant is labelled *Estimated*. Missing holdings are
listed with their weight, never assumed away.

## When to use

- Breaking a portfolio down by sector, country, currency, issuer.
- Concentration checks and limit checks.
- Looking through funds to their holdings.
- Holdings-based style characteristics (size, value, quality metrics).

## When not to use

- Factor loadings from return regressions → `factor-exposure-analysis`.
- Which holdings drive volatility → `portfolio-risk-decomposition`.
- How holdings move together → `correlation-risk`.

## Inputs

### Required

| Input | If missing |
|---|---|
| Holdings with quantities or values and price dates | Stop and ask |
| Classification for each holding (sector, country, currency, issuer) | Ask; else classify only where certain and mark the rest *Unclassified* |

### Optional

| Input | What it improves |
|---|---|
| Fund holdings (look-through), dated | True exposure behind funds |
| Derivatives with notional and delta | Gross and net exposure |
| Holding characteristics (market cap, valuation ratios) | Style profile |
| Benchmark weights | Active exposures |
| Limits | Breach checks |

### Data requirements and alternatives

- **Code or spreadsheet:** pivot tables by dimension; concentration
  formulas (`references/concentration-measures.md`).
- **No code:** a few dozen holdings by hand.
- **No browsing:** classifications and fund holdings must be supplied;
  the assistant's general knowledge of a company's sector is labelled
  *Estimated*.
- **No file access:** the user pastes holdings with values and
  classifications.

## Workflow

1. **Value holdings** at a common date and currency; flag stale prices.
2. **Look through funds** where holdings are supplied; otherwise keep the
   fund as one line labelled *Not looked through*.
3. **Convert derivatives** to exposure: delta-adjusted notional for options;
   notional for futures and swaps.
4. **Aggregate** by each dimension: long, short, gross (|long| + |short|),
   net (long − short), as percent of capital.
5. **Issuer aggregation:** combine all instruments of one issuer (shares,
   bonds, look-through).
6. **Concentration:** top-1, top-5, top-10 weights; Herfindahl index;
   effective number of holdings; and, if risk contributions exist, the share
   of risk in the top 5.
7. **Style characteristics** from holdings data, weighted, against the
   benchmark if supplied.
8. **Compare with limits;** list breaches and near-breaches (within 10% of a
   limit).
9. **List unknowns:** unclassified, not looked through, stale.

**Stop and ask the user when:** large holdings are unclassified, or fund
contents are needed for a limit check and not supplied.

## Methods and decision criteria

```text
Gross exposure = Σ |exposureᵢ| ÷ capital ;  Net = Σ exposureᵢ ÷ capital
Herfindahl H   = Σ wᵢ²   (weights as fractions of the total)
Effective number N_eff = 1 ÷ H
Currency exposure (base) = Σ value in currency c − hedges in c
```

| Reading | Rule (default, illustrative) | User can change? |
|---|---|---|
| Concentrated | N_eff below 10, or top 5 above 50% | Yes |
| Single-name concentration | One issuer above 10% after look-through | Yes |
| Near-breach | Within 10% of a limit (for example 27% against 30%) | Yes |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Measured versus estimated exposure in every table.
- Fund holdings are as of their report date, often months old; label
  *Stale* with date.
- Classification schemes differ (sector standards, country of listing vs
  revenue); state the one used.
- Short positions and derivatives can hide gross exposure behind a small net.

## Output

1. **Summary:** largest exposures, concentration, breaches.
2. **Exposure tables** by dimension: long, short, gross, net, measured or
   estimated.
3. **Issuer table** after look-through.
4. **Concentration measures.**
5. **Style characteristics.**
6. **Limit check.**
7. **Unknowns and stale data.**

## Limitations and failure conditions

- Classification by listing country or sector can miss economic exposure
  (revenue from abroad, supply chains).
- Look-through is only as current as the fund's last disclosure.
- Concentration measures say nothing about correlation; ten holdings in one
  theme are one bet.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `portfolio-risk-decomposition`, `factor-exposure-analysis`,
  `correlation-risk`, `risk-limits`, `performance-attribution`
