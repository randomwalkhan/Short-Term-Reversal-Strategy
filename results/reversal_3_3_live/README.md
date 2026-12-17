# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-17 10:30:06 EST`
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
  CHTR           96.00               25            2.27              2.74        171.17                66.60         0.572            pass              0.611             18.0                           0.205               11.57              1.144                                 ok            True                  False
 CMCSA           90.00               20            1.33              0.24         25.49                38.86         0.537            pass              0.521             44.7                           0.656                1.36              0.186                                 ok            True                  False
   APP           88.89               27            2.07              6.49        445.43                70.64         0.528            pass              0.504             33.6                           0.377                9.51              1.249                                 ok            True                  False
  DXCM           86.36               44            0.14              0.08         77.84                72.27         0.610            pass              0.672             80.5                           0.413                8.69              0.642                                 ok           False                  False
   KHC           85.71                7            1.29              0.21         23.22                34.54         0.601            pass              0.269             18.9                           0.254               -8.14             -1.015 downtrend_blocked_slope_and_streak           False                  False
  TTWO           95.24               42            0.02              0.02        201.57                61.61         0.539            pass              0.948             98.1                           0.603              -12.07             -1.657 downtrend_blocked_slope_and_streak           False                  False
   PEP           96.30               27            0.06              0.06        136.08                20.58         0.530            pass              0.850             94.4                           0.644               -1.46             -0.122                                 ok           False                  False
   TRI           89.47               38            0.16              0.11         98.90                42.10         0.508            pass              0.756             88.5                           0.817               -8.07             -1.225 downtrend_blocked_slope_and_streak           False                  False
  SHOP           78.26               23            2.49              2.94        167.00                68.17         0.508            pass              0.336             66.1                           0.568               16.42              1.885                                 ok           False                  False
  VRSK           92.86               28            0.84              1.21        206.34                28.69         0.489 below_threshold              0.634             40.8                           0.563                4.50              0.375                                 ok           False                  False
  GILD           96.88               32            0.53              0.58        154.99                28.96         0.478 below_threshold              0.784             63.3                           0.663               -9.66             -1.340 downtrend_blocked_slope_and_streak           False                  False
  ROST           86.36               44            0.12              0.17        197.92                37.09         0.466 below_threshold              0.653             78.9                           0.502               -4.16             -0.404                                 ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-17T10:30:06.858095-05:00 early_entry_1030 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:25:05.885378-05:00 early_entry_1025 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:20:05.148151-05:00 early_entry_1020 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:15:04.301588-05:00 early_entry_1015 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:10:06.306965-05:00 early_entry_1010 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:05:04.268360-05:00 early_entry_1005 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:00:06.459180-05:00 early_entry_1000 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T09:20:05.410993-05:00     data_refresh       data_refresh                                             {'saved': 91, 'empty': 2}
2026-12-16T15:10:05.059828-05:00       entry_1500       slot_skipped                                       {"reason": "already_processed"}
2026-12-16T15:05:05.087233-05:00       entry_1500       slot_skipped                                       {"reason": "already_processed"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261217103006)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261217103006)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261217103006)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261217103006)

</details>
