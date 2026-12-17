# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-17 10:40:05 EST`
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
  CHTR           96.97               33            1.38              1.67        171.64                66.60         0.575            pass              0.761             50.2                           0.526               12.59              1.185                                 ok            True                  False
   APP           89.29               28            1.84              5.78        445.73                70.64         0.535            pass              0.544             40.8                           0.489                9.76              1.259                                 ok            True                  False
  SHOP           80.00               25            1.92              2.26        167.29                68.17         0.531            pass              0.375             73.9                           0.631               17.11              1.912                                 ok            True                  False
 CMCSA           91.67               24            1.13              0.20         25.50                38.86         0.525            pass              0.616             52.8                           0.759                1.57              0.195                                 ok            True                  False
  DXCM           88.10               42            0.39              0.21         77.78                72.27         0.610            pass              0.618             46.9                           0.313                8.43              0.631                                 ok           False                  False
   KHC           88.89                9            1.09              0.18         23.23                34.54         0.604            pass              0.391             31.1                           0.533               -7.96             -1.006 downtrend_blocked_slope_and_streak           False                  False
  GILD          100.00               15            1.09              1.18        154.73                28.96         0.558            pass              0.565             25.2                           0.262              -10.16             -1.365 downtrend_blocked_slope_and_streak           False                  False
   PEP           96.30               27            0.06              0.05        136.08                20.58         0.530            pass              0.850             94.6                           0.648               -1.45             -0.121                                 ok           False                  False
   TRI           90.24               41            0.05              0.03         98.94                42.10         0.496 below_threshold              0.812             96.4                           0.827               -7.97             -1.220 downtrend_blocked_slope_and_streak           False                  False
  VRSK           93.10               29            0.71              1.03        206.42                28.69         0.491 below_threshold              0.674             49.5                           0.597                4.63              0.381                                 ok           False                  False
  ROST           86.05               43            0.17              0.24        197.89                37.09         0.469 below_threshold              0.619             70.2                           0.463               -4.21             -0.406                                 ok           False                  False
  ADBE           81.25               32            1.02              1.44        200.66                39.98         0.455 below_threshold              0.295             23.2                           0.209               -8.53             -1.062            downtrend_blocked_slope           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-17T10:40:05.533651-05:00 early_entry_1040 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:35:05.309969-05:00 early_entry_1035 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:30:06.858095-05:00 early_entry_1030 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:25:05.885378-05:00 early_entry_1025 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:20:05.148151-05:00 early_entry_1020 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:15:04.301588-05:00 early_entry_1015 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:10:06.306965-05:00 early_entry_1010 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:05:04.268360-05:00 early_entry_1005 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:00:06.459180-05:00 early_entry_1000 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T09:20:05.410993-05:00     data_refresh       data_refresh                                             {'saved': 91, 'empty': 2}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261217104005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261217104005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261217104005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261217104005)

</details>
