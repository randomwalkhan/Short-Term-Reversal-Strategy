# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-17 10:20:05 EST`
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
  CHTR           96.88               32            1.69              2.04        171.47                66.60         0.566            pass              0.665             20.4                           0.240               12.23              1.171                                 ok            True                  False
 CMCSA           88.24               17            1.56              0.28         25.47                38.86         0.540            pass              0.425             35.0                           0.514                1.12              0.175                                 ok            True                  False
   APP           89.66               29            1.82              5.70        445.77                70.64         0.531            pass              0.562             41.6                           0.314                9.79              1.260                                 ok            True                  False
  SHOP           80.95               21            2.76              3.25        166.87                68.17         0.510            pass              0.337             62.5                           0.782               16.11              1.873                                 ok            True                  False
  DXCM           88.10               42            0.26              0.14         77.81                72.27         0.618            pass              0.671             64.6                           0.310                8.57              0.637                                 ok           False                  False
   KHC           83.33                6            1.37              0.22         23.21                34.54         0.599            pass              0.189             13.5                           0.178               -8.22             -1.019 downtrend_blocked_slope_and_streak           False                  False
   PEP           96.30               27            0.10              0.09        136.06                20.58         0.527            pass              0.839             91.0                           0.684               -1.49             -0.123                                 ok           False                  False
   TRI           89.74               39            0.10              0.07         98.92                42.10         0.505            pass              0.782             92.6                           0.812               -8.02             -1.222 downtrend_blocked_slope_and_streak           False                  False
  VRSK           93.10               29            0.78              1.13        206.37                28.69         0.487 below_threshold              0.658             44.5                           0.604                4.56              0.378                                 ok           False                  False
  ROST           85.37               41            0.24              0.34        197.85                37.09         0.476 below_threshold              0.564             57.9                           0.423               -4.28             -0.409                                 ok           False                  False
  GILD           97.44               39            0.13              0.14        155.18                28.96         0.458 below_threshold              0.913             91.4                           0.811               -9.29             -1.321 downtrend_blocked_slope_and_streak           False                  False
  ADSK           86.05               43            0.04              0.06        216.78                38.89         0.456 below_threshold              0.699             97.2                           0.819               -8.59             -1.200 downtrend_blocked_slope_and_streak           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-17T10:20:05.148151-05:00 early_entry_1020 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:15:04.301588-05:00 early_entry_1015 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:10:06.306965-05:00 early_entry_1010 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:05:04.268360-05:00 early_entry_1005 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:00:06.459180-05:00 early_entry_1000 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T09:20:05.410993-05:00     data_refresh       data_refresh                                             {'saved': 91, 'empty': 2}
2026-12-16T15:10:05.059828-05:00       entry_1500       slot_skipped                                       {"reason": "already_processed"}
2026-12-16T15:05:05.087233-05:00       entry_1500       slot_skipped                                       {"reason": "already_processed"}
2026-12-16T15:00:06.375699-05:00       entry_1500       slot_skipped                                       {"reason": "already_processed"}
2026-12-16T14:55:04.963528-05:00       entry_1500       slot_skipped                                       {"reason": "already_processed"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261217102005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261217102005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261217102005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261217102005)

</details>
