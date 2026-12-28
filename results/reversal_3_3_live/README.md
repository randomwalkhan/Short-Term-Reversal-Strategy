# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-28 09:55:06 EST`
Last processed slot: `manage_1000`

## Active Configuration

- Universe: `qqq_plus_leverage_etfs` (`qqq_only_filtered + SOXL + UPRO + DRAM`)
- Lookback window: `60d`
- Minimum current drop: `> 0.5%`
- Recovery target: `70% of the signal-day drop`
- Success-rate gate: `>= 80%`
- Matched-signal gate: `>= 10`
- Positioning: `50%` target allocation per new entry, up to `2` concurrent tickers
- Entry scan: `3:00 PM ET`
- Early-entry mode: `shadow-only`; `10:00 AM-12:00 PM ET` 5-minute scans still log candidates when `early_entry_score >= 0.67`, success rate `>= 88%`, matched signals `>= 30`, early reclaim `>= 60%`, and recovery stability `>= 0.55`, but they do not open positions
- Exit scans: `9:30 AM ET` and every `30` minutes through `4:00 PM ET`; off-hours `5-minute` checkpoints continue mark-to-market updates for open positions, while any legacy share positions still held from older versions continue extended-hours take-profit and stop loss scans until flat
- Live exit ladder: `+15% / +15% / -10%`
- Option entry liquidity gate: `open interest >= 110`, `volume >= 20`, `spread <= 14%`
- Option exit safety: stale option `lastPrice` may be shown for mark-to-market, but take-profit / stop-loss triggers require an executable quote from bid/ask or bid
- Entry timing overlay: short-window technical-indicator score using a `5d` feature window; only trade when `timing_score >= 0.50`
- Trend-health gate: block candidates in a short-term down channel when 10d return <= `-1.5%` and either log-slope <= `-0.25%/day` below the 10d lookback average or lower-close streak >= `4`
- No-trade rule: if the option is unavailable or fails the liquidity gate, skip the signal rather than falling back into shares
- Extended-hours handling: open option positions continue to refresh their paper marks on off-hours checkpoints; legacy share positions, if any, can still trigger take-profit fills at the target price and stop loss exits at the current visible quote
- Practical live-paper adjustment: entries use the current option mark price; regular-session stop-loss exits book the planned stop level, with no intraday future path otherwise assumed
- Chart views: `Overall / 1D / 1W / 1M`, default open panel is `Overall`

## Portfolio Snapshot

- Cash: `$69,168.90`
- Equity: `$69,168.90`
- Realized PnL: `$59,168.90`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-28)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  NXPI           90.91               33            0.84              1.58        266.84                64.64         0.615          pass              0.577             23.6                           0.246                5.26              1.005                  ok            True                  False
  QCOM           84.38               32            0.95              1.09        164.39                61.61         0.587          pass              0.453             43.5                           0.578                4.91              0.959                  ok            True                  False
   TXN           91.18               34            0.69              1.43        293.08                55.58         0.573          pass              0.700             61.5                           0.489                5.73              1.158                  ok            True                  False
  CPRT           94.44               36            0.57              0.14         34.08                45.82         0.569          pass              0.757             47.3                           0.292                6.01              0.574                  ok            True                  False
   APP           93.10               29            1.66              5.88        503.13                61.43         0.561          pass              0.648             38.5                           0.305               10.86              1.697                  ok            True                  False
  MSFT           83.33               30            0.85              2.78        465.44                38.24         0.545          pass              0.363             28.8                           0.218                5.17              0.967                  ok            True                  False
  GOOG           80.95               21            1.66              3.36        287.76                39.47         0.528          pass              0.218             22.1                           0.260                7.40              1.130                  ok            True                  False
  SOXL           62.50               32            3.37              0.91         38.38               198.16         0.798          pass              0.407             60.3                           0.865               11.07              2.190                  ok           False                  False
  PCAR          100.00               14            0.10              0.08        107.50                29.92         0.680          pass              0.752             85.6                           0.605                2.12              0.404                  ok           False                  False
  DXCM           88.37               43            0.14              0.08         81.59                70.16         0.657          pass              0.720             77.0                           0.650                4.98              0.605                  ok           False                  False
   STX           71.43               42            0.13              0.54        600.80                88.40         0.647          pass              0.555             96.9                           0.987               17.96              1.752                  ok           False                  False
  MPWR           70.59               34            0.94              9.44       1431.22                87.22         0.628          pass              0.429             68.8                           0.798                4.45              0.971                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et         slot    event_type                                                      detail
2026-12-28T09:20:04.352619-05:00 data_refresh  data_refresh                                   {'saved': 91, 'empty': 2}
2026-12-25T14:25:04.271107-05:00  manage_1430  slot_skipped                             {"reason": "already_processed"}
2026-12-25T14:20:05.352649-05:00  manage_1430 market_closed {"holiday_name": "Christmas Day", "reason": "nyse_holiday"}
2026-12-25T14:15:06.426214-05:00       manual market_closed {"holiday_name": "Christmas Day", "reason": "nyse_holiday"}
2026-12-25T14:10:05.847124-05:00  manage_1400  slot_skipped                             {"reason": "already_processed"}
2026-12-25T14:05:06.293850-05:00  manage_1400  slot_skipped                             {"reason": "already_processed"}
2026-12-25T14:00:04.417880-05:00  manage_1400  slot_skipped                             {"reason": "already_processed"}
2026-12-25T13:55:06.168803-05:00  manage_1400  slot_skipped                             {"reason": "already_processed"}
2026-12-25T13:50:05.591267-05:00  manage_1400 market_closed {"holiday_name": "Christmas Day", "reason": "nyse_holiday"}
2026-12-25T13:45:05.217496-05:00       manual market_closed {"holiday_name": "Christmas Day", "reason": "nyse_holiday"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261228095506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261228095506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261228095506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261228095506)

</details>
