# Column synonyms

| Field | Value |
|---|---|
| Scope | Common source column names and the standard field they usually mean. A starting point for mapping, never a substitute for checking the values |
| Used by | `market-data-inspection` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

Matching is case-insensitive and ignores spaces, underscores and
punctuation.

| Standard field | Common names | Check before accepting |
|---|---|---|
| `timestamp` | date, time, datetime, timestamp, t, ts, time_utc, trade_date | Is it the bar start, bar end or session date? (see `timestamp-integrity`) |
| `open` | open, o, open_price, first | — |
| `high` | high, h, max | ≥ open and close on sampled rows |
| `low` | low, l, min | ≤ open and close on sampled rows |
| `close` | close, c, last, price, close_price, settle, settlement | "price" or "last" may be a trade price, mid or settlement; "settle" for futures is not the last trade |
| `adj_close` | adj close, adj_close, adjusted, adjusted_close, adjclose | Adjusted for what: splits only, or splits and dividends? |
| `volume` | volume, vol, v, qty, quantity, shares | Units: shares, contracts, lots or currency value? |
| `symbol` | symbol, ticker, code, instrument, isin, figi, ric, secid | Identifier type matters; tickers are reused and changed over time |
| `exchange` | exchange, venue, mic, market | — |
| `currency` | currency, ccy, curr | Minor units (e.g. pence) vs major units |
| `vwap` | vwap, avg_price, average_price | Over what period? |
| `open_interest` | oi, open_interest | Futures and options only |
| `bid` / `ask` | bid, ask, offer, bid_price, ask_price | Quotes, not trades |

If a column fits none of these, keep it as an extra field with its original
name. Never drop a column during mapping.
