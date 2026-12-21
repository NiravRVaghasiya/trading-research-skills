# Leverage, coverage and liquidity metrics

| Field | Value |
|---|---|
| Scope | Definitions of debt-like items and solvency ratios; liquidity runway; stress testing |
| Used by | `leverage-liquidity-analysis` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## Debt-like items

| Item | Include in net debt? | Note |
|---|---|---|
| Bank loans, bonds, notes | Yes | Use carrying amount; note face value if very different |
| Lease liabilities | Yes, if EBITDA excludes lease cost | Be consistent with the EBITDA used |
| Pension deficit | Often, after tax | State the choice |
| Preferred shares | Often | Depends on terms |
| Supplier finance, factoring | Consider | Often disclosed only in notes |
| Cash | Subtract | Exclude restricted or trapped cash |

## Ratios

```text
Net debt / EBITDA
Debt / capital            = debt ÷ (debt + equity)
FFO / debt                = (operating cash flow before working capital) ÷ debt
EBIT / interest           = operating profit ÷ net interest expense
EBITDA / interest
Current ratio             = current assets ÷ current liabilities
Quick ratio               = (cash + receivables) ÷ current liabilities
```

Current and quick ratios are weak tests on their own: they ignore timing and
committed facilities, and they depend on how much debt is classified as
current.

## Liquidity runway

```text
Sources (next 12 or 24 months): cash + committed undrawn facilities + expected
                                operating cash flow (stated, and stressed)
Uses: debt maturities + interest + minimum capital expenditure + committed
      dividends + lease payments
Coverage = sources ÷ uses
```

Run it once with expected operating cash flow and once with none.

## Stress test

Reduce EBITDA by 20% and 40% (defaults), keep debt fixed, and recompute
leverage, coverage and covenant headroom. For floating-rate debt, also raise
rates by 2 points.

*Synthetic,* Year 3: EBITDA 209, depreciation 48, interest 18, net debt 250.

| Case | EBITDA | Net debt / EBITDA | EBIT / interest |
|---|---|---|---|
| Reported | 209 | 1.20× | 8.9× |
| −20% | 167.2 | 1.50× | 6.6× |
| −40% | 125.4 | 1.99× | 4.3× |

## Covenants

Record each disclosed covenant: measure, its own definition, limit, test date,
headroom. A company's covenant EBITDA usually differs from reported EBITDA.

## Common mistakes

- Netting all cash, including cash needed to operate.
- Mixing pre- and post-IFRS 16 figures.
- Ignoring a large maturity just after the analysis horizon.

## Source

- Altman, E. I. (1968). "Financial Ratios, Discriminant Analysis and the
  Prediction of Corporate Bankruptcy." *Journal of Finance*, 23(4), 589-609.
  Bibliographic details were checked; the model's coefficients are not
  reproduced here.
