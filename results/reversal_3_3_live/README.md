# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-17 10:15:04 EST`
Last processed slot: `early_entry_1015`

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

- Cash: `$73,151.15`
- Equity: `$73,151.15`
- Realized PnL: `$63,151.15`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-17)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score   timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
  CHTR           96.97               33            1.57              1.90        171.54                66.60         0.567            pass              0.689             26.2                           0.230               12.37              1.177                                 ok            True                  False
 CMCSA           90.91               11            1.93              0.35         25.44                38.86         0.560            pass              0.412             19.5                           0.268                0.74              0.158                                 ok            True                  False
  SHOP           82.76               29            1.46              1.72        167.52                68.17         0.537            pass              0.495             80.2                           0.928               17.66              1.933                                 ok            True                  False
   APP           86.96               23            2.40              7.54        444.98                70.64         0.530            pass              0.394             22.8                           0.230                9.13              1.233                                 ok            True                  False
  DXCM           86.05               43            0.21              0.12         77.82                72.27         0.612            pass              0.635             70.8                           0.333                8.62              0.639                                 ok           False                  False
   KHC           83.33                6            1.47              0.24         23.21                34.54         0.594            pass              0.163              5.0                           0.182               -8.31             -1.023 downtrend_blocked_slope_and_streak           False                  False
  TTWO           95.00               40            0.21              0.29        201.45                61.61         0.540            pass              0.887             77.7                           0.562              -12.23             -1.666 downtrend_blocked_slope_and_streak           False                  False
   TRI           88.89               36            0.21              0.15         98.89                42.10         0.517            pass              0.716             84.5                           0.693               -8.12             -1.227 downtrend_blocked_slope_and_streak           False                  False
  VRSK           92.31               26            0.94              1.36        206.28                28.69         0.495 below_threshold              0.584             33.2                           0.549                4.39              0.371                                 ok           False                  False
  ABNB           94.87               39            0.30              0.38        182.05                35.97         0.480 below_threshold              0.804             55.4                           0.352               -0.28             -0.038                                 ok           False                  False
  ROST           86.36               44            0.13              0.18        197.91                37.09         0.466 below_threshold              0.649             77.6                           0.511               -4.17             -0.404                                 ok           False                  False
  GILD           97.44               39            0.10              0.11        155.19                28.96         0.460 below_threshold              0.918             92.9                           0.776               -9.27             -1.320 downtrend_blocked_slope_and_streak           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                       detail
2026-12-17T10:15:04.301588-05:00 early_entry_1015 early_entry_shadow                                        {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:10:06.306965-05:00 early_entry_1010 early_entry_shadow                                        {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:05:04.268360-05:00 early_entry_1005 early_entry_shadow                                        {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:00:06.459180-05:00 early_entry_1000 early_entry_shadow                                        {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T09:20:05.410993-05:00     data_refresh       data_refresh                                                                                    {'saved': 91, 'empty': 2}
2026-12-16T15:10:05.059828-05:00       entry_1500       slot_skipped                                                                              {"reason": "already_processed"}
2026-12-16T15:05:05.087233-05:00       entry_1500       slot_skipped                                                                              {"reason": "already_processed"}
2026-12-16T15:00:06.375699-05:00       entry_1500       slot_skipped                                                                              {"reason": "already_processed"}
2026-12-16T14:55:04.963528-05:00       entry_1500       slot_skipped                                                                              {"reason": "already_processed"}
2026-12-16T14:50:05.923359-05:00       entry_1500     timing_overlay {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-16", "training_samples": 6075, "window": 5}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261217101504)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261217101504)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261217101504)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261217101504)

</details>
