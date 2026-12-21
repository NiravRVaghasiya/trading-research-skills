# A takeover rumour: verifying reports before analysing the event

| Field | Value |
|---|---|
| Demonstrates | Skills `news-research`, `source-verification` (with reference `source-tiers.md`), `corporate-event-analysis` (0.1.0) |
| Data | **Synthetic.** A made-up company, "Synthetic Freight", made-up outlets ("Outlet A", "Outlet B", "Outlet C"), a made-up social-media account and made-up prices. No real company, outlet, person or headline is described or quoted |
| Period and frequency | Two trading days, Day 1 and Day 2; times in one stated time zone (exchange local time) |
| Key assumptions | Market-adjusted abnormal returns (stock return minus index return); no browsing, all items supplied by the user |
| How figures were produced | By hand, re-checked with a short Python calculation |
| Date written | 2026-12-20 |

> This example shows a method. It is not evidence that any strategy or
> security will perform well, and it is not a recommendation.

## Scenario

"Synthetic Freight is up 8% today on takeover talk at 40 a share. Is the deal
real, and what is the spread worth?"

## Input data (*Synthetic*, supplied by the user)

| # | Item | Publication time | Sourcing |
|---|---|---|---|
| 1 | Social-media post by an account with no stated identity: "Synthetic Freight getting a 40/share bid, announcement imminent" | Day 1, 09:12 | None |
| 2 | Outlet A (established outlet): Synthetic Freight is exploring a sale after approaches from a buyer, according to people familiar with the matter; no price mentioned | Day 1, 11:40 | Anonymous, own reporting |
| 3 | Outlet B (aggregator): repeats Outlet A's story, adds "at a reported 40 per share" without a source | Day 1, 12:05 | Cites Outlet A |
| 4 | Company statement on the exchange's announcement service: confirms "preliminary discussions with a potential acquirer"; "no certainty that any offer will be made"; no terms | Day 1, 15:30 (during trading; the exchange closes at 16:00) | Primary disclosure |
| 5 | Outlet C (established outlet): talks have stalled over price, citing two people familiar with the matter | Day 2, 10:15 | Anonymous, own reporting |
| 6 | Article dated 18 months earlier saying Synthetic Freight "rejected a bid last year", re-shared on Day 1 | Originally 18 months before Day 1 | Recirculated |

Prices (*Synthetic*): stock close before Day 1 = 33.33; Day 1 close 36.00
(+8.0%); index Day 1 +0.3%. Day 2 stock close 33.84 (−6.0%); index −0.2%.

## Walk-through

1. **Restate the claims** (`source-verification`, step 1). Two separate
   claims: (a) the company is in sale talks; (b) a price of 40 per share.
2. **Trace origins** (step 2). Claim (a) first appears with sourcing in item 2.
   Claim (b) first appears in item 1, an anonymous post; item 3 repeats it
   with no source.
3. **Primary source** (step 3). Item 4 confirms (a) in part: "preliminary
   discussions". It confirms no price and no offer.
4. **Independence** (step 4). Item 3 cites item 2: one source, not two.
   Items 2 and 5 are separate reporting by different outlets.
5. **Timing** (step 5). Item 6 is **Stale**: first public 18 months earlier.
   It is not evidence of current talks.
6. **Conflicts** (step 6). Item 5 says talks stalled; item 4 says talks exist.
   They can both be true; the status of "talks are progressing" is
   *Disputed*.
7. **Assign status** (Methods table):

| Claim | Status | Reason |
|---|---|---|
| Sale talks exist | **Confirmed** | Company statement, item 4 |
| An offer will be made | **Disputed** | Company says no certainty; Outlet C says stalled |
| Price is 40 per share | **Unverified** | Anonymous post; repeated once without a source |
| Company rejected a bid | **Stale** | 18-month-old item recirculated |

8. **Reaction** (`corporate-event-analysis`, step 5; market-adjusted).
   Day 1: 8.0% − 0.3% = **+7.7%**. Day 2: −6.0% − (−0.2%) = **−5.8%**. The
   timing fits the reports (item 2 before the Day 1 close; item 5 during
   Day 2), but the sequence shows association, not proof of cause
   (`news-research`, step 8).
9. **Deal spread** (`corporate-event-analysis`, step 6). Not computed. There
   are no agreed terms, and the only price is *Unverified*. A "spread to 40"
   would treat a rumour as an agreed term, which the skill forbids. Record
   instead: implied odds cannot be estimated until terms are announced.

## Output (`news-research` brief, with event file summary)

| Item | Entry |
|---|---|
| Brief | Synthetic Freight confirmed preliminary sale talks on Day 1. No offer, price or buyer is confirmed. A report on Day 2 says talks stalled. The widely shared price of 40 traces to one anonymous post |
| Timeline | Items 1-6 above, each with time, tier and status |
| Stale item | The "rejected a bid" story is 18 months old |
| Price timing | +7.7% abnormal on Day 1, −5.8% on Day 2 (*Derived*, market-adjusted) |
| Event status | *Confirmed*: talks. *Not yet an event with terms* |
| Deal spread | *Unavailable*: no agreed terms |
| What would change it | A formal offer announcement with price and conditions (then compute the spread); a company statement ending talks |
| Coverage | Six supplied items only; no browsing; later items may exist |

## What to notice

- **Many reports, few sources.** Items 1 and 3 add no independent evidence.
- **The company's own words limit the claim.** "Preliminary discussions" and
  "no certainty" are what is confirmed, nothing more.
- **The price was the weakest part, and the most quoted.**
- **The analysis stops where the evidence stops.** No spread or completion
  odds without terms.
