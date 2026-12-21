# Check catalogue

| Field | Value |
|---|---|
| Scope | Every check used by `data-quality-audit`: what it tests, default threshold, default severity, and a spreadsheet formula for hosts that cannot run code |
| Used by | `data-quality-audit` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

Thresholds are **screening defaults**: they find rows worth a closer look.
They are not market facts. Change them with the user when the instrument or
frequency calls for it, and report the values used.

## Spreadsheet layout assumed by the formulas

Row 1 holds headers. Data starts in row 2, sorted oldest first.

| Column | A | B | C | D | E | F | G |
|---|---|---|---|---|---|---|---|
| Field | Date | Open | High | Low | Close | Volume | Adj close |

Put each formula in an empty helper column in the row shown, copy it down,
then count `TRUE` results with `=COUNTIF(<helper column>,TRUE)`. Formulas
work in current Excel and Google Sheets; formulas marked *array* may need
Ctrl+Shift+Enter in older Excel or `ARRAYFORMULA(...)` in Google Sheets.
Change the column letters to match the user's file. In locales that use
a decimal comma, spreadsheets separate arguments with `;` instead of `,`.

If the host can run code, implement the same definitions in code and show
the code. The definitions below, not the formulas, are authoritative.

## S. Structure

| ID | Check | Definition | Default flag | Default severity | Spreadsheet (row) |
|---|---|---|---|---|---|
| S1 | Timestamps parse | Every timestamp is a valid date or date-time | Any row fails | Critical | `=NOT(ISNUMBER(A2))` (2) |
| S2 | Time order | Each timestamp is later than the one before | Any row not later | Critical if analysed as-is; Minor if only unsorted and sortable | `=A3<=A2` (3) |
| S3 | Duplicate timestamps | The same timestamp appears more than once (per symbol) | Any | Major; Critical if duplicates have different values | `=COUNTIF($A:$A,A2)>1` (2) |
| S4 | Mixed frequency | Spacing between rows is consistent with one frequency | Spacings that fit no single frequency (e.g. daily rows mixed with hourly) | Major | `=A3-A2` (3), then review the distinct values |
| S5 | Mixed timezone or DST artefacts (intraday) | Missing or duplicated hour near clock-change dates; session times shift by one hour | Any | Minor; Major if it moves bars across sessions | Manual: inspect rows near clock-change dates |

## C. Completeness

| ID | Check | Definition | Default flag | Default severity | Spreadsheet (row) |
|---|---|---|---|---|---|
| C1 | Missing sessions (weekday markets, daily bars) | Expected business days between consecutive rows that have no row | Any gap | Minor if missing sessions are under 0.5% of the total and no gap exceeds 3 sessions; otherwise Major | `=NETWORKDAYS(A2,A3)-2` (3), flag `>0`. With a holiday list in a range named `Holidays`: `=NETWORKDAYS(A2,A3,Holidays)-2`; without one, holidays appear as gaps |
| C1b | Missing sessions (markets open every day) | Calendar days between rows with no row | Any gap | As C1 | `=A3-A2-1` (3), flag `>0` |
| C2 | Blank or non-numeric values | Any price or volume field empty or not a number | Any | Major for prices; Minor for volume | `=COUNT(B2:F2)<5` (2) |
| C3 | History coverage | First and last timestamp cover the period the intended use needs | Shorter than needed | Major | Read first and last date |

## V. Validity

| ID | Check | Definition | Default flag | Default severity | Spreadsheet (row) |
|---|---|---|---|---|---|
| V1 | OHLC relationship | High ≥ max(Open, Close) and Low ≤ min(Open, Close). Together these also guarantee High ≥ Low | Any row fails | Major; Critical above 1% of rows. A failure by one price tick may be rounding: Minor | `=OR(C2<MAX(B2,E2),D2>MIN(B2,E2))` (2) |
| V2 | Non-positive price | Any of O, H, L, C ≤ 0 | Any | Critical. Exception: some futures and spread instruments can trade at or below zero; confirm with the user | `=MIN(B2:E2)<=0` (2) |
| V3 | Negative volume | Volume < 0 | Any | Major | `=F2<0` (2) |
| V4 | Zero volume | Volume = 0 on a trading row | Any | Minor; Info for instruments with no meaningful volume (many FX and index series) | `=F2=0` (2) |

## P. Plausibility

| ID | Check | Definition | Default flag | Default severity | Spreadsheet (row) |
|---|---|---|---|---|---|
| P1 | Extreme return | Simple close-to-close return r = Close(t) / Close(t-1) − 1 | Daily bars: \|r\| > 20%. Other frequencies: agree a level with the user. Code path, optional: robust z-score \|r − median(r)\| / (1.4826 × MAD(r)) > 8, where MAD is the median absolute deviation from the median | Info until investigated; Critical if confirmed as an error | Return in H: `=E3/E2-1` (3); flag `=ABS(H3)>0.2` |
| P2 | Possible split or unit change | Close(t)/Close(t−1) within 2% of a common split or unit ratio: 1.5, 2, 3, 4, 5, 10, 100, or the inverse of one of these | Any | Major until explained; Critical if confirmed and the series is used unadjusted for returns | Ratio in I: `=E3/E2` (3); flag *array* `=MIN(ABS(I3*{1.5,2,3,4,5,10,100}-1),ABS(I3/{1.5,2,3,4,5,10,100}-1))<0.02` |
| P3 | Flat run | Same close on many consecutive rows, which often means stale or forward-filled data | Run of 5 or more rows (daily bars) | Major | Run length in J: `=IF(E3=E2,J2+1,1)` (3), with `J2` = 1; flag `>=5` |
| P4 | Volume spike | Volume above 10 × the median of the previous 20 rows | Any | Info; often a real event, but check with P1 and P2 | `=F22>10*MEDIAN(F2:F21)` (22) |
| P5 | Bar on a closed day | Daily row dated Saturday or Sunday for a weekday-only market | Any | Major; often a timezone shift of every row | `=WEEKDAY(A2,2)>5` (2) |

**Reading P1 and P2 together.** A split usually shows in the open as well as
the close, often with a change in volume level, while the adjusted close
moves normally across the date. A data error often shows in one field only
and reverses on the next row. Describe either as *possible* until the user
or a cited source confirms it.

## A. Adjustment and unit consistency

| ID | Check | Definition | Default flag | Default severity | Spreadsheet (row) |
|---|---|---|---|---|---|
| A1 | Adjusted-to-close ratio | Ratio Adj close / Close. In a typical back-adjusted series it stays constant between dividend or split dates and equals 1 on the latest rows | Ratio changes on more than 10% of rows, or never reaches 1 at the end, or is above 1 (possible reverse split or a different adjustment method) | Major | Ratio in K: `=G2/E2` (2); change flag `=ABS(K3/K2-1)>0.000001` (3) |
| A2 | Mixed currency or units | More than one currency, or a price level that shifts by about 100× (e.g. pence and pounds) | Any | Critical if analysed as one series | Count distinct currencies if a currency column exists; P2 catches 100× shifts |
| A3 | Multiple instruments | More than one symbol in the file | Any | Critical if there is no symbol column to separate them: stop and ask | Count distinct symbols |
| A4 | Adjusted and unadjusted mixed | One price column switches between adjusted and unadjusted values partway through | P2 flags in a series the user says is adjusted | Critical | From P2 and A1 |

## B. Bias and provenance risks

These need questions and judgement more than formulas.

| ID | Risk | What to check | Default severity |
|---|---|---|---|
| B1 | Timestamp convention | Does the timestamp mark the bar's start or end? A signal computed from a bar's close cannot be acted on before that close | Major if unknown and the use is a backtest |
| B2 | Adjustment look-ahead | Back-adjusted prices before a later split or dividend use information from after that date. Fine for returns; wrong for rules based on price level (e.g. "price above 5") or for reconstructing historical order prices | Major for price-level rules; Info for returns |
| B3 | Survivorship | For a list of instruments: how was the list chosen? Today's members applied to the past exclude delisted names and inflate results | Major for multi-instrument backtests |
| B4 | Source and freshness | Is the source known? Is the last timestamp recent enough for the use? | Info; Major if the use needs current data and the data is Stale |
| B5 | Revisions | Has the provider changed history between downloads? Compare overlapping rows if two downloads exist | Major if differences found |

## X. Cross-source check (only when a second source is provided)

| ID | Check | Definition | Default flag | Default severity |
|---|---|---|---|---|
| X1 | Value agreement | For matching timestamps, compare closes: \|close₁ / close₂ − 1\| | Above 0.5% | Major; first rule out different adjustment, currency or session close times |
| X2 | Coverage agreement | Timestamps present in one source but not the other | Any | Minor; Major if many |
