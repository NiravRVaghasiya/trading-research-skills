# Growth measures

| Field | Value |
|---|---|
| Scope | Output, activity and survey measures of economic growth |
| Used by | `macro-indicator-analysis` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## Measures

| Measure | What it is | Notes |
|---|---|---|
| Real GDP | Inflation-adjusted output | Quarterly in most countries; heavily revised; known only weeks after the quarter |
| GDP components | Consumption, investment, government, net exports, inventories | Inventories and net exports swing growth without showing demand |
| Final sales to private domestic buyers | GDP excluding inventories, government and trade | A steadier guide to private demand |
| Gross domestic income | Output measured from incomes | Should equal GDP in principle; the gap (statistical discrepancy) is informative |
| Industrial production | Output of factories, mines and utilities | Monthly; a small and cyclical share of most economies |
| Retail sales | Spending at shops, usually nominal | Deflate before reading as volume |
| Purchasing managers' and business surveys | Share of firms reporting better versus worse conditions | Timely; a diffusion index (50 is the usual dividing line) measures breadth, not size |
| Nowcasts | Model estimates of current-quarter GDP from monthly data | Model output, not data; label *Estimated* and name the model owner |

## Reading growth

- Use **real** (inflation-adjusted) figures for growth; nominal growth mixes
  prices and volume.
- Distinguish level from rate: output can be falling from a high level.
- Compare GDP with income and with surveys; persistent gaps signal
  measurement problems.
- **Diffusion indices:** a reading of 52 means slightly more firms report
  improvement than decline. It says little about how much output grew.

## Synthetic example

Real GDP index: Q1 100.0, Q2 100.5. Quarterly change 0.5%; annualised
(1.005^4 − 1) ≈ 2.0%. If inventories added 0.4 points of the annualised rate,
final demand grew about 1.6% annualised.

## Common mistakes

- Comparing annualised quarterly growth (US convention) with quarter-on-quarter
  growth (common in Europe) without converting.
- Reading a survey value of 48 as "output fell 2%".
- Using the latest revised GDP to describe what was known at the time.
