# Level identification methods

| Field | Value |
|---|---|
| Scope | Methods for producing candidate support and resistance levels, each with its known weaknesses |
| Used by | `support-resistance-research` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

| Method | How | Known at | Weaknesses |
|---|---|---|---|
| Confirmed swing points | Swing highs/lows by a stated rule (k-bar pivot: swing at bar p if its high/low is the extreme of bars p−k..p+k) | Confirmation bar p + k | Rule-dependent; many small swings in chop |
| Swing clusters | Group swing prices within the zone width; the cluster's average is the level | When the latest swing in the cluster is confirmed | Cluster choice is sensitive to width |
| Prior period extremes and closes | Previous day/week/month high, low, close | After that period closes | Many such levels exist; use only the nearest |
| Volume-at-price area | Sum volume by price bins over the lookback (from bars, assign each bar's volume to its typical price, or spread it across its range); high-volume bins are candidate levels | At the end of the lookback window used | Approximation from bars; true volume profile needs trade data |
| Round numbers | Prices ending in 00, 50, etc., relative to the price scale | Always | Convention only; evidence weak by itself |
| Moving averages | Widely used MAs (e.g. 50, 200) as dynamic levels | Each bar | Many MAs exist; selecting the one that "worked" is hindsight |
| Gaps | Unfilled gap edges | When the gap occurs | Gaps fill or not for many reasons |

## Avoiding hindsight

- When describing what a level did on date X, use only levels known by X.
- Record which methods were tried. If many were tried and one is reported,
  say so.
- Prefer levels identified before a test period when evaluating them.
