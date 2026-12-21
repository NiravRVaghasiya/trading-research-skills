# Backtest bias checklist

| Field | Value |
|---|---|
| Scope | Biases that make a historical simulation look better than it could have been; how to detect and reduce each |
| Used by | `backtest-design` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

Give each row a status: **Clean** (checked, how), **Found** (effect, fix) or
**Not checked** (why).

| Bias | How it enters | How to detect | How to reduce |
|---|---|---|---|
| Look-ahead | Filling at the close that produced the signal; using the day's high before it occurred; full-sample averages; restated fundamentals | Compare each input's publication time with the decision time; delay signals one bar and see whether the result collapses | Lag every input to when it was known |
| Execution timing | Assuming a fill earlier in the same bar that completed the signal | Trace three trades by hand against the bars | Earliest fill at the next bar's open, unless the execution model justifies otherwise |
| Survivorship | Testing today's index members or listed companies | Count names that disappear during the test: zero is a warning | Membership as known at each date |
| Delisted securities | Positions vanish without their final loss | Look for holdings whose prices stop | Use delisting returns; if unknown, apply a stated loss and a harsher case |
| Data snooping | Trying many rules on one history and keeping the best | Ask for the number of versions tried | Trial budget, reserved data, stricter threshold |
| Selection | Choosing the instrument, dates or benchmark because the result is good | Ask why each was chosen, and when | Choose by rule before testing; show the rejected ones |
| Parameter overfitting | Tuning until the curve is smooth | Large loss of performance at neighbouring values | Few parameters, stable regions, unseen data |
| Corporate actions | Unadjusted splits create false signals; adjusted prices give wrong share counts and fees | Compare large moves with a split and dividend list | Adjusted prices for signals; traded prices for units, fees and fills; book dividends once only |
| Missing data | Filled prices create fake calm or tradable days | List gaps; check for fills on filled bars | Never trade on a filled bar |
| Trading calendars | Combining markets with different holidays or close times | Look for returns of exactly zero, or leads that vanish with a one-day lag | Separate calendars; align by availability time |
| Transaction costs | Ignored, or too low for the turnover | Compute the break-even cost | Base case plus at least 2× |
| Liquidity | Orders larger than the market could absorb | Order size ÷ bar volume | Participation cap; add impact |
| Short selling | Assuming every stock can be borrowed free | List shorts in small or distressed names | Borrow fee, availability and buy-in rule |
| Backfill | A data vendor adds history for successes only | Compare the vendor start date with the listing date | Use data from the vendor's inclusion date |

## Dividends: avoid counting twice

Use **either** total-return (dividend-adjusted) prices and no separate cash
dividend, **or** split-adjusted prices plus dividends booked as cash on the
ex-date. Using both counts the dividend twice; using neither omits it.

## Size of the delisting effect: a worked illustration

*Synthetic:* an equal-weighted list of 50 names, of which 2 fail during the year
with a 100% loss, while the other 48 return 10%. True result: (48 × 10% − 2 ×
100%) / 50 = 5.6%. Testing only the survivors reports 10%.

## Sources

- Brown, S., Goetzmann, W., Ibbotson, R. and Ross, S. (1992). "Survivorship
  Bias in Performance Studies." *Review of Financial Studies*, 5(4), 553-580.
- Shumway, T. (1997). "The Delisting Bias in CRSP Data." *Journal of Finance*,
  52(1), 327-340.
- White, H. (2000). "A Reality Check for Data Snooping." *Econometrica*, 68(5),
  1097-1126.

Bibliographic details were checked; the papers' results were not reproduced.
