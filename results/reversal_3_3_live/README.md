# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-17 14:50:05 EST`
Last processed slot: `entry_1500`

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
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score     timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
  SHOP           86.84               38            0.75              0.88        167.88                68.17         0.527              pass              0.691             89.8                           0.805               18.51              1.966                                 ok            True                  False
 CMCSA           92.31               26            0.92              0.16         25.52                38.86         0.526              pass              0.673             61.8                           0.472                1.79              0.205                                 ok            True                  False
   KHC           91.67               24            0.04              0.01         23.31                34.54         0.576              pass              0.754             97.3                           0.839               -6.99             -0.958 downtrend_blocked_slope_and_streak           False                  False
  GILD          100.00               16            1.05              1.14        154.75                28.96         0.554              pass              0.578             27.7                           0.244              -10.13             -1.363 downtrend_blocked_slope_and_streak           False                  False
   APP           91.30               46            0.28              0.88        447.83                70.64         0.518              pass              0.826             91.0                           0.745               11.51              1.331                                 ok           False                  False
  CPRT           88.37               43            0.15              0.03         32.83                46.33         0.512              pass              0.748             91.2                           0.607               18.08              1.872                                 ok           False                  False
  ABNB           95.12               41            0.09              0.12        182.16                35.97         0.480   below_threshold              0.906             85.9                           0.500               -0.08             -0.029                                 ok           False                  False
  VRSK           94.87               39            0.01              0.01        206.85                28.69         0.472   below_threshold              0.935             99.3                           0.815                5.37              0.413                                 ok           False                  False
  GEHC           90.32               31            0.87              0.47         76.98                27.00         0.450   below_threshold              0.496             11.8                           0.269               -7.51             -1.116            downtrend_blocked_slope           False                  False
  REGN           97.78               45            0.01              0.04       1022.50                29.59         0.441   below_threshold              0.934             96.7                           0.493                2.11             -0.013                                 ok           False                  False
  MDLZ           97.14               35            0.30              0.13         62.53                16.33         0.433   below_threshold              0.847             78.9                           0.594               -6.11             -0.777 downtrend_blocked_slope_and_streak           False                  False
  AAPL             NaN                0            0.00              0.00        329.14                20.27           NaN no_signal_history                NaN              NaN                           0.791               -5.11             -0.772 downtrend_blocked_slope_and_streak           False                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                  detail
2026-12-17T14:50:05.435654-05:00       entry_1500           entry_skipped                                                                                                                                                                                                                  {"reason": "no_trade_after_option_and_timing_filters"}
2026-12-17T14:50:05.435654-05:00       entry_1500 entry_candidate_skipped {"early_entry_score": 0.673, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 6.0, "option_spread_pct": 37.25, "option_volume": 2.0, "reason": "no_trade_low_option_liquidity", "ticker": "CMCSA", "timing_score": 0.526}
2026-12-17T14:50:05.435654-05:00       entry_1500 entry_candidate_skipped  {"early_entry_score": 0.691, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 3.0, "option_spread_pct": 16.42, "option_volume": 3.0, "reason": "no_trade_low_option_liquidity", "ticker": "SHOP", "timing_score": 0.527}
2026-12-17T14:50:05.435654-05:00       entry_1500          timing_overlay                                                                                                                                                            {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-17", "training_samples": 6093, "window": 5}
2026-12-17T12:00:04.431867-05:00 early_entry_1200      early_entry_shadow                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T11:55:05.308936-05:00 early_entry_1155      early_entry_shadow                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T11:50:05.235061-05:00 early_entry_1150      early_entry_shadow                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T11:45:05.296939-05:00 early_entry_1145      early_entry_shadow                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T11:40:05.370435-05:00 early_entry_1140      early_entry_shadow                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T11:35:05.231274-05:00 early_entry_1135      early_entry_shadow                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261217145005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261217145005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261217145005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261217145005)

</details>
