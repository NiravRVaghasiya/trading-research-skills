# Credit and liquidity indicators

| Field | Value |
|---|---|
| Scope | What each credit and liquidity indicator measures and how to read it |
| Used by | `credit-liquidity-conditions` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## Credit

| Indicator | Measures | Notes |
|---|---|---|
| Option-adjusted spread (OAS) of a bond index | Extra yield over government bonds, adjusted for embedded options | Mixes default risk, risk premium and liquidity premium |
| High-yield minus investment-grade spread | Compensation for lower-rated risk | Widens fastest in stress |
| Credit default swap index | Cost of protection on a basket of issuers | Index series roll; record the series |
| Default rate (trailing 12 months) | Realised defaults | Lags; differs by rating agency definitions |
| Downgrade-to-upgrade ratio | Direction of credit quality | |
| Bank lending standards survey | Net share of banks tightening standards | Quarterly; published weeks after the quarter; for example the Federal Reserve's Senior Loan Officer Opinion Survey and the ECB's Bank Lending Survey |
| Loan and credit growth | Quantity of new lending | Demand and supply mixed; deflate by prices |

## Funding liquidity

| Indicator | Measures |
|---|---|
| Short-term unsecured rate minus risk-free rate of the same term | Bank funding stress |
| Commercial paper spread | Short-term corporate funding |
| Cross-currency basis | Cost of borrowing one currency against another beyond rate differentials |
| Use of central-bank lending facilities | Banks needing emergency funding |

## System liquidity

| Indicator | Measures | Caution |
|---|---|---|
| Central-bank balance sheet | Asset purchases or run-off | Links to markets are debated; do not claim a fixed relationship |
| Bank reserves | Cash banks hold at the central bank | Affected by government cash balances and other accounts |
| Money supply growth | Broad money | Weak short-run link to asset prices |

## Composite indices

Some central banks publish financial-conditions indices, for example the
Federal Reserve Bank of Chicago's National Financial Conditions Index. Each
uses its own weights. Name the index, the version and the date.

## Worked example (*Synthetic*)

High-yield spread history over 3 years: median 400 bp; standard deviation of
3-month changes 60 bp. Today 470 bp, 3 months ago 380 bp. Above median: yes.
3-month change +90 bp > 60 bp: yes. Reading: tightening.

## Common mistakes

- Calling a central-bank balance-sheet change "liquidity" without saying which
  kind.
- Comparing spread levels from two index providers.
- Reading a quarterly survey as if it were current.
