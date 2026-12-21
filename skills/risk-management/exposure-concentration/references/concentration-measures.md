# Concentration and exposure measures

| Field | Value |
|---|---|
| Scope | Gross and net exposure, look-through, and concentration measures |
| Used by | `exposure-concentration` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## Worked example (*Synthetic*)

Capital 1,000,000 in five lines:

| Holding | Value | Type |
|---|---|---|
| Stock A | 200,000 | Direct |
| Stock B | 150,000 | Direct |
| Fund X | 400,000 | Holds 25% Stock A, 75% other stocks (each under 1%) |
| Bond of issuer A | 100,000 | Direct |
| Cash | 150,000 | |

**Issuer A after look-through:** 200,000 + 0.25 × 400,000 + 100,000 =
400,000, or 40% of capital. Before look-through it looked like 20% (shares)
plus 10% (bond).

**Concentration on the five lines:** weights 0.20, 0.15, 0.40, 0.10, 0.15.
H = 0.04 + 0.0225 + 0.16 + 0.01 + 0.0225 = 0.255; N_eff ≈ 3.9.

The fund's 75% in many small stocks is diversified inside the fund; at
line level H overstates concentration for the fund and understates it for
issuer A. Report both views.

## Derivatives

| Instrument | Exposure |
|---|---|
| Future | Contracts × multiplier × price |
| Option | Delta × contracts × multiplier × underlying price |
| Swap | Notional |
| Short position | Negative exposure; counts fully in gross |

*Synthetic:* long 1,000,000 of stocks and short futures of 800,000: net 20%,
gross 180% of capital. The net figure alone hides the gross.

## Currency

Exposure to currency c = value of assets denominated or priced in c −
hedges in c. A foreign-listed fund priced in base currency can still carry
foreign currency exposure through its holdings: look through or label
*Estimated*.

## Common mistakes

- Ignoring that a fund and a direct holding share the same issuer.
- Reporting net exposure without gross.
- Using the listing country as the economic exposure without saying so.
