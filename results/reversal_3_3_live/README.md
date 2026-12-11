# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-11 12:10:04 EST`
Last processed slot: `manage_1200`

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

- Cash: `$85,210.80`
- Equity: `$85,210.80`
- Realized PnL: `$75,210.80`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-11)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score   timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
   TRI           96.00               25            0.77              0.57        106.15                41.28         0.563            pass              0.626             23.1                           0.197               -5.50             -0.103                                 ok            True                  False
  COST          100.00                3            0.56              4.17       1064.53                16.15         0.637            pass              0.638             58.0                           0.609               -3.41             -0.199           downtrend_blocked_streak           False                  False
   EXC           90.00               10            0.45              0.14         44.38                14.05         0.584            pass              0.351              8.5                           0.134               -4.32             -0.311 downtrend_blocked_slope_and_streak           False                  False
  INTU           80.49               41            0.09              0.18        279.23                59.37         0.551            pass              0.554             95.3                           0.592                2.62              0.385                                 ok           False                  False
   AEP           94.12               17            0.45              0.39        123.90                19.41         0.550            pass              0.580             33.9                           0.304               -3.25             -0.314            downtrend_blocked_slope           False                  False
 GOOGL           70.83               24            1.11              2.11        271.07                47.13         0.527            pass              0.355             69.5                           0.649               -2.11             -0.608 downtrend_blocked_slope_and_streak           False                  False
  GOOG           68.18               22            1.21              2.26        267.37                44.72         0.525            pass              0.328             65.1                           0.647               -2.62             -0.655 downtrend_blocked_slope_and_streak           False                  False
  MSTR           59.09               22            3.95              1.78         63.57               106.66         0.518            pass              0.233             33.9                           0.444              -24.30             -3.137            downtrend_blocked_slope           False                  False
  PAYX           72.22               18            1.10              0.87        112.31                25.26         0.505            pass              0.104              0.0                           0.177               -5.66             -0.321 downtrend_blocked_slope_and_streak           False                  False
  CTSH           80.95               21            1.38              0.61         62.41                36.89         0.499 below_threshold              0.272             41.2                           0.660               -2.55             -0.120                                 ok           False                  False
   XEL           87.50               16            1.14              0.62         77.63                13.93         0.492 below_threshold              0.325             11.9                           0.199               -5.47             -0.517 downtrend_blocked_slope_and_streak           False                  False
   ADP           92.86               28            0.67              1.48        313.84                19.98         0.485 below_threshold              0.648             45.6                           0.315               -2.21              0.035                                 ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-11T12:00:05.129133-05:00 early_entry_1200 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:55:05.324073-05:00 early_entry_1155 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:50:05.225432-05:00 early_entry_1150 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:45:04.375186-05:00 early_entry_1145 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:40:06.202352-05:00 early_entry_1140 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:35:05.187365-05:00 early_entry_1135 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:30:05.104695-05:00 early_entry_1130 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:25:04.293252-05:00 early_entry_1125 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:20:06.193276-05:00 early_entry_1120 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:15:06.182430-05:00 early_entry_1115 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261211121004)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261211121004)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261211121004)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261211121004)

</details>
