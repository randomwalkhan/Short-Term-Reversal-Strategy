# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-17 15:40:05 EST`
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
  CPRT           89.19               37            0.54              0.13         32.79                46.33         0.526              pass              0.683             68.6                           0.404               17.61              1.854                                 ok            True                  False
  SHOP           85.29               34            1.20              1.41        167.65                68.17         0.524              pass              0.605             83.7                           0.611               17.97              1.945                                 ok            True                  False
 CMCSA           90.00               30            0.72              0.13         25.53                38.86         0.509              pass              0.661             69.9                           0.588                1.99              0.214                                 ok            True                  False
   APP           91.67               48            0.05              0.15        448.15                70.64         0.520              pass              0.859             98.5                           0.690               11.77              1.342                                 ok           False                  False
  VRSK           93.10               29            0.80              1.15        206.37                28.69         0.485   below_threshold              0.656             43.7                           0.262                4.54              0.377                                 ok           False                  False
  GILD           97.30               37            0.30              0.33        155.10                28.96         0.460   below_threshold              0.864             79.2                           0.784               -9.45             -1.329 downtrend_blocked_slope_and_streak           False                  False
  GEHC           90.00               30            0.89              0.48         76.97                27.00         0.454   below_threshold              0.487             13.7                           0.307               -7.53             -1.118            downtrend_blocked_slope           False                  False
  PCAR           86.36               44            0.02              0.01        103.06                32.12         0.437   below_threshold              0.700             95.7                           0.462               -8.89             -1.082 downtrend_blocked_slope_and_streak           False                  False
  MDLZ           94.59               37            0.11              0.05         62.57                16.33         0.429   below_threshold              0.888             92.1                           0.774               -5.93             -0.769 downtrend_blocked_slope_and_streak           False                  False
  AAPL             NaN                0            0.00              0.00        328.12                20.27           NaN no_signal_history                NaN              NaN                           0.700               -5.40             -0.786 downtrend_blocked_slope_and_streak           False                  False
  ABNB             NaN                0            0.00              0.00        182.52                35.97           NaN no_signal_history                NaN              NaN                           0.686                0.19             -0.017                                 ok           False                  False
  ADBE             NaN                0            0.00              0.00        202.00                39.98           NaN no_signal_history                NaN              NaN                           0.718               -7.26             -0.999            downtrend_blocked_slope           False                  False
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

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261217154005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261217154005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261217154005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261217154005)

</details>
