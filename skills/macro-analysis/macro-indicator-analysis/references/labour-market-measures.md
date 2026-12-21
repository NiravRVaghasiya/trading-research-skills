# Labour-market measures

| Field | Value |
|---|---|
| Scope | Employment, unemployment, wages and how to cross-check them |
| Used by | `macro-indicator-analysis` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## Measures

| Measure | What it is | Notes |
|---|---|---|
| Payroll employment | Jobs counted from a survey of employers | Revised; sampling error is large relative to one month's change |
| Household-survey employment | People employed, from a survey of households | Noisier month to month; counts self-employed |
| Unemployment rate | Unemployed ÷ labour force | Can fall because people stop looking for work |
| Participation rate | Labour force ÷ working-age population | Affected by ageing; read with the unemployment rate |
| Initial jobless claims | New claims for unemployment benefit, usually weekly | Timely; affected by holidays and state rules |
| Job openings, quits | Unfilled vacancies; voluntary leavers | Tightness; quits often lead wage growth |
| Wages and labour costs | Average hourly earnings, wage indices, employment cost indices | Composition shifts distort averages (low-paid job losses raise the average) |

## Reading a jobs release

1. Compare the payroll change with the usual sampling error and with the
   three-month average.
2. Note revisions to the previous two months: they can outweigh the new
   figure.
3. Check that the household survey, claims and openings point the same way.
4. Read the unemployment rate with participation.
5. Read wages with hours worked and composition.

## Rules of thumb that need care

The **Sahm rule** flags a likely start of a US recession when the three-month
average unemployment rate rises at least 0.5 percentage points above its
lowest three-month average of the previous 12 months (Sahm, C., 2019,
"Direct Stimulus Payments to Individuals", in *Recession Ready*, Brookings
Institution / The Hamilton Project). It was built on US history with a small
number of recessions. A rise in unemployment driven by labour-force growth
rather than job losses can trigger it falsely. Treat it as one input, not a
verdict.

## Common mistakes

- Reading one month's payroll figure as a trend.
- Using the revised payroll history in a backtest.
- Treating a falling unemployment rate as strength without checking
  participation.
