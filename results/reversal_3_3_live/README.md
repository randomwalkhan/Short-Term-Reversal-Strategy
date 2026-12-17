# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-17 10:35:05 EST`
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
  CHTR           96.88               32            1.71              2.07        171.46                66.60         0.562            pass              0.718             38.3                           0.313               12.21              1.170                                 ok            True                  False
  SHOP           83.33               30            1.41              1.67        167.55                68.17         0.534            pass              0.518             80.8                           0.631               17.71              1.935                                 ok            True                  False
   APP           88.89               27            1.99              6.24        445.54                70.64         0.532            pass              0.512             36.1                           0.423                9.60              1.253                                 ok            True                  False
 CMCSA           90.91               22            1.27              0.23         25.49                38.86         0.529            pass              0.565             47.2                           0.719                1.43              0.189                                 ok            True                  False
   KHC           90.00               10            1.01              0.16         23.24                34.54         0.605            pass              0.437             36.5                           0.520               -7.88             -1.002 downtrend_blocked_slope_and_streak           False                  False
  DXCM           86.96               46            0.05              0.03         77.86                72.27         0.604            pass              0.725             92.9                           0.483                8.79              0.646                                 ok           False                  False
  GILD           96.15               26            0.68              0.73        154.93                28.96         0.507            pass              0.718             53.5                           0.441               -9.79             -1.346 downtrend_blocked_slope_and_streak           False                  False
   TRI           90.24               41            0.02              0.01         98.94                42.10         0.498 below_threshold              0.819             98.5                           0.858               -7.95             -1.219 downtrend_blocked_slope_and_streak           False                  False
  VRSK           92.86               28            0.84              1.21        206.34                28.69         0.489 below_threshold              0.634             40.8                           0.535                4.50              0.375                                 ok           False                  False
  ROST           86.36               44            0.14              0.20        197.90                37.09         0.465 below_threshold              0.641             75.0                           0.480               -4.19             -0.405                                 ok           False                  False
  ISRG           85.71               42            0.27              0.78        406.84                37.53         0.451 below_threshold              0.633             78.6                           0.769               -3.09             -0.464            downtrend_blocked_slope           False                  False
   WMT           85.71               35            0.13              0.11        119.38                18.96         0.448 below_threshold              0.629             88.2                           0.759               -5.18             -0.628 downtrend_blocked_slope_and_streak           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-17T10:35:05.309969-05:00 early_entry_1035 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:30:06.858095-05:00 early_entry_1030 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:25:05.885378-05:00 early_entry_1025 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:20:05.148151-05:00 early_entry_1020 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:15:04.301588-05:00 early_entry_1015 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:10:06.306965-05:00 early_entry_1010 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:05:04.268360-05:00 early_entry_1005 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:00:06.459180-05:00 early_entry_1000 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T09:20:05.410993-05:00     data_refresh       data_refresh                                             {'saved': 91, 'empty': 2}
2026-12-16T15:10:05.059828-05:00       entry_1500       slot_skipped                                       {"reason": "already_processed"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261217103505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261217103505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261217103505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261217103505)

</details>
