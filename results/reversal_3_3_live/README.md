# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-17 10:25:05 EST`
Last processed slot: `manage_1030`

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
  CHTR           96.00               25            2.36              2.84        171.13                66.60         0.569            pass              0.565              2.8                           0.187               11.47              1.140                                 ok            True                  False
 CMCSA           87.50               16            1.72              0.31         25.46                38.86         0.536            pass              0.379             28.5                           0.516                0.96              0.168                                 ok            True                  False
   APP           88.89               27            2.00              6.27        445.52                70.64         0.532            pass              0.511             35.8                           0.358                9.59              1.252                                 ok            True                  False
  SHOP           80.95               21            2.78              3.27        166.86                68.17         0.509            pass              0.336             62.3                           0.616               16.09              1.872                                 ok            True                  False
  DXCM           88.10               42            0.31              0.17         77.80                72.27         0.615            pass              0.650             57.5                           0.299                8.51              0.635                                 ok           False                  False
   KHC           83.33                6            1.50              0.24         23.21                34.54         0.592            pass              0.165              5.8                           0.092               -8.34             -1.025 downtrend_blocked_slope_and_streak           False                  False
  TTWO           95.24               42            0.05              0.07        201.55                61.61         0.537            pass              0.937             94.4                           0.616              -12.10             -1.659 downtrend_blocked_slope_and_streak           False                  False
   PEP           96.30               27            0.10              0.10        136.06                20.58         0.527            pass              0.836             90.1                           0.643               -1.50             -0.124           downtrend_blocked_streak           False                  False
   TRI           88.57               35            0.32              0.22         98.86                42.10         0.516            pass              0.677             76.8                           0.759               -8.22             -1.232 downtrend_blocked_slope_and_streak           False                  False
  VRSK           92.31               26            0.94              1.36        206.28                28.69         0.495 below_threshold              0.584             33.2                           0.429                4.39              0.371                                 ok           False                  False
  GILD           97.06               34            0.43              0.46        155.04                28.96         0.472 below_threshold              0.820             70.8                           0.729               -9.56             -1.335 downtrend_blocked_slope_and_streak           False                  False
  ROST           85.37               41            0.33              0.46        197.79                37.09         0.470 below_threshold              0.516             42.1                           0.341               -4.37             -0.413                                 ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-17T10:25:05.885378-05:00 early_entry_1025 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:20:05.148151-05:00 early_entry_1020 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:15:04.301588-05:00 early_entry_1015 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:10:06.306965-05:00 early_entry_1010 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:05:04.268360-05:00 early_entry_1005 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:00:06.459180-05:00 early_entry_1000 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T09:20:05.410993-05:00     data_refresh       data_refresh                                             {'saved': 91, 'empty': 2}
2026-12-16T15:10:05.059828-05:00       entry_1500       slot_skipped                                       {"reason": "already_processed"}
2026-12-16T15:05:05.087233-05:00       entry_1500       slot_skipped                                       {"reason": "already_processed"}
2026-12-16T15:00:06.375699-05:00       entry_1500       slot_skipped                                       {"reason": "already_processed"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261217102505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261217102505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261217102505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261217102505)

</details>
