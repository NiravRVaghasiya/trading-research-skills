# Policy tools and market pricing

| Field | Value |
|---|---|
| Scope | Central-bank tools, communication, and reading market-implied policy paths |
| Used by | `central-bank-policy` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## Tools

| Tool | What it does | What to record |
|---|---|---|
| Policy rate | Sets the overnight borrowing cost | Level, date of last change, corridor or range |
| Balance-sheet policy | Asset purchases (expansion) or run-off (reduction) | Size, pace, composition |
| Forward guidance | Statements about the likely future path | Exact wording, conditions attached |
| Lending facilities | Funding offered to banks in stress | Usage, terms |
| Reserve and collateral rules | Affect liquidity in the banking system | Changes and effective dates |

## Communication, in order of weight

1. Policy decision and official statement.
2. Projections published by the committee.
3. Press conference by the chair or governor.
4. Minutes or accounts (published weeks later: date them).
5. Speeches by individual members (one voice, not the committee).

## Market-implied path

**Rate futures** quoted as 100 − rate: implied average rate over the contract
period = 100 − price.

**Overnight index swaps (OIS)** give the fixed rate exchanged for the
compounded overnight rate over a term; a series of maturities or
meeting-dated swaps gives a path.

*Synthetic example:* policy rate 4.00%. A contract covering the month after
the next meeting prices 96.10, implied 3.90%. Move size 0.25. Implied
probability of a cut ≈ (4.00 − 3.90) ÷ 0.25 = 40%. Simplifications: the
contract averages the whole month, the overnight rate may sit away from the
policy rate, and risk premiums are ignored.

## Simple policy rule (cross-check)

Taylor, J. (1993). "Discretion versus policy rules in practice."
*Carnegie-Rochester Conference Series on Public Policy*, 39, 195-214.

```text
i = r* + π + 0.5 (π − π*) + 0.5 × (output gap)
```

*Synthetic:* r* = 1.0%, π = 3.0%, π* = 2.0%, output gap = −1.0%.
i = 1.0 + 3.0 + 0.5 × 1.0 + 0.5 × (−1.0) = 4.0%.

r* and the output gap cannot be observed. Changing r* by one point changes the
answer by one point. Report a range, never one "correct" rate.

## Measuring surprises

A policy surprise is the change in near-term rate pricing in a narrow window
around the announcement. Research separates the surprise in the current
decision from the surprise in guidance about the future path:
Gürkaynak, R., Sack, B. and Swanson, E. (2005). "Do Actions Speak Louder Than
Words? The Response of Asset Prices to Monetary Policy Actions and
Statements." *International Journal of Central Banking*, 1(1), 55-93.

## Common mistakes

- Treating implied probabilities as the market's "true" belief.
- Comparing statements across banks with different mandates.
- Quoting minutes as if they were known on the meeting day.
