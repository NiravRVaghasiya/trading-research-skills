# From statements to thesis: a synthetic company at a demanding price

| Field | Value |
|---|---|
| Demonstrates | Skills `financial-statement-analysis`, `profitability-efficiency-analysis`, `leverage-liquidity-analysis`, `earnings-quality`, `capital-allocation`, `valuation-multiples`, `dcf-valuation`, `investment-thesis` (0.1.0); templates `company-research` and `investment-thesis` |
| Data | **Synthetic.** A made-up manufacturer, "Synthetic Components", with three years of statements written by hand so that they balance and link. Share price and four peers are also invented. No real company is described |
| Period and frequency | Three fiscal years, Y1 to Y3; millions of an unnamed currency, except per-share figures |
| Key assumptions | Tax rate 25%; all debt long-term, maturing after Y6; no leases, minorities, associates or pensions; diluted shares equal shares shown |
| How figures were produced | Python script from the tables below, with assertions that the balance sheet balances and cash reconciles each year; Y3 ROIC and EPS bridge re-checked by hand |
| Date written | 2026-12-20 |

> This example shows a method. It is not evidence that any strategy or
> security will perform well, and it is not a recommendation.

## Scenario

"Here are three years of accounts and today's share price of 28.00. Is the
business good, and what does the price assume?"

## Input data (*Synthetic*, reported figures)

**Income statement**

| | Y1 | Y2 | Y3 |
|---|---|---|---|
| Revenue | 800 | 880 | 990 |
| Cost of sales | −480 | −524 | −591 |
| Selling, general and admin (includes restructuring and share-based pay) | −160 | −172 | −190 |
| Depreciation and amortisation | −40 | −44 | −48 |
| Operating profit (EBIT) | 120 | 140 | 161 |
| Interest | −20 | −19 | −18 |
| Tax | −25 | −30 | −36 |
| Net income | 75 | 91 | 107 |
| Diluted shares (millions) | 100 | 99 | 97 |
| *Of which in admin:* restructuring | 8 | 10 | 12 |
| *Of which in admin:* share-based pay | 6 | 8 | 10 |
| Company's "adjusted operating profit" (excludes both) | 134 | 158 | 183 |

**Balance sheet (year end)**

| | Y1 | Y2 | Y3 |
|---|---|---|---|
| Cash | 60 | 55 | 50 |
| Receivables | 130 | 150 | 195 |
| Inventory | 110 | 118 | 130 |
| Property and equipment | 400 | 420 | 445 |
| Goodwill | 150 | 150 | 150 |
| **Total assets** | **850** | **893** | **970** |
| Payables | 70 | 75 | 80 |
| Debt | 300 | 290 | 300 |
| Equity | 480 | 528 | 590 |
| **Total liabilities and equity** | **850** | **893** | **970** |

**Cash-flow statement**

| | Y2 | Y3 |
|---|---|---|
| Net income | 91 | 107 |
| Depreciation and share-based pay | 52 | 58 |
| Increase in working capital | −23 | −52 |
| **Operating cash flow** | **120** | **113** |
| Capital expenditure | −64 | −73 |
| Debt raised (repaid) | −10 | 10 |
| Dividends | −20 | −22 |
| Buybacks | −31 | −33 |
| **Change in cash** | **−5** | **−5** |

## Walk-through

### 1. Statements link (`financial-statement-analysis`)

Assets equal liabilities plus equity each year. Cash changes match the cash-flow
statement. Equity Y3 = 528 + 107 + 10 (share-based pay) − 22 − 33 = 590 ✓.
Free cash flow fell from 56 to 40 while net income rose from 91 to 107.

### 2. Profitability and efficiency (`profitability-efficiency-analysis`)

All *Calculated*; averages of opening and closing balances.

| | Y1 | Y2 | Y3 |
|---|---|---|---|
| Revenue growth | — | 10.0% | 12.5% |
| Gross margin | 40.0% | 40.5% | 40.3% |
| Operating margin | 15.0% | 15.9% | 16.3% |
| ROIC (NOPAT ÷ average debt + equity − cash) | — | 14.2% | 15.1% |
| ROE | — | 18.1% | 19.1% |
| Receivable days | 59.3 | 62.2 | 71.9 |
| Inventory days | 83.6 | 82.2 | 80.3 |
| Payable days | 53.2 | 52.2 | 49.4 |
| Cash conversion cycle | 89.7 | 92.2 | 102.8 |

Hand check, Y3 ROIC: NOPAT 161 × 0.75 = 120.75; invested capital 290 + 528 − 55 =
763 and 300 + 590 − 50 = 840; 120.75 ÷ 801.5 = 15.1% ✓.

ROIC is healthy and rising. Working capital is moving the other way.

### 3. Balance sheet (`leverage-liquidity-analysis`)

Net debt 250; net debt ÷ EBITDA 1.20×; EBIT ÷ interest 8.9×. With EBITDA 40% lower:
1.99× and 4.3×. Comfortable on the skill's default bands. Covenants and
facilities: *Unknown*, not given.

### 4. Earnings quality (`earnings-quality`)

| | Y2 | Y3 |
|---|---|---|
| Operating cash flow ÷ net income | 1.32 | 1.06 |
| Free cash flow ÷ net income | 0.62 | 0.37 |
| Receivables growth against revenue growth | 15.4% vs 10.0% | 30.0% vs 12.5% |
| Adjusted ÷ reported operating profit − 1 | 12.9% | 13.7% (Y1: 11.7%) |

Flags, each with an innocent explanation kept beside it:

- **Receivables rising much faster than sales.** Possible longer terms for new
  large customers; possible pull-forward of sales. The notes would tell.
- **"Restructuring" in every year.** Treated here as an ordinary cost.
- **Share-based pay excluded from "adjusted" profit.** Treated as a real cost.

Reading: *mixed* quality. Reported profit is the base for valuation; the
company's adjusted figure is not used.

### 5. Capital allocation (`capital-allocation`)

In Y3, dividends (22) and buybacks (33) exceeded free cash flow (40); debt rose by
10. Buybacks cut shares by 3% in two years despite continuing share-based pay.
Two years cannot show whether this added value.

### 6. Multiples (`valuation-multiples`)

Price 28.00 (*Synthetic*, same date as Y3 balance sheet) × 97 = 2,716; + net debt
250 = EV 2,966.

| Multiple | Synthetic Components | Four synthetic peers |
|---|---|---|
| EV ÷ EBITDA | 14.2× | 9.5×, 11.0×, 12.0×, 13.5× (median 11.5×) |
| EV ÷ EBIT | 18.4× | not given |
| P/E | 25.4× | not given |
| Free-cash-flow yield | 1.5% | not given |

Implied value at peer EV ÷ EBITDA: 17.89 (lowest) to 26.51 (highest), 22.20 at the
median. Peers' growth and returns are not given, so the premium cannot be
explained or rejected: recorded as *Unknown*.

### 7. DCF (`dcf-valuation`)

Assumptions (all *Assumption*, chosen for illustration): growth 9, 8, 7, 6, 5%;
operating margin 16%; tax 25%; sales-to-capital 1.2; WACC 9%; terminal growth 2.5%;
terminal ROIC on new capital 12%; mid-year discounting.

| | Value |
|---|---|
| Enterprise value | 1,736 |
| Terminal value share | 81% (above the 75% warning level) |
| Implied exit multiple, terminal value ÷ Y5 EBIT | 2,079 ÷ 222 = 9.4× (today: 18.4×) |
| Value per share | **15.32** |
| Range in the WACC × growth table | 12.38 to 20.64 |
| Margin 14% / 18% | 12.73 / 17.91 |

**Reverse DCF.** To reach 28.00 with these other assumptions, revenue must grow
about 29% a year for five years, or the margin must reach about 26% at the base
growth. Against 10-13% growth and a 16% margin in the record, both are far
outside the company's history.

## Output (`investment-thesis`, summary)

| Item | Entry |
|---|---|
| Research conclusion | **Price above most research values** |
| What the price implies | About 29% growth a year for five years, or a 26% margin |
| Values | DCF 12.38-20.64; peer multiples 17.89-26.51; price 28.00 |
| Point of difference | The record shows good returns but weakening cash conversion; the price assumes acceleration |
| Disconfirming evidence | Organic growth above 20% in each of the next two years, with receivable days back below 65 |
| Missing research | Peers' growth and returns; notes on receivables and restructuring; covenants; guidance |
| Statement | Research on synthetic data; not a recommendation |

## What to notice

- **A good business and an expensive price are separate questions.** ROIC of
  15% and a demanding valuation are both true here.
- **The reverse DCF is the most useful number.** It turns "expensive" into a
  claim that can be checked against history.
- **Adjusted profit flattered every year.** Recurring costs excluded every year
  are costs.
- **Profit rose while free cash flow fell.** The statements alone, linked
  properly, showed it.
