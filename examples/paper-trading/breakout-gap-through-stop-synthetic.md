# A paper breakout trade that gaps through its stop

| Field | Value |
|---|---|
| Demonstrates | Skills `paper-trade-planning` (with reference `order-ticket.md`), `risk-reward-scenarios`, `paper-position-monitoring` (with reference `fill-rules.md`), `trade-journaling`, `trade-review` (all 0.1.0); template `templates/trade-journal.md` |
| Data | **Synthetic.** Made-up daily bars for an invented instrument "SYN". No real security is described |
| Period and frequency | Four daily bars after the plan, plus summary figures for the 60 bars before it |
| Key assumptions | Paper account 100,000; risk 0.5% (500) per trade; slippage 0.02 per unit per side; no commission; fill convention next-bar, adverse when ambiguous |
| How figures were produced | Python (standard library) from the tables below; every figure re-checked by hand |
| Date written | 2026-12-21 |

> This example shows a method. It is not evidence that any strategy or
> security will perform well, and it is not a recommendation. Every trade
> here is **PAPER - hypothetical, no order sent**.

## Scenario

"SYN keeps pushing against 49.95. I want to paper trade a breakout before I
ever risk money on this setup. Plan it, track it with the prices I send you,
and review it when it's done."

## Input data (*Synthetic*)

Before the plan (from 60 user-supplied bars): last close 49.80; 20-day high
49.95; 10-day low 48.10; largest past overnight gap −6.0% of the previous
close.

User's written setup: buy stop at 50.00, just above the 20-day high; stop
48.00, just below the 10-day low; target 55.00; time exit after 10 bars; the
stop is never moved.

| Bar | Open | High | Low | Close |
|---|---|---|---|---|
| D1 | 49.60 | 50.40 | 49.50 | 50.20 |
| D2 | 50.30 | 51.10 | 50.10 | 50.90 |
| D3 | 50.70 | 50.80 | 49.90 | 50.00 |
| D4 | 46.80 | 47.30 | 46.10 | 46.90 |

## Walk-through

1. **Plan** (`paper-trade-planning`). Rule source: the user's written
   setup, recorded as *Discretionary - written rule*, version 0.1.0. Entry
   condition (a break above 49.95) is not yet met; the buy stop waits for
   it. Invalidation: a close below 48.10 before entry cancels the plan.
2. **Size** (step 6). Per-unit risk = 50.00 − 48.00 + 2 × 0.02 = 2.04.
   Units = floor(500 ÷ 2.04) = floor(245.1) = **245**. 1R = 2.04 × 245 =
   **499.80** (*Derived*).
3. **Risk and reward** (`risk-reward-scenarios`). Reward per unit =
   55.00 − 50.00 − 0.04 = 4.96; ratio 4.96 ÷ 2.04 = 2.43; break-even win
   rate 1 ÷ 3.43 = **29%**. Gap row: a −6.0% gap from 50.00 opens at 47.00;
   exit 46.98; loss (50.02 − 46.98) × 245 = 744.80 = **1.49R**, labelled
   "largest gap in 60 bars, not a bound". No probabilities were supplied,
   so no expected value is computed.
4. **Ticket** (`order-ticket.md`). PT-SYN-001-E1: buy stop 245 at 50.00,
   valid from D1, good for 5 bars; linked sell stop 48.00 and sell limit
   55.00, one cancels the other, active after the entry fills. Checklist
   item 6 (known events) is **Not checked**: the user had no event
   calendar. Plan frozen before D1.
5. **Monitoring** (`paper-position-monitoring`, `fill-rules.md`):

   | Bar | Event | Price | Paper P&L | R |
   |---|---|---|---|---|
   | D1 | High 50.40 ≥ 50.00, open below: entry fills at 50.00 + 0.02 | 50.02 | +44.10 at close 50.20 | +0.09 |
   | D2 | No trigger; best price so far 51.10 | | +215.60 at close 50.90 | +0.43 |
   | D3 | No trigger. User asks to lower the stop to 47.00 "to give it room"; the plan forbids moving it. The request is recorded; the user keeps the plan | | −4.90 at close 50.00 | −0.01 |
   | D4 | Open 46.80 ≤ stop 48.00: gap past the stop, exit at open − 0.02 | 46.78 | **−793.80** realised | **−1.59** |

   Realised P&L = (46.78 − 50.02) × 245 = −3.24 × 245 = −793.80. The gap
   from D3's close was 46.80 ÷ 50.00 − 1 = **−6.4%**, larger than any gap in
   the 60 bars before the plan. Cause: *Unavailable* (the synthetic data
   includes no news).
6. **Journal** (`trade-journaling`): entries *Plan*, *Entry* (D1),
   *Update* (D2), *Update* with the stop request noted (D3), *Exit* (D4).
   Summary row: PT-SYN-001, PAPER, long, exit type "stop, gapped",
   −793.80, −1.59R.
7. **Review** (`trade-review`).

   | Check | Result |
   |---|---|
   | Entry conditions true at entry | Compliant (D1 traded above 49.95) |
   | Order and fill convention | Compliant |
   | Size | Compliant (loss at stop 499.80 = 1R) |
   | Stop moved only by rule | Compliant (request on D3 not acted on) |
   | Exit by a planned rule | Compliant (stop; gap rule applied) |
   | Known events listed | Not checkable (no calendar) |

   Execution against plan: planned move to the stop (48.00 − 50.00) × 245 =
   −490.00; entry slippage −4.90; gap beyond the stop (46.80 − 48.00) × 245
   = −294.00; exit slippage −4.90. Sum −793.80, matching the realised P&L
   with no residual.

   Class: **process followed, bad outcome**. The loss was 1.59R against a
   planned 1R, and worse than the gap scenario of 1.49R.

## Result

| Item | Value | Label |
|---|---|---|
| Units, 1R | 245, 499.80 | Derived |
| Break-even win rate | 29% | Derived |
| Planned loss at stop | −499.80 (−1R) | Derived |
| Realised paper P&L | −793.80 (−1.59R) | Derived, hypothetical |
| Of which gap beyond the stop | −294.00 | Derived |

Lessons recorded:

| Lesson | Type | Next step |
|---|---|---|
| The largest past gap was not the largest possible gap | Observation | Keep the "not a bound" label on gap rows |
| Event calendar was not checked before freezing | Process fix | Ask for scheduled events before every plan |
| Size so that a gap of 1.5 times the largest past gap stays within 2R | Rule-change proposal | Write as version 0.2.0 of the setup and test it on past data before any use; not adopted from one trade |

## What this example does not show

- Anything about whether the breakout setup works. One trade is one
  observation; `paper-trading-performance` would describe only, below 30
  trades.
- How a real order would have filled. A real stop order in a gap can fill
  further away, and the paper fill ignores queue position and partial
  fills.
- Live trading. No order was sent, and no figure here is performance.
