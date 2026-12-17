# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-17 11:45:05 EST`
Last processed slot: `early_entry_1145`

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
 CMCSA           92.31               26            1.06              0.19         25.51                38.86         0.518              pass              0.655             56.1                           0.542                1.65              0.199                                 ok            True                  False
  SHOP           80.00               25            2.40              2.82        167.05                68.17         0.504              pass              0.353             67.4                           0.548               16.54              1.890                                 ok            True                  False
   KHC           91.67               24            0.04              0.01         23.31                34.54         0.576              pass              0.754             97.3                           0.853               -6.99             -0.958 downtrend_blocked_slope_and_streak           False                  False
  GILD           95.83               24            0.76              0.83        154.88                28.96         0.514              pass              0.687             47.6                           0.614               -9.87             -1.350 downtrend_blocked_slope_and_streak           False                  False
  VRSK           93.55               31            0.43              0.62        206.60                28.69         0.496   below_threshold              0.761             69.9                           0.706                4.93              0.394                                 ok           False                  False
   WMT           85.71               35            0.13              0.11        119.38                18.96         0.448   below_threshold              0.629             88.2                           0.762               -5.18             -0.628 downtrend_blocked_slope_and_streak           False                  False
  GEHC           91.89               37            0.56              0.30         77.05                27.00         0.434   below_threshold              0.663             40.7                           0.295               -7.22             -1.102            downtrend_blocked_slope           False                  False
  MDLZ           94.44               36            0.16              0.07         62.56                16.33         0.432   below_threshold              0.868             88.8                           0.638               -5.97             -0.771 downtrend_blocked_slope_and_streak           False                  False
  AAPL             NaN                0            0.00              0.00        328.81                20.27           NaN no_signal_history                NaN              NaN                           0.840               -5.20             -0.776 downtrend_blocked_slope_and_streak           False                  False
  ABNB             NaN                0            0.00              0.00        183.30                35.97           NaN no_signal_history                NaN              NaN                           0.775                0.62              0.003                                 ok           False                  False
  ADBE             NaN                0            0.00              0.00        201.79                39.98           NaN no_signal_history                NaN              NaN                           0.865               -7.36             -1.004            downtrend_blocked_slope           False                  False
   ADI             NaN                0            0.00              0.00        356.05                99.35           NaN no_signal_history                NaN              NaN                           0.449               -2.38             -0.426                                 ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             detail
2026-12-17T11:45:05.296939-05:00 early_entry_1145 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T11:40:05.370435-05:00 early_entry_1140 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T11:35:05.231274-05:00 early_entry_1135 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T11:30:05.040220-05:00 early_entry_1130 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T11:25:06.153642-05:00 early_entry_1125 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T11:20:06.186215-05:00 early_entry_1120 early_entry_shadow {"contract_symbol": "APP270122C00445000", "current_drop_pct": 0.64, "early_entry_score": 0.775, "early_reclaim_pct": 79.5, "entry_ask": 38.4, "entry_bid": 30.1, "entry_mode": "early", "entry_option_price": 34.25, "hypothetical_budget": 36575.58, "hypothetical_contracts": 10, "matched_signals": 43, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 11.0, "option_spread_pct": 24.23, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.794, "shadow_only": true, "success_rate": 90.7, "ticker": "APP", "timing_score": 0.514, "top_candidates": [{"current_drop_pct": 0.64, "early_entry_score": 0.775, "early_reclaim_pct": 79.5, "matched_signals": 43, "recovery_stability_score": 0.794, "success_rate": 90.7, "ticker": "APP", "timing_score": 0.514, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-17T11:15:05.676568-05:00 early_entry_1115 early_entry_shadow   {"contract_symbol": "APP270122C00445000", "current_drop_pct": 0.6, "early_entry_score": 0.784, "early_reclaim_pct": 80.6, "entry_ask": 38.4, "entry_bid": 30.1, "entry_mode": "early", "entry_option_price": 34.25, "hypothetical_budget": 36575.58, "hypothetical_contracts": 10, "matched_signals": 44, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 11.0, "option_spread_pct": 24.23, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.828, "shadow_only": true, "success_rate": 90.91, "ticker": "APP", "timing_score": 0.51, "top_candidates": [{"current_drop_pct": 0.6, "early_entry_score": 0.784, "early_reclaim_pct": 80.6, "matched_signals": 44, "recovery_stability_score": 0.828, "success_rate": 90.91, "ticker": "APP", "timing_score": 0.51, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-17T11:10:06.321427-05:00 early_entry_1110 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T11:05:05.518309-05:00 early_entry_1105 early_entry_shadow  {"contract_symbol": "APP270122C00445000", "current_drop_pct": 0.71, "early_entry_score": 0.751, "early_reclaim_pct": 77.2, "entry_ask": 38.4, "entry_bid": 30.0, "entry_mode": "early", "entry_option_price": 34.2, "hypothetical_budget": 36575.58, "hypothetical_contracts": 10, "matched_signals": 40, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 11.0, "option_spread_pct": 24.56, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.877, "shadow_only": true, "success_rate": 90.0, "ticker": "APP", "timing_score": 0.528, "top_candidates": [{"current_drop_pct": 0.71, "early_entry_score": 0.751, "early_reclaim_pct": 77.2, "matched_signals": 40, "recovery_stability_score": 0.877, "success_rate": 90.0, "ticker": "APP", "timing_score": 0.528, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-17T11:00:05.327440-05:00 early_entry_1100 early_entry_shadow  {"contract_symbol": "APP270122C00445000", "current_drop_pct": 0.79, "early_entry_score": 0.742, "early_reclaim_pct": 74.5, "entry_ask": 38.4, "entry_bid": 30.0, "entry_mode": "early", "entry_option_price": 34.2, "hypothetical_budget": 36575.58, "hypothetical_contracts": 10, "matched_signals": 40, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 11.0, "option_spread_pct": 24.56, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.865, "shadow_only": true, "success_rate": 90.0, "ticker": "APP", "timing_score": 0.523, "top_candidates": [{"current_drop_pct": 0.79, "early_entry_score": 0.742, "early_reclaim_pct": 74.5, "matched_signals": 40, "recovery_stability_score": 0.865, "success_rate": 90.0, "ticker": "APP", "timing_score": 0.523, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261217114505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261217114505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261217114505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261217114505)

</details>
