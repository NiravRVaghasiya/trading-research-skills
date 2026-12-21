# Profitability and efficiency ratio definitions

| Field | Value |
|---|---|
| Scope | Definitions, variants and pitfalls of margins, returns, DuPont and working-capital ratios |
| Used by | `profitability-efficiency-analysis` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## Margins

| Ratio | Formula | Note |
|---|---|---|
| Gross margin | (revenue − cost of sales) ÷ revenue | Depends on what is in cost of sales |
| EBITDA margin | EBITDA ÷ revenue | Higher under IFRS 16 lease accounting |
| Operating margin | operating profit ÷ revenue | State reported or adjusted |
| Net margin | net income ÷ revenue | Affected by financing and tax |

## Returns

| Ratio | Formula | Variants |
|---|---|---|
| ROA | net income ÷ average total assets | Some use operating profit after tax |
| ROE | net income to shareholders ÷ average shareholders' equity | Exclude minority interests from both |
| ROIC | NOPAT ÷ average invested capital | With or without goodwill; with or without leases |
| Return on capital employed | operating profit ÷ (total assets − current liabilities) | Pre-tax; common in some markets |

**Invested capital, two equivalent views** (they agree when every balance-sheet
item is classified):

```text
Financing: debt + leases + equity + minorities − cash (− non-operating assets)
Operating: net working capital + fixed assets + intangibles + goodwill − other operating liabilities
```

Excluding goodwill shows the return of the underlying business; including it
shows the return on what shareholders actually paid, including acquisitions.

**Tax rate for NOPAT:** the effective rate if stable; a statutory or normalised
rate if the effective rate is distorted. State which.

## DuPont

```text
ROE = (NI ÷ revenue) × (revenue ÷ average assets) × (average assets ÷ average equity)
```

The product equals ROE exactly when the same averages are used throughout.

## Working capital

| Ratio | Formula | Note |
|---|---|---|
| Receivable days | receivables ÷ revenue × 365 | Use credit revenue if disclosed |
| Inventory days | inventory ÷ cost of sales × 365 | Use cost of sales, not revenue |
| Payable days | payables ÷ cost of sales × 365 | Purchases are better if disclosed |
| Cash conversion cycle | receivable + inventory − payable days | Lower means less cash tied up |

Year-end or average balances: either, stated. For seasonal businesses use
averages of quarterly balances where available.

## Worked calculation

*Synthetic, Year 3:* revenue 990, cost of sales 591, receivables 195, inventory 130,
payables 80. Receivable days 71.9; inventory days 80.3; payable days 49.4; cycle 102.8.

## Common mistakes

- Year-end equity after a large buyback: ROE jumps without any change in the
  business.
- Using revenue for inventory days.
- Mixing pre-tax and post-tax returns in one comparison.
