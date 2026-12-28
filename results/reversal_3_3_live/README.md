# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-28 10:00:05 EST`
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
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score   timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  NXPI           91.67               36            0.62              1.16        267.02                64.64         0.612            pass              0.677             43.9                           0.508                5.50              1.015                  ok            True                  False
  QCOM           84.38               32            0.90              1.04        164.41                61.61         0.590            pass              0.460             46.0                           0.601                4.96              0.961                  ok            True                  False
   TXN           90.62               32            0.92              1.90        292.88                55.58         0.570            pass              0.634             48.9                           0.434                5.48              1.147                  ok            True                  False
  CPRT           94.44               36            0.60              0.14         34.08                45.82         0.567            pass              0.749             44.6                           0.340                5.98              0.573                  ok            True                  False
   APP           93.75               32            1.32              4.67        503.65                61.43         0.566            pass              0.723             51.2                           0.503               11.25              1.712                  ok            True                  False
   ADI           94.29               35            0.83              2.09        358.42                57.11         0.562            pass              0.749             48.4                           0.529                5.23              0.994                  ok            True                  False
  MSFT           85.29               34            0.69              2.26        465.66                38.24         0.535            pass              0.481             42.1                           0.279                5.34              0.974                  ok            True                  False
  GOOG           80.95               21            1.68              3.40        287.74                39.47         0.526            pass              0.215             21.1                           0.297                7.38              1.129                  ok            True                  False
  PYPL           93.75               32            0.59              0.24         57.07                26.37         0.500 below_threshold              0.711             49.3                           0.434                2.41              0.542                  ok            True                  False
  SOXL           62.50               32            3.30              0.90         38.39               198.16         0.801            pass              0.410             61.1                           0.843               11.14              2.193                  ok           False                  False
  PCAR          100.00               13            0.14              0.11        107.48                29.92         0.683            pass              0.729             80.4                           0.481                2.08              0.402                  ok           False                  False
  DXCM           88.64               44            0.10              0.06         81.60                70.16         0.654            pass              0.748             84.0                           0.700                5.02              0.607                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-28T10:00:05.372928-05:00 early_entry_1000 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T09:20:04.352619-05:00     data_refresh       data_refresh                                             {'saved': 91, 'empty': 2}
2026-12-25T14:25:04.271107-05:00      manage_1430       slot_skipped                                       {"reason": "already_processed"}
2026-12-25T14:20:05.352649-05:00      manage_1430      market_closed           {"holiday_name": "Christmas Day", "reason": "nyse_holiday"}
2026-12-25T14:15:06.426214-05:00           manual      market_closed           {"holiday_name": "Christmas Day", "reason": "nyse_holiday"}
2026-12-25T14:10:05.847124-05:00      manage_1400       slot_skipped                                       {"reason": "already_processed"}
2026-12-25T14:05:06.293850-05:00      manage_1400       slot_skipped                                       {"reason": "already_processed"}
2026-12-25T14:00:04.417880-05:00      manage_1400       slot_skipped                                       {"reason": "already_processed"}
2026-12-25T13:55:06.168803-05:00      manage_1400       slot_skipped                                       {"reason": "already_processed"}
2026-12-25T13:50:05.591267-05:00      manage_1400      market_closed           {"holiday_name": "Christmas Day", "reason": "nyse_holiday"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261228100005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261228100005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261228100005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261228100005)

</details>
