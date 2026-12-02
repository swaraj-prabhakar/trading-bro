# TradingBro – personal P&L (Upstox data) – personal (2 picks per segment) – November 2026

_Updated 2026-12-02 15:40 IST · capital ₹100,000 put into **one segment only**, split between its top 2 picks (₹50,000 each) from the 10:10 scan._

[← All results](../Result_upstox_personal.md)

Each segment below is a separate account: read the row for the segment you trade. The segments are **not** added together.

> **15 day(s) 2026-11-02 → 2026-11-23 are a BACKTEST REPLAY**: the agent's rules replayed on past Upstox data at 10:05 (one scan a day, graded on 5-minute bars), not trades it made live. Options on contracts that have since expired use Black-Scholes premium estimates (marked ~). 4 live day(s) 2026-11-25 → 2026-11-30.

> Educational tool, not investment advice. Backtests on ~60 days of data do not guarantee future results. Intraday F&O trading is high-risk; most retail traders lose money.

## Market conditions check (trial)

A shadow-mode flag shown on the Picks page since 27 Nov 2026 (it changes no picks): CAUTION when India VIX rose sharply over 5 days or breadth opposes the trade. This scorecard decides whether it should start cutting position size.

| Verdict · segment | Days | Picks | Win % | Avg R | Total P&L ₹ |
|---|---|---|---|---|---|
| OK · stocks | 1 | 1 | 0 | -0.17 | -216 |
| OK · options | 1 | 0 | - | - | - |
| CAUTION · stocks | 1 | 0 | - | - | - |
| CAUTION · options | 1 | 2 | 50 | -0.26 | -2,494 |

## November 2026 per segment

**19 trading day(s)** · 2026-11-02 → 2026-11-30

| Segment | Days traded | Picks | ✅ Target | ❌ Stop | ➖ 15:15 | Win % | Up / down days | Total P&L ₹ | Return on capital % | Avg / traded day ₹ | Best day ₹ | Worst day ₹ | Max drawdown ₹ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Stocks | 12 | 19 | 3 | 1 | 15 | 53 | 8 / 4 | 3,195 | 3.2 | 266 | 1,680 | -1,207 | -1,423 |
| Options | 14 | 28 | 9 | 12 | 7 | 54 | 8 / 6 | 42,714 | 42.7 | 3,051 | 17,808 | -6,570 | -8,346 |

_Days traded = days the segment had at least one pick. Return on capital = total P&L ÷ ₹100,000. Max drawdown = deepest fall of the running P&L from its high. Win % counts filled picks, after charges. Option P&L uses the contract's real Upstox premium (~ = Black-Scholes estimate where no real price exists); target/stop verdicts use exact spot prices._

## Day by day (P&L ₹, running total in brackets)

| Date | Market | Stocks | Options |
|---|---|---|---|
| 2026-11-30 | BULLISH | - | -2,494 (42,714) |
| 2026-11-27 | BULLISH | -216 (3,195) | - |
| 2026-11-26 | BULLISH | -1,207 (3,411) | -5,852 (45,208) |
| 2026-11-25 | BULLISH | 30 (4,619) | 17,808 (51,060) |
| 2026-11-23 (replay) | BEARISH | - | - |
| 2026-11-20 (replay) | BULLISH | 1,680 (4,589) | 12,798 (33,252) |
| 2026-11-19 (replay) | BULLISH | 287 (2,909) | -1,724 (20,454) |
| 2026-11-18 (replay) | BEARISH | - | - |
| 2026-11-17 (replay) | BULLISH | - | 183 (22,178) |
| 2026-11-16 (replay) | BULLISH | 456 (2,622) | 10,245 (21,995) |
| 2026-11-13 (replay) | BULLISH | 240 (2,166) | - |
| 2026-11-12 (replay) | BULLISH | -305 (1,926) | -4,703 (11,750) |
| 2026-11-11 (replay) | BULLISH | - | -3,251 (16,453) |
| 2026-11-09 (replay) | BEARISH | - | - |
| 2026-11-06 (replay) | BULLISH | 1,024 (2,231) | 7,490 (19,704) |
| 2026-11-05 (replay) | BULLISH | 1,459 (1,208) | 3,955 (12,214) |
| 2026-11-04 (replay) | BULLISH | -629 (-251) | -6,570 (8,259) |
| 2026-11-03 (replay) | BULLISH | - | 11,473 (14,828) |
| 2026-11-02 (replay) | BULLISH | 378 (378) | 3,356 (3,356) |

## Daily picks

### 2026-11-30 · market BULLISH

**Options**

| Option | Signal | Votes | Buy at (premium) | Filled at | Premium stop | Premium target | Exit premium | Spot entry | Spot stop | Spot target | Result | R | P&L ₹ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| TMPV 29Dec 260 CE | 10:05 | 5/5 | 11.3 | 11.2 | 10.2 | 13.7 | 12.2 | 261.60 | 259.55 | 265.70 | ➖ NEITHER - closed 15:15 at +0.49R | 0.49 | 1,510 |
| SHRIRAMFIN 29Dec 940 CE | 10:05 | 5/5 | 41.0 | 41.0 | 36.1 | 51.7 | 36.3 | 944.55 | 935.57 | 962.51 | ❌ NO - hit STOP LOSS at 12:16 | -1.00 | -4,004 |

_Options: Buy at = the premium in the pick, Filled at / Exit = the contract's real Upstox price at entry and exit (P&L uses these). Values marked ~ are Black-Scholes estimates (no real price available, e.g. picks made before 27 Nov 2026). Target/stop hits are judged on the exact spot price._

[full review](../output_upstox_personal/2026-11-30/review.md)

### 2026-11-27 · market BULLISH

**Stocks**

| Stock | Signal | Entry | Stop | Target | Result | R | P&L ₹ |
|---|---|---|---|---|---|---|---|
| BEL BUY | 10:05 | 411.90 | 402.50 | 430.70 | ➖ NEITHER - closed 15:15 at -0.17R | -0.17 | -216 |

[full review](../output_upstox_personal/2026-11-27/review.md)

### 2026-11-26 · market BULLISH

**Stocks**

| Stock | Signal | Entry | Stop | Target | Result | R | P&L ₹ |
|---|---|---|---|---|---|---|---|
| HDFCLIFE BUY | 10:05 | 607.60 | 599.00 | 624.80 | ❌ NO - hit STOP LOSS at 11:46 | -1.00 | -758 |
| BEL BUY | 10:05 | 408.75 | 403.05 | 420.15 | ➖ NEITHER - closed 15:15 at -0.57R | -0.57 | -449 |

**Options**

| Option | Signal | Votes | Buy at (premium) | Filled at | Premium stop | Premium target | Exit premium | Spot entry | Spot stop | Spot target | Result | R | P&L ₹ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| HDFCLIFE 29Dec 610 CE | 10:05 | 5/5 | 26.8~ | 20.8 | 23.9~ | 33.3~ | 17.5 | 607.60 | 601.84 | 619.13 | ❌ NO - hit STOP LOSS at 10:37 | -1.00 | -3,747 |
| SUNPHARMA 29Dec 1920 CE | 10:05 | 5/5 | 55.1~ | 48.1 | 48.7~ | 69.2~ | 42.4 | 1,917.80 | 1,905.61 | 1,942.19 | ❌ NO - hit STOP LOSS at 13:56 | -1.00 | -2,105 |

_Options: Buy at = the premium in the pick, Filled at / Exit = the contract's real Upstox price at entry and exit (P&L uses these). Values marked ~ are Black-Scholes estimates (no real price available, e.g. picks made before 27 Nov 2026). Target/stop hits are judged on the exact spot price._

[full review](../output_upstox_personal/2026-11-26/review.md)

### 2026-11-25 · market BULLISH

**Stocks**

| Stock | Signal | Entry | Stop | Target | Result | R | P&L ₹ |
|---|---|---|---|---|---|---|---|
| TATACONSUM BUY | 10:20 | 1,174.80 | 1,153.40 | 1,217.60 | ➖ NEITHER - closed 15:15 at +0.24R | 0.24 | 166 |
| HDFCLIFE BUY | 10:20 | 605.60 | 582.30 | 652.20 | ➖ NEITHER - closed 15:15 at -0.11R | -0.11 | -136 |

**Options**

| Option | Signal | Votes | Buy at (premium) | Filled at | Premium stop | Premium target | Exit premium | Spot entry | Spot stop | Spot target | Result | R | P&L ₹ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ETERNAL 29Dec 370 CE | 10:20 | 5/5 | 13.7~ | 13.7~ | 12.0~ | 17.6~ | 17.6~ | 369.60 | 366.26 | 376.27 | ✅ YES - reached TARGET at 11:50 | 2.00 | 9,241 |
| HINDUNILVR 29Dec 2080 CE | 10:20 | 5/5 | 73.6~ | 73.6~ | 61.1~ | 102.6~ | 102.5~ | 2,077.00 | 2,052.52 | 2,125.97 | ✅ YES - reached TARGET at 14:10 | 2.00 | 8,567 |

_Options: Buy at = the premium in the pick, Filled at / Exit = the contract's real Upstox price at entry and exit (P&L uses these). Values marked ~ are Black-Scholes estimates (no real price available, e.g. picks made before 27 Nov 2026). Target/stop hits are judged on the exact spot price._

[full review](../output_upstox_personal/2026-11-25/review.md)

### 2026-11-23 · market BEARISH · backtest replay

No picks this day.
[full review](../output_upstox_personal/2026-11-23/review.md)

### 2026-11-20 · market BULLISH · backtest replay

**Stocks**

| Stock | Signal | Entry | Stop | Target | Result | R | P&L ₹ |
|---|---|---|---|---|---|---|---|
| APOLLOHOSP BUY | 10:05 | 9,147.50 | 8,800.00 | 9,842.50 | ➖ NEITHER - closed 15:15 at +0.12R | 0.12 | 66 |
| AXISBANK BUY | 10:05 | 1,392.60 | 1,368.80 | 1,440.20 | ✅ YES - reached TARGET at 13:00 | 2.00 | 1,614 |

**Options**

| Option | Signal | Votes | Buy at (premium) | Filled at | Premium stop | Premium target | Exit premium | Spot entry | Spot stop | Spot target | Result | R | P&L ₹ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| BAJFINANCE 23Nov 1100 CE | 10:05 | 5/5 | 14.8~ | 14.8~ | 11.2~ | 23.4~ | 23.3~ | 1,097.60 | 1,089.94 | 1,112.91 | ✅ YES - reached TARGET at 12:00 | 2.00 | 6,281 |
| NIFTY 23Nov 25500 CE | 10:05 | 4/5 | 163.2~ | 163.2~ | 121.4~ | 265.9~ | 264.6~ | 25,503.35 | 25,418.00 | 25,674.04 | ✅ YES - reached TARGET at 12:20 | 2.00 | 6,517 |

_Options: Buy at = the premium in the pick, Filled at / Exit = the contract's real Upstox price at entry and exit (P&L uses these). Values marked ~ are Black-Scholes estimates (no real price available, e.g. picks made before 27 Nov 2026). Target/stop hits are judged on the exact spot price._

[full review](../output_upstox_personal/2026-11-20/review.md)

### 2026-11-19 · market BULLISH · backtest replay

**Stocks**

| Stock | Signal | Entry | Stop | Target | Result | R | P&L ₹ |
|---|---|---|---|---|---|---|---|
| MARUTI BUY | 10:05 | 13,253.00 | 12,602.00 | 14,555.00 | ➖ NEITHER - closed 15:15 at +0.46R | 0.46 | 287 |

**Options**

| Option | Signal | Votes | Buy at (premium) | Filled at | Premium stop | Premium target | Exit premium | Spot entry | Spot stop | Spot target | Result | R | P&L ₹ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| JSWSTEEL 23Nov 1320 CE | 10:05 | 5/5 | 23.3~ | 23.3~ | 17.9~ | 36.0~ | 17.8~ | 1,325.00 | 1,314.84 | 1,345.31 | ❌ NO - hit STOP LOSS at 12:15 | -1.00 | -3,765 |
| JIOFIN 23Nov 225 CE | 10:05 | 4/5 | 3.1~ | 3.1~ | 2.4~ | 4.8~ | 4.0~ | 224.95 | 223.45 | 227.95 | ➖ NEITHER - closed 15:15 at +1.17R | 1.17 | 2,041 |

_Options: Buy at = the premium in the pick, Filled at / Exit = the contract's real Upstox price at entry and exit (P&L uses these). Values marked ~ are Black-Scholes estimates (no real price available, e.g. picks made before 27 Nov 2026). Target/stop hits are judged on the exact spot price._

[full review](../output_upstox_personal/2026-11-19/review.md)

### 2026-11-18 · market BEARISH · backtest replay

No picks this day.
[full review](../output_upstox_personal/2026-11-18/review.md)

### 2026-11-17 · market BULLISH · backtest replay

**Options**

| Option | Signal | Votes | Buy at (premium) | Filled at | Premium stop | Premium target | Exit premium | Spot entry | Spot stop | Spot target | Result | R | P&L ₹ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ICICIBANK 23Nov 1600 CE | 10:05 | 5/5 | 25.5~ | 25.5~ | 21.1~ | 35.4~ | 28.6~ | 1,597.90 | 1,588.94 | 1,615.82 | ➖ NEITHER - closed 15:15 at +0.76R | 0.76 | 2,085 |
| SHRIRAMFIN 23Nov 990 CE | 10:05 | 5/5 | 24.7~ | 24.7~ | 21.8~ | 31.0~ | 22.5~ | 988.00 | 982.11 | 999.77 | ➖ NEITHER - closed 15:15 at -0.59R | -0.59 | -1,902 |

_Options: Buy at = the premium in the pick, Filled at / Exit = the contract's real Upstox price at entry and exit (P&L uses these). Values marked ~ are Black-Scholes estimates (no real price available, e.g. picks made before 27 Nov 2026). Target/stop hits are judged on the exact spot price._

[full review](../output_upstox_personal/2026-11-17/review.md)

### 2026-11-16 · market BULLISH · backtest replay

**Stocks**

| Stock | Signal | Entry | Stop | Target | Result | R | P&L ₹ |
|---|---|---|---|---|---|---|---|
| MAXHEALTH BUY | 10:05 | 987.95 | 947.15 | 1,069.55 | ➖ NEITHER - closed 15:15 at +0.49R | 0.49 | 456 |

**Options**

| Option | Signal | Votes | Buy at (premium) | Filled at | Premium stop | Premium target | Exit premium | Spot entry | Spot stop | Spot target | Result | R | P&L ₹ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ITC 23Nov 290 CE | 10:05 | 5/5 | 4.4~ | 4.4~ | 3.1~ | 7.9~ | 6.6~ | 291.40 | 288.90 | 296.40 | ➖ NEITHER - closed 15:15 at +1.36R | 1.36 | 3,709 |
| APOLLOHOSP 23Nov 8700 CE | 10:05 | 5/5 | 125.7~ | 125.7~ | 102.7~ | 179.2~ | 178.7~ | 8,654.00 | 8,602.77 | 8,756.45 | ✅ YES - reached TARGET at 12:15 | 2.00 | 6,536 |

_Options: Buy at = the premium in the pick, Filled at / Exit = the contract's real Upstox price at entry and exit (P&L uses these). Values marked ~ are Black-Scholes estimates (no real price available, e.g. picks made before 27 Nov 2026). Target/stop hits are judged on the exact spot price._

[full review](../output_upstox_personal/2026-11-16/review.md)

### 2026-11-13 · market BULLISH · backtest replay

**Stocks**

| Stock | Signal | Entry | Stop | Target | Result | R | P&L ₹ |
|---|---|---|---|---|---|---|---|
| EICHERMOT BUY | 10:05 | 7,602.00 | 7,451.50 | 7,903.00 | ➖ NEITHER - closed 15:15 at +0.32R | 0.32 | 240 |

[full review](../output_upstox_personal/2026-11-13/review.md)

### 2026-11-12 · market BULLISH · backtest replay

**Stocks**

| Stock | Signal | Entry | Stop | Target | Result | R | P&L ₹ |
|---|---|---|---|---|---|---|---|
| KOTAKBANK BUY | 10:05 | 492.60 | 484.35 | 509.10 | ➖ NEITHER - closed 15:15 at -0.30R | -0.30 | -305 |

**Options**

| Option | Signal | Votes | Buy at (premium) | Filled at | Premium stop | Premium target | Exit premium | Spot entry | Spot stop | Spot target | Result | R | P&L ₹ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RELIANCE 23Nov 1340 CE | 10:05 | 5/5 | 46.1~ | 46.1~ | 42.6~ | 53.4~ | 42.6~ | 1,340.00 | 1,333.32 | 1,353.35 | ❌ NO - hit STOP LOSS at 11:40 | -1.00 | -1,888 |
| JSWSTEEL 23Nov 1360 CE | 10:05 | 5/5 | 38.0~ | 38.0~ | 34.0~ | 46.7~ | 34.0~ | 1,364.50 | 1,356.96 | 1,379.59 | ❌ NO - hit STOP LOSS at 10:25 | -1.00 | -2,815 |

_Options: Buy at = the premium in the pick, Filled at / Exit = the contract's real Upstox price at entry and exit (P&L uses these). Values marked ~ are Black-Scholes estimates (no real price available, e.g. picks made before 27 Nov 2026). Target/stop hits are judged on the exact spot price._

[full review](../output_upstox_personal/2026-11-12/review.md)

### 2026-11-11 · market BULLISH · backtest replay

**Options**

| Option | Signal | Votes | Buy at (premium) | Filled at | Premium stop | Premium target | Exit premium | Spot entry | Spot stop | Spot target | Result | R | P&L ₹ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| TRENT 23Nov 3200 CE | 10:05 | 5/5 | 78.4~ | 78.4~ | 65.3~ | 108.6~ | 84.9~ | 3,185.80 | 3,158.30 | 3,240.79 | ➖ NEITHER - closed 15:15 at +0.52R | 0.52 | 1,372 |
| ETERNAL 23Nov 370 CE | 10:05 | 5/5 | 10.8~ | 10.8~ | 9.0~ | 15.1~ | 9.0~ | 371.10 | 367.51 | 378.29 | ❌ NO - hit STOP LOSS at 10:40 | -1.00 | -4,622 |

_Options: Buy at = the premium in the pick, Filled at / Exit = the contract's real Upstox price at entry and exit (P&L uses these). Values marked ~ are Black-Scholes estimates (no real price available, e.g. picks made before 27 Nov 2026). Target/stop hits are judged on the exact spot price._

[full review](../output_upstox_personal/2026-11-11/review.md)

### 2026-11-09 · market BEARISH · backtest replay

No picks this day.
[full review](../output_upstox_personal/2026-11-09/review.md)

### 2026-11-06 · market BULLISH · backtest replay

**Stocks**

| Stock | Signal | Entry | Stop | Target | Result | R | P&L ₹ |
|---|---|---|---|---|---|---|---|
| M&M BUY | 10:05 | 3,262.10 | 3,130.10 | 3,526.10 | ➖ NEITHER - closed 15:15 at -0.01R | -0.01 | -32 |
| ICICIBANK BUY | 10:05 | 1,521.90 | 1,504.60 | 1,556.50 | ✅ YES - reached TARGET at 14:30 | 2.00 | 1,056 |

**Options**

| Option | Signal | Votes | Buy at (premium) | Filled at | Premium stop | Premium target | Exit premium | Spot entry | Spot stop | Spot target | Result | R | P&L ₹ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ITC 23Nov 280 CE | 10:05 | 5/5 | 9.1~ | 9.1~ | 7.9~ | 11.6~ | 7.9~ | 281.30 | 279.14 | 285.62 | ❌ NO - hit STOP LOSS at 11:00 | -1.00 | -2,095 |
| ICICIBANK 23Nov 1520 CE | 10:05 | 5/5 | 42.8~ | 42.8~ | 36.6~ | 56.8~ | 56.7~ | 1,521.90 | 1,509.92 | 1,545.86 | ✅ YES - reached TARGET at 13:40 | 2.00 | 9,585 |

_Options: Buy at = the premium in the pick, Filled at / Exit = the contract's real Upstox price at entry and exit (P&L uses these). Values marked ~ are Black-Scholes estimates (no real price available, e.g. picks made before 27 Nov 2026). Target/stop hits are judged on the exact spot price._

[full review](../output_upstox_personal/2026-11-06/review.md)

### 2026-11-05 · market BULLISH · backtest replay

**Stocks**

| Stock | Signal | Entry | Stop | Target | Result | R | P&L ₹ |
|---|---|---|---|---|---|---|---|
| ICICIBANK BUY | 10:05 | 1,462.80 | 1,445.90 | 1,496.60 | ✅ YES - reached TARGET at 13:45 | 2.00 | 1,096 |
| SUNPHARMA BUY | 10:05 | 1,815.00 | 1,762.40 | 1,920.20 | ➖ NEITHER - closed 15:15 at +0.40R | 0.40 | 362 |

**Options**

| Option | Signal | Votes | Buy at (premium) | Filled at | Premium stop | Premium target | Exit premium | Spot entry | Spot stop | Spot target | Result | R | P&L ₹ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| JSWSTEEL 23Nov 1360 CE | 10:05 | 5/5 | 55.1~ | 55.1~ | 48.0~ | 70.8~ | 48.0~ | 1,361.90 | 1,348.31 | 1,389.08 | ❌ NO - hit STOP LOSS at 11:15 | -1.00 | -4,932 |
| ICICIBANK 23Nov 1460 CE | 10:05 | 5/5 | 34.1~ | 34.1~ | 28.4~ | 47.0~ | 46.9~ | 1,462.80 | 1,452.08 | 1,484.25 | ✅ YES - reached TARGET at 13:15 | 2.00 | 8,887 |

_Options: Buy at = the premium in the pick, Filled at / Exit = the contract's real Upstox price at entry and exit (P&L uses these). Values marked ~ are Black-Scholes estimates (no real price available, e.g. picks made before 27 Nov 2026). Target/stop hits are judged on the exact spot price._

[full review](../output_upstox_personal/2026-11-05/review.md)

### 2026-11-04 · market BULLISH · backtest replay

**Stocks**

| Stock | Signal | Entry | Stop | Target | Result | R | P&L ₹ |
|---|---|---|---|---|---|---|---|
| ITC BUY | 10:05 | 283.25 | 272.10 | 305.55 | ➖ NEITHER - closed 15:15 at -0.26R | -0.26 | -289 |
| BAJAJFINSV BUY | 10:05 | 1,781.40 | 1,704.30 | 1,935.60 | ➖ NEITHER - closed 15:15 at -0.34R | -0.34 | -339 |

**Options**

| Option | Signal | Votes | Buy at (premium) | Filled at | Premium stop | Premium target | Exit premium | Spot entry | Spot stop | Spot target | Result | R | P&L ₹ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| TRENT 23Nov 3050 CE | 10:05 | 5/5 | 160.1~ | 160.1~ | 149.4~ | 182.0~ | 149.5~ | 3,040.70 | 3,020.48 | 3,081.14 | ❌ NO - hit STOP LOSS at 10:25 | -1.00 | -2,499 |
| ADANIPORTS 23Nov 1920 CE | 10:05 | 5/5 | 60.4~ | 60.4~ | 52.1~ | 79.1~ | 52.1~ | 1,912.00 | 1,895.15 | 1,945.71 | ❌ NO - hit STOP LOSS at 11:00 | -1.00 | -4,071 |

_Options: Buy at = the premium in the pick, Filled at / Exit = the contract's real Upstox price at entry and exit (P&L uses these). Values marked ~ are Black-Scholes estimates (no real price available, e.g. picks made before 27 Nov 2026). Target/stop hits are judged on the exact spot price._

[full review](../output_upstox_personal/2026-11-04/review.md)

### 2026-11-03 · market BULLISH · backtest replay

**Options**

| Option | Signal | Votes | Buy at (premium) | Filled at | Premium stop | Premium target | Exit premium | Spot entry | Spot stop | Spot target | Result | R | P&L ₹ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| TATACONSUM 23Nov 1040 CE | 10:05 | 5/5 | 41.5~ | 41.5~ | 36.3~ | 52.7~ | 51.7~ | 1,050.00 | 1,040.91 | 1,068.19 | ➖ NEITHER - closed 15:15 at +1.86R | 1.86 | 5,529 |
| BHARTIARTL 23Nov 2020 CE | 10:05 | 5/5 | 50.7~ | 50.7~ | 44.8~ | 63.5~ | 63.4~ | 2,011.80 | 2,000.04 | 2,035.32 | ✅ YES - reached TARGET at 11:55 | 2.00 | 5,944 |

_Options: Buy at = the premium in the pick, Filled at / Exit = the contract's real Upstox price at entry and exit (P&L uses these). Values marked ~ are Black-Scholes estimates (no real price available, e.g. picks made before 27 Nov 2026). Target/stop hits are judged on the exact spot price._

[full review](../output_upstox_personal/2026-11-03/review.md)

### 2026-11-02 · market BULLISH · backtest replay

**Stocks**

| Stock | Signal | Entry | Stop | Target | Result | R | P&L ₹ |
|---|---|---|---|---|---|---|---|
| COALINDIA BUY | 10:05 | 400.70 | 395.00 | 412.10 | ➖ NEITHER - closed 15:15 at +1.03R | 1.03 | 673 |
| TMPV BUY | 10:05 | 272.55 | 267.00 | 283.65 | ➖ NEITHER - closed 15:15 at -0.24R | -0.24 | -295 |

**Options**

| Option | Signal | Votes | Buy at (premium) | Filled at | Premium stop | Premium target | Exit premium | Spot entry | Spot stop | Spot target | Result | R | P&L ₹ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| NIFTY 03Nov 23300 CE | 10:05 | 5/5 | 86.8~ | 86.8~ | 52.7~ | 180.8~ | 49.8~ | 23,303.60 | 23,230.65 | 23,449.50 | ❌ NO - hit STOP LOSS at 13:05 | -1.00 | -2,465 |
| SHRIRAMFIN 23Nov 840 CE | 10:05 | 5/5 | 37.8~ | 37.8~ | 34.4~ | 45.0~ | 45.0~ | 837.20 | 830.63 | 850.34 | ✅ YES - reached TARGET at 11:10 | 2.00 | 5,821 |

_Options: Buy at = the premium in the pick, Filled at / Exit = the contract's real Upstox price at entry and exit (P&L uses these). Values marked ~ are Black-Scholes estimates (no real price available, e.g. picks made before 27 Nov 2026). Target/stop hits are judged on the exact spot price._

[full review](../output_upstox_personal/2026-11-02/review.md)
