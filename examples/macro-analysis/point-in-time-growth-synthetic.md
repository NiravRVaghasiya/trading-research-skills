# First release or latest vintage: how revisions change a macro signal

| Field | Value |
|---|---|
| Demonstrates | Skills `macro-indicator-analysis` (with reference `release-vintages.md`), `business-cycle-analysis`, `market-regime-analysis` (0.1.0) |
| Data | **Synthetic.** Eight quarters of a made-up country's real GDP growth, with a first release and a "latest vintage" written by hand. No real economy is described |
| Period and frequency | Quarterly, Q1 to Q8 of two synthetic years (Y1, Y2); annualised quarterly growth in percent |
| Key assumptions | First release 30 days after the quarter ends; all revisions arrive in an annual revision published 31 July Y3; one simple rule ("flag a contraction when the latest known quarter is negative") |
| How figures were produced | By hand, re-checked with a short Python calculation |
| Date written | 2026-12-20 |

> This example shows a method. It is not evidence that any strategy or
> security will perform well, and it is not a recommendation.

## Scenario

"I want to switch my portfolio to defensive when GDP growth turns negative. I
downloaded the GDP series today. How would the rule have worked?"

## Input data (*Synthetic*)

| Quarter | Release date of first estimate | First release (%) | Latest vintage, as of Y3 (%) | Revision (points) |
|---|---|---|---|---|
| Q1 Y1 | 30 Apr Y1 | 2.1 | 2.4 | +0.3 |
| Q2 Y1 | 30 Jul Y1 | 1.8 | 1.2 | −0.6 |
| Q3 Y1 | 30 Oct Y1 | 0.6 | −0.4 | −1.0 |
| Q4 Y1 | 30 Jan Y2 | 0.4 | −0.8 | −1.2 |
| Q1 Y2 | 30 Apr Y2 | −0.3 | 0.5 | +0.8 |
| Q2 Y2 | 30 Jul Y2 | 1.5 | 1.9 | +0.4 |
| Q3 Y2 | 30 Oct Y2 | 2.0 | 2.2 | +0.2 |
| Q4 Y2 | 30 Jan Y3 | 2.2 | 2.2 | 0.0 (not yet revised) |

## Walk-through

1. **Identify the series** (`macro-indicator-analysis`, step 1). The
   downloaded file is the **latest vintage**. It holds no release dates and no
   earlier values. Without the first-release column, the series would be
   labelled *Latest vintage only* and not used for a backtest.
2. **Check one transformation.** Q4 Y2: index level 100.00 in Q3, 100.54 in
   Q4. Annualised: 1.0054⁴ − 1 = 2.18%, shown as 2.2%.
3. **Run the rule on the latest vintage** (what the user's download shows):
   contraction flagged for Q3 Y1 and Q4 Y1. A backtest would switch to
   defensive on 30 Oct Y1.
4. **Run the rule point-in-time** (`release-vintages.md`, "Building a
   point-in-time series"). On 30 Oct Y1 the only known Q3 figure was +0.6%:
   no flag. On 30 Jan Y2, Q4 was +0.4%: no flag. On 30 Apr Y2, Q1 Y2 was first
   published at −0.3%: **flag**. On 30 Jul Y2, Q2 Y2 was +1.5%: flag off.
5. **Compare.**

| Decision date | Value known then (first release) | Point-in-time flag | Latest-vintage value | Latest-vintage flag |
|---|---|---|---|---|
| 30 Oct Y1 | +0.6 | No | −0.4 | **Yes** |
| 30 Jan Y2 | +0.4 | No | −0.8 | **Yes** |
| 30 Apr Y2 | −0.3 | **Yes** | +0.5 | No |
| 30 Jul Y2 | +1.5 | No | +1.9 | No |

   The two versions disagree on three of eight decision dates. The latest
   vintage puts the switch two quarters early, at the real slowdown, which no
   investor could have seen; the real-time rule switched late, after the
   slowdown, on a figure later revised away.
6. **Size the revisions.** Mean absolute revision over the seven revised
   quarters = (0.3 + 0.6 + 1.0 + 1.2 + 0.8 + 0.4 + 0.2) ÷ 7 = 0.64 points. Three
   first releases (0.6, 0.4 and −0.3) were within that distance of zero, so
   their sign could easily change
   (`macro-indicator-analysis`, decision "Unreliable figure").
7. **Cycle reading in real time** (`business-cycle-analysis`). On 30 Jan Y2
   the first releases showed growth slowing from about 2% to 0.4%: a
   **slowdown**, with **contraction** a possible alternative. Only the annual
   revision on 31 July Y3 showed two negative quarters. A phase label of
   "contraction" for Q3-Q4 Y1 is *Descriptive only* before that date
   (`market-regime-analysis`, never-broken rule).

## Output

| Item | Entry |
|---|---|
| Reading | The rule cannot be judged on the downloaded series: it holds the latest vintage only |
| Point-in-time result | One flag, on 30 Apr Y2, lasting one quarter |
| Latest-vintage result | Flags on 30 Oct Y1 and 30 Jan Y2; uses values published 31 Jul Y3 |
| Difference | Three of eight decisions; the latest vintage shows foresight of 21 months or more |
| Revision size | Mean absolute 0.64 points; larger than many quarterly values near zero |
| Data labels | All values *Synthetic*; flags *Derived* |
| Limitations | Eight quarters, one downturn: no evidence for or against the rule |

## What to notice

- **The download looked like history but was not.** A series fetched today
  contains values nobody had at the time.
- **Look-ahead made the rule look better.** It "saw" the downturn early and
  avoided a false signal later.
- **Revisions can be as large as the signal.** A rule that depends on the
  sign of a figure near zero is fragile.
- **Without release dates, stop.** The skill says to ask for vintages or
  release dates before a backtest, not to proceed silently.
