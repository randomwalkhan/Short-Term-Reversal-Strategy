# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-28 09:45:05 EST`
Last processed slot: `manual`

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
  MCHP           80.65               31            0.82              0.38         67.13                67.55         0.630          pass              0.383             54.2                           0.718               12.18              1.812                  ok            True                  False
  NXPI           91.67               36            0.61              1.14        267.03                64.64         0.614          pass              0.666             40.0                           0.463                5.51              1.016                  ok            True                  False
  FTNT           83.78               37            0.98              1.39        201.54                66.82         0.597          pass              0.436             31.8                           0.342               15.62              2.032                  ok            True                  False
  QCOM           84.38               32            0.92              1.06        164.40                61.61         0.589          pass              0.457             44.9                           0.644                4.94              0.960                  ok            True                  False
   TXN           90.62               32            0.80              1.64        292.99                55.58         0.578          pass              0.655             55.9                           0.492                5.62              1.153                  ok            True                  False
  CPRT           94.44               36            0.60              0.14         34.08                45.82         0.567          pass              0.749             44.6                           0.303                5.98              0.573                  ok            True                  False
   ADI           94.74               38            0.63              1.57        358.65                57.11         0.557          pass              0.819             61.2                           0.725                5.45              1.004                  ok            True                   True
   APP           92.31               26            2.07              7.31        502.52                61.43         0.551          pass              0.560             23.4                           0.260               10.41              1.678                  ok            True                  False
  MSFT           83.33               30            0.84              2.76        465.45                38.24         0.546          pass              0.365             29.4                           0.288                5.18              0.968                  ok            True                  False
  GOOG           80.00               20            1.85              3.74        287.60                39.47         0.520          pass              0.157             12.7                           0.270                7.20              1.121                  ok            True                  False
   CEG           82.86               35            1.12              2.19        279.72                49.57         0.516          pass              0.400             35.2                           0.446               22.84              2.213                  ok            True                  False
  SOXL           63.33               30            4.49              1.22         38.32               198.16         0.759          pass              0.354             48.2                           0.765                9.99              2.146                  ok           False                  False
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

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261228094505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261228094505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261228094505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261228094505)

</details>
