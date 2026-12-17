# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-17 15:20:06 EST`
Last processed slot: `manage_1530`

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
  SHOP           85.71               35            1.02              1.20        167.74                68.17         0.529              pass              0.630             86.1                           0.679               18.18              1.953                                 ok            True                  False
 CMCSA           92.31               26            1.06              0.19         25.51                38.86         0.518              pass              0.655             56.1                           0.508                1.65              0.199                                 ok            True                  False
  CPRT           88.37               43            0.23              0.05         32.82                46.33         0.507              pass              0.734             86.8                           0.522               17.99              1.869                                 ok           False                  False
  VRSK           93.55               31            0.31              0.45        206.67                28.69         0.502              pass              0.785             77.7                           0.570                5.05              0.399                                 ok           False                  False
  GILD           96.77               31            0.57              0.62        154.97                28.96         0.482   below_threshold              0.770             60.6                           0.691               -9.69             -1.341 downtrend_blocked_slope_and_streak           False                  False
  ABNB           95.24               42            0.01              0.01        182.20                35.97         0.479   below_threshold              0.943             98.3                           0.622                0.01             -0.025                                 ok           False                  False
  GEHC           88.46               26            1.01              0.55         76.95                27.00         0.470   below_threshold              0.387              2.5                           0.106               -7.64             -1.123            downtrend_blocked_slope           False                  False
  MDLZ           94.74               38            0.06              0.03         62.58                16.33         0.425   below_threshold              0.909             95.5                           0.819               -5.88             -0.766 downtrend_blocked_slope_and_streak           False                  False
  MNST           81.40               43            0.05              0.01         43.93                26.81         0.421   below_threshold              0.566             95.5                           0.412                0.37             -0.262                                 ok           False                  False
  AAPL             NaN                0            0.00              0.00        328.75                20.27           NaN no_signal_history                NaN              NaN                           0.660               -5.22             -0.777 downtrend_blocked_slope_and_streak           False                  False
  ADBE             NaN                0            0.00              0.00        202.00                39.98           NaN no_signal_history                NaN              NaN                           0.738               -7.26             -0.999            downtrend_blocked_slope           False                  False
   ADI             NaN                0            0.00              0.00        359.80                99.35           NaN no_signal_history                NaN              NaN                           0.541               -1.36             -0.378                                 ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                  detail
2026-12-17T15:10:06.298420-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                         {"reason": "already_processed"}
2026-12-17T15:05:05.204367-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                         {"reason": "already_processed"}
2026-12-17T15:00:06.268677-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                         {"reason": "already_processed"}
2026-12-17T14:55:02.424550-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                         {"reason": "already_processed"}
2026-12-17T14:50:05.435654-05:00       entry_1500           entry_skipped                                                                                                                                                                                                                  {"reason": "no_trade_after_option_and_timing_filters"}
2026-12-17T14:50:05.435654-05:00       entry_1500 entry_candidate_skipped {"early_entry_score": 0.673, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 6.0, "option_spread_pct": 37.25, "option_volume": 2.0, "reason": "no_trade_low_option_liquidity", "ticker": "CMCSA", "timing_score": 0.526}
2026-12-17T14:50:05.435654-05:00       entry_1500 entry_candidate_skipped  {"early_entry_score": 0.691, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 3.0, "option_spread_pct": 16.42, "option_volume": 3.0, "reason": "no_trade_low_option_liquidity", "ticker": "SHOP", "timing_score": 0.527}
2026-12-17T14:50:05.435654-05:00       entry_1500          timing_overlay                                                                                                                                                            {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-17", "training_samples": 6093, "window": 5}
2026-12-17T12:00:04.431867-05:00 early_entry_1200      early_entry_shadow                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T11:55:05.308936-05:00 early_entry_1155      early_entry_shadow                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261217152006)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261217152006)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261217152006)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261217152006)

</details>
