# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-17 14:55:02 EST`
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
  SHOP           86.84               38            0.65              0.77        167.93                68.17         0.533              pass              0.696             91.2                           0.872               18.62              1.970                                 ok            True                  False
 CMCSA           92.31               26            0.96              0.17         25.52                38.86         0.524              pass              0.668             60.1                           0.460                1.75              0.203                                 ok            True                  False
   KHC           92.00               25            0.00              0.00         23.31                34.54         0.573              pass              0.777            100.0                           0.848               -6.95             -0.956 downtrend_blocked_slope_and_streak           False                  False
  GILD           94.74               19            1.00              1.09        154.77                28.96         0.530              pass              0.599             31.0                           0.277              -10.09             -1.361 downtrend_blocked_slope_and_streak           False                  False
   APP           91.67               48            0.13              0.42        448.03                70.64         0.515              pass              0.850             95.7                           0.800               11.67              1.338                                 ok           False                  False
  CPRT           88.64               44            0.11              0.02         32.83                46.33         0.509              pass              0.763             93.9                           0.753               18.13              1.874                                 ok           False                  False
  GEHC           90.00               30            0.91              0.49         76.97                27.00         0.454   below_threshold              0.469              7.9                           0.215               -7.54             -1.118            downtrend_blocked_slope           False                  False
  REGN           97.78               45            0.04              0.26       1022.41                29.59         0.439   below_threshold              0.876             77.4                           0.419                2.07             -0.014                                 ok           False                  False
  MDLZ           97.14               35            0.28              0.12         62.54                16.33         0.435   below_threshold              0.851             80.3                           0.625               -6.09             -0.776 downtrend_blocked_slope_and_streak           False                  False
  AAPL             NaN                0            0.00              0.00        329.04                20.27           NaN no_signal_history                NaN              NaN                           0.796               -5.13             -0.773 downtrend_blocked_slope_and_streak           False                  False
  ABNB             NaN                0            0.00              0.00        182.32                35.97           NaN no_signal_history                NaN              NaN                           0.567                0.08             -0.022                                 ok           False                  False
  ADBE             NaN                0            0.00              0.00        202.15                39.98           NaN no_signal_history                NaN              NaN                           0.756               -7.19             -0.996            downtrend_blocked_slope           False                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                  detail
2026-12-17T14:55:02.424550-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                         {"reason": "already_processed"}
2026-12-17T14:50:05.435654-05:00       entry_1500           entry_skipped                                                                                                                                                                                                                  {"reason": "no_trade_after_option_and_timing_filters"}
2026-12-17T14:50:05.435654-05:00       entry_1500 entry_candidate_skipped {"early_entry_score": 0.673, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 6.0, "option_spread_pct": 37.25, "option_volume": 2.0, "reason": "no_trade_low_option_liquidity", "ticker": "CMCSA", "timing_score": 0.526}
2026-12-17T14:50:05.435654-05:00       entry_1500 entry_candidate_skipped  {"early_entry_score": 0.691, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 3.0, "option_spread_pct": 16.42, "option_volume": 3.0, "reason": "no_trade_low_option_liquidity", "ticker": "SHOP", "timing_score": 0.527}
2026-12-17T14:50:05.435654-05:00       entry_1500          timing_overlay                                                                                                                                                            {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-17", "training_samples": 6093, "window": 5}
2026-12-17T12:00:04.431867-05:00 early_entry_1200      early_entry_shadow                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T11:55:05.308936-05:00 early_entry_1155      early_entry_shadow                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T11:50:05.235061-05:00 early_entry_1150      early_entry_shadow                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T11:45:05.296939-05:00 early_entry_1145      early_entry_shadow                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T11:40:05.370435-05:00 early_entry_1140      early_entry_shadow                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261217145502)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261217145502)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261217145502)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261217145502)

</details>
