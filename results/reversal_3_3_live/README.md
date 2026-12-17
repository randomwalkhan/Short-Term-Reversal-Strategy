# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-17 11:40:05 EST`
Last processed slot: `manage_1130`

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
 CMCSA           91.67               24            1.13              0.20         25.50                38.86         0.525              pass              0.616             52.8                           0.560                1.57              0.195                                 ok            True                  False
  SHOP           80.00               25            2.30              2.71        167.10                68.17         0.509              pass              0.357             68.7                           0.588               16.65              1.894                                 ok            True                  False
   KHC           95.24               21            0.24              0.04         23.29                34.54         0.589              pass              0.788             85.1                           0.799               -7.17             -0.967 downtrend_blocked_slope_and_streak           False                  False
  CHTR           97.83               46            0.01              0.01        172.35                66.60         0.576              pass              0.957             99.8                           0.768               14.16              1.248                                 ok           False                  False
  GILD           94.74               19            1.00              1.08        154.78                28.96         0.530              pass              0.600             31.4                           0.403              -10.08             -1.361 downtrend_blocked_slope_and_streak           False                  False
  VRSK           93.33               30            0.48              0.69        206.56                28.69         0.499   below_threshold              0.737             66.1                           0.636                4.88              0.392                                 ok           False                  False
   WMT           85.29               34            0.26              0.21        119.34                18.96         0.446   below_threshold              0.579             77.6                           0.697               -5.30             -0.634 downtrend_blocked_slope_and_streak           False                  False
  MDLZ           94.44               36            0.20              0.09         62.55                16.33         0.429   below_threshold              0.859             86.0                           0.665               -6.01             -0.773 downtrend_blocked_slope_and_streak           False                  False
  GEHC           92.31               39            0.48              0.26         77.07                27.00         0.427   below_threshold              0.711             49.0                           0.338               -7.14             -1.099            downtrend_blocked_slope           False                  False
  AAPL             NaN                0            0.00              0.00        328.42                20.27           NaN no_signal_history                NaN              NaN                           0.818               -5.31             -0.782 downtrend_blocked_slope_and_streak           False                  False
  ABNB             NaN                0            0.00              0.00        182.84                35.97           NaN no_signal_history                NaN              NaN                           0.730                0.36             -0.009                                 ok           False                  False
  ADBE             NaN                0            0.00              0.00        201.48                39.98           NaN no_signal_history                NaN              NaN                           0.852               -7.50             -1.011            downtrend_blocked_slope           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             detail
2026-12-17T11:40:05.370435-05:00 early_entry_1140 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T11:35:05.231274-05:00 early_entry_1135 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T11:30:05.040220-05:00 early_entry_1130 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T11:25:06.153642-05:00 early_entry_1125 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T11:20:06.186215-05:00 early_entry_1120 early_entry_shadow {"contract_symbol": "APP270122C00445000", "current_drop_pct": 0.64, "early_entry_score": 0.775, "early_reclaim_pct": 79.5, "entry_ask": 38.4, "entry_bid": 30.1, "entry_mode": "early", "entry_option_price": 34.25, "hypothetical_budget": 36575.58, "hypothetical_contracts": 10, "matched_signals": 43, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 11.0, "option_spread_pct": 24.23, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.794, "shadow_only": true, "success_rate": 90.7, "ticker": "APP", "timing_score": 0.514, "top_candidates": [{"current_drop_pct": 0.64, "early_entry_score": 0.775, "early_reclaim_pct": 79.5, "matched_signals": 43, "recovery_stability_score": 0.794, "success_rate": 90.7, "ticker": "APP", "timing_score": 0.514, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-17T11:15:05.676568-05:00 early_entry_1115 early_entry_shadow   {"contract_symbol": "APP270122C00445000", "current_drop_pct": 0.6, "early_entry_score": 0.784, "early_reclaim_pct": 80.6, "entry_ask": 38.4, "entry_bid": 30.1, "entry_mode": "early", "entry_option_price": 34.25, "hypothetical_budget": 36575.58, "hypothetical_contracts": 10, "matched_signals": 44, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 11.0, "option_spread_pct": 24.23, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.828, "shadow_only": true, "success_rate": 90.91, "ticker": "APP", "timing_score": 0.51, "top_candidates": [{"current_drop_pct": 0.6, "early_entry_score": 0.784, "early_reclaim_pct": 80.6, "matched_signals": 44, "recovery_stability_score": 0.828, "success_rate": 90.91, "ticker": "APP", "timing_score": 0.51, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-17T11:10:06.321427-05:00 early_entry_1110 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T11:05:05.518309-05:00 early_entry_1105 early_entry_shadow  {"contract_symbol": "APP270122C00445000", "current_drop_pct": 0.71, "early_entry_score": 0.751, "early_reclaim_pct": 77.2, "entry_ask": 38.4, "entry_bid": 30.0, "entry_mode": "early", "entry_option_price": 34.2, "hypothetical_budget": 36575.58, "hypothetical_contracts": 10, "matched_signals": 40, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 11.0, "option_spread_pct": 24.56, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.877, "shadow_only": true, "success_rate": 90.0, "ticker": "APP", "timing_score": 0.528, "top_candidates": [{"current_drop_pct": 0.71, "early_entry_score": 0.751, "early_reclaim_pct": 77.2, "matched_signals": 40, "recovery_stability_score": 0.877, "success_rate": 90.0, "ticker": "APP", "timing_score": 0.528, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-17T11:00:05.327440-05:00 early_entry_1100 early_entry_shadow  {"contract_symbol": "APP270122C00445000", "current_drop_pct": 0.79, "early_entry_score": 0.742, "early_reclaim_pct": 74.5, "entry_ask": 38.4, "entry_bid": 30.0, "entry_mode": "early", "entry_option_price": 34.2, "hypothetical_budget": 36575.58, "hypothetical_contracts": 10, "matched_signals": 40, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 11.0, "option_spread_pct": 24.56, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.865, "shadow_only": true, "success_rate": 90.0, "ticker": "APP", "timing_score": 0.523, "top_candidates": [{"current_drop_pct": 0.79, "early_entry_score": 0.742, "early_reclaim_pct": 74.5, "matched_signals": 40, "recovery_stability_score": 0.865, "success_rate": 90.0, "ticker": "APP", "timing_score": 0.523, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-17T10:55:05.068940-05:00 early_entry_1055 early_entry_shadow  {"contract_symbol": "APP270122C00445000", "current_drop_pct": 0.97, "early_entry_score": 0.724, "early_reclaim_pct": 68.7, "entry_ask": 38.4, "entry_bid": 30.0, "entry_mode": "early", "entry_option_price": 34.2, "hypothetical_budget": 36575.58, "hypothetical_contracts": 10, "matched_signals": 40, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 11.0, "option_spread_pct": 24.56, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.712, "shadow_only": true, "success_rate": 90.0, "ticker": "APP", "timing_score": 0.512, "top_candidates": [{"current_drop_pct": 0.97, "early_entry_score": 0.724, "early_reclaim_pct": 68.7, "matched_signals": 40, "recovery_stability_score": 0.712, "success_rate": 90.0, "ticker": "APP", "timing_score": 0.512, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261217114005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261217114005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261217114005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261217114005)

</details>
