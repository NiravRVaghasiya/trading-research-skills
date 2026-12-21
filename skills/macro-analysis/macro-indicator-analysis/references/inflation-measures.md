# Inflation measures

| Field | Value |
|---|---|
| Scope | Which inflation measures to read, how they differ, and what can mislead |
| Used by | `macro-indicator-analysis` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## Measures

| Measure | What it is | Notes |
|---|---|---|
| Headline consumer price index | Price change of a fixed basket bought by households | Moved strongly by energy and food |
| Core | Headline excluding volatile items (usually food and energy) | Better guide to trend; definitions differ by country |
| Trimmed mean, median | Drops the largest and smallest component changes each month | Less affected by one-off price jumps |
| Consumption deflator | Prices of all personal consumption, with weights that change | Different weights from the CPI; some central banks target it |
| Producer prices | Prices received by producers | Can lead consumer goods prices; weak link to services |
| Wages, unit labour costs | Labour cost per hour or per unit of output | Main driver of services inflation over time |
| Expectations | Surveys of households, firms, forecasters; market breakevens | Breakevens include risk and liquidity premiums (`rates-yield-curve`) |

## Reading the components

- **Goods versus services:** goods react to supply chains and commodity
  prices; services follow wages and are slower to change.
- **Shelter or housing:** in some indices this is estimated from rents and
  lags market rents by many months.
- **Administered prices and taxes:** a tax change or regulated price can move
  the index once; it is not a trend.
- **Breadth:** a rise driven by one or two components differs from a rise
  across most of the basket.

## Base effects

Year-on-year inflation compares with the same month a year earlier. If prices
jumped a year ago, year-on-year inflation falls when that month drops out,
even if prices rise at the same pace now.

*Synthetic example:* monthly changes for the last 12 months are 0.2% each,
except 1.0% twelve months ago. Year-on-year ≈ 3.2%. Next month, if prices rise
0.2% again, the 1.0% drops out and year-on-year falls to about 2.4%, with no
change in current inflation.

## Common mistakes

- Calling a fall in year-on-year inflation "prices falling". Prices are
  still rising, only more slowly.
- Comparing core measures across countries with different definitions.
- Annualising one month (×12) and treating it as a trend.
