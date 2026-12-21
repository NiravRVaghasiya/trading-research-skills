# Standard statement layout and line items

| Field | Value |
|---|---|
| Scope | A standard layout for the three statements, what each line means, typical reclassifications, and what to read in the notes |
| Used by | `financial-statement-analysis` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## Income statement

| Line | Meaning | Watch for |
|---|---|---|
| Revenue | Sales recognised in the period | Gross versus net presentation; acquisitions; currency |
| Cost of sales | Costs directly tied to sales | Whether depreciation is inside it |
| Gross profit | Revenue − cost of sales | Not comparable if cost of sales is defined differently |
| Operating expenses | Selling, general, administrative, research | Share-based pay, restructuring, impairments inside them |
| Operating profit (EBIT) | Profit before interest and tax | Companies' "adjusted" versions exclude items of their choice |
| EBITDA | EBIT + depreciation + amortisation | Not a defined accounting measure; lease treatment changes it |
| Net finance cost | Interest paid less received, other finance items | Lease interest; pension interest; currency gains |
| Tax | Current and deferred tax | Effective rate = tax ÷ profit before tax |
| Net income | Profit for the period | Share attributable to minority shareholders |
| Earnings per share | Net income to ordinary shareholders ÷ shares | Basic versus diluted; weighted average shares |

## Balance sheet

| Group | Items | Watch for |
|---|---|---|
| Operating assets | Receivables, inventory, property and equipment, right-of-use assets, intangibles | Receivables growing faster than revenue; capitalised development |
| Acquired assets | Goodwill | Impairments; large goodwill relative to equity |
| Operating liabilities | Payables, accruals, deferred revenue, provisions | Releases of provisions into profit |
| Financing | Borrowings, lease liabilities, cash | Short-term part of debt; restricted cash |
| Other claims | Pension deficits, minority interests, preferred shares | Needed in the enterprise-value bridge |
| Equity | Share capital, retained earnings, reserves | Treasury shares; other comprehensive income |

## Cash-flow statement

| Section | Contains | Watch for |
|---|---|---|
| Operating | Net income adjusted for non-cash items and working capital | Under IFRS, interest and dividends may be in operating, investing or financing by company choice (IAS 7); under US GAAP interest paid is operating |
| Investing | Capital expenditure, acquisitions, disposals, investments | Acquisitions labelled separately from capital expenditure |
| Financing | Debt, leases, dividends, buybacks, share issues | Lease principal repayments in financing raise operating cash flow |

```text
Free cash flow (simple) = operating cash flow − capital expenditure
Free cash flow after leases = above − lease principal repayments
```

State which definition is used. Company definitions vary.

## Standardising

1. Keep every reported line; add a mapping column to the standard layout.
2. Move items only with a note reference, for example restructuring cost from
   operating expenses into a separate line.
3. Show the subtotal both before and after the adjustment.

## Notes to read first

Accounting policies; segment note; revenue note; leases; borrowings and
maturities; provisions; tax reconciliation; acquisitions; share-based payment;
related parties; events after the balance sheet date.

## Common mistakes

- Mixing a twelve-month and a fifteen-month period after a change of year end.
- Using basic shares where diluted shares are needed.
- Comparing EBITDA across companies on different lease standards.
