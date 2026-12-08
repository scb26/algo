# Hedged Intraday Nifty Option Selling: Strategy Spec v1.3

Research spec to be replayed and paper traded. Not a proven edge, not financial advice, no live orders enabled.
Changes from v1.2: precise stop/target math, numeric filters, setup priority, risk sizing, per-leg fill modelling.

## 1. Hard constraints
- Every short leg has a bought hedge. No naked selling.
- Intraday only. Flat before the broker's auto square-off. Confirm the current MIS square-off time with the broker (reported as 15:25 for Dhan derivatives; verify). Latest exit variant: 15:15.
- Weekly Nifty options, 1 lot. Use the lot size and expiry day valid for each historical contract (do not hardcode 65 or a weekday).
- Max 2 entries per day. Stop trading for the day once realised loss reaches the daily cap (section 6).

## 2. Definitions (all tunable, test as parameters)
- Opening range (OR): high-low of 09:15-09:30 divided by spot at 09:30.
- Gap: |today open - previous close| / previous close.
- VIX mid-range: India VIX between the 20th and 80th percentile of the prior 60 sessions. VIX spike: up more than 8% from previous close, or above the 90th percentile.
- Breakout: a completed 5-minute close outside the 09:15-09:30 range, with close beyond 5-minute EMA9 on that same candle.
- Credit = net credit at entry fill (shorts sold minus hedges bought), per unit.
- Buyback cost = current cost to close the whole structure, per unit.

## 3. Strategies and priority
Evaluate at each decision time (09:45 onward, main window 09:45-10:30):
1. If a breakout has occurred: take the credit spread in the breakout direction (bull put on up-break, bear call on down-break). Never the condor.
2. If no breakout, and filters pass: iron condor.
3. Otherwise no trade.

### A. Iron condor
- Filters: VIX mid-range and not spiking, OR < 0.6%, gap < 0.7%, no event day (RBI policy, budget, major global events).
- Sell ~0.20 delta CE and PE, buy wings 100 points further out (150 as a variant).
- Minimum total credit: Rs 30 per unit (parameter).

### B. Credit spread
- Same VIX, gap and event filters. OR filter not required.
- Sell ~0.20 delta, buy 100 points further out (150 as a variant).
- Minimum credit: Rs 20 per unit (parameter).

## 4. Exits (applied to the whole structure)
- Target: close when buyback cost <= 0.50 x credit (50% profit).
- Stop: close when buyback cost >= 1.75 x credit (loss = 0.75 x credit).
- Condor: stop and target measured on the combined position. If spot touches either short strike, close the whole condor.
- Time exit: hard square-off at the chosen time (variants: 14:00, 15:00, 15:15).
- Break-even win rate before costs: 60% (loss 0.75 vs gain 0.50). Costs raise this. The replay must show whether the real win rate clears it.

## 5. Fills and costs
- Entry order: buy hedges first, then sell shorts. Exit: shorts first, then hedges.
- Model each leg separately: condor = 4 entry fills + 4 exit fills; spread = 2 + 2.
- Adverse slippage per fill: 2 points base, 3 points after 14:00. Run 1/2/3-point sensitivity.
- Signal on bar close, fill at next bar open.
- Partial fills: if hedges fill but shorts do not within 1 minute, close the hedges and skip the trade.
- Include brokerage, STT, exchange charges and GST on every leg.

## 6. Risk sizing (scaled to capital C)
- Max loss at wing per lot = (wing width - credit) x lot size. Must be <= 5% of C.
- Expected stop loss per lot = 0.75 x credit x lot size. Must be <= 2% of C.
- Daily cap: stop for the day after a realised loss of 2% of C.
- Example (lot 65, credit 35): 100-wide max loss = 4,225 (needs C >= ~85k at 5%). 150-wide max loss = 7,475 (needs C >= ~150k at 5%, ~374k to keep it within 2%). Stop loss = 1,706 (needs C >= ~85k at 2%).
- Gaps and thin liquidity can exceed the stop. The cap limits normal fills, not tail events.

## 7. Aggression dials (one at a time)
Allowed: short delta 0.15/0.20/0.25/0.30; wing 100/150/200; expiry vs non-expiry days (separate); second entry; late entry 13:00-14:00; lots within section 6.
Not allowed: removing hedges or the daily cap, widening stops, sizing by credit, averaging into losers.

## 8. Replay variants
| Variant | Entry | Exit |
|---|---|---|
| Baseline | 09:45-10:30 | 14:00 |
| Late hold | 09:45-10:30 | 15:00 / 15:15 |
| Late entry | 13:00-14:00 | 15:15 |
| Both windows | 09:45 and 13:00 | 15:15 |
Also: condor only, spread only, both, filters on vs off.

## 9. Data and validation
- 2024-2026 with the actual expiry calendar and lot-size schedule per contract.
- Dhan expired-options history gives OHLC, IV, volume, strike, OI and spot, not historical Greeks or bid/ask. Compute delta from historical IV, spot, strike, time to expiry and a stated rate, and label it as an estimate.
- Chronological train/validation/test split. Test set untouched until the end.
- 300+ trades. Report expectancy, profit factor, max drawdown, worst day, win rate, skipped signals, missing-bar rate, and results by expiry/non-expiry day and by exit time.
- Rank grids by return over max drawdown. Prefer a plateau of neighbouring settings.

## 10. Go / no-go (set before testing)
- Positive expectancy after costs at 2-point slippage per leg
- Profit factor > ~1.3
- Positive in at least 2 of 3 out-of-sample windows
- Worst day < ~3% of capital
- Stable across neighbouring parameters
If none pass, drop the strategy.

## 11. Execution and risks
- Orders and risk limits in deterministic code with a kill switch. No LLM in the order loop.
- Paper trade 4-8 weeks on live depth before any live use.
- Short premium wins often but loses large on gap/trend days. Four legs of costs plus slippage can eat most of a small credit.
- SEBI data: most retail F&O traders lose money (87.7% in FY26 per a Nov 2026 report), with losses concentrated in weekly index options.
