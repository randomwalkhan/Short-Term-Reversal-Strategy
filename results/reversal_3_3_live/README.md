# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-17 12:45:05 EST`
Last processed slot: `manual`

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
  SHOP           83.33               30            1.38              1.62        167.56                68.17         0.536              pass              0.520             81.3                           0.697               17.75              1.937                                 ok            True                  False
 CMCSA           92.31               26            1.06              0.19         25.51                38.86         0.518              pass              0.655             56.1                           0.613                1.65              0.199                                 ok            True                  False
   KHC           95.00               20            0.25              0.04         23.29                34.54         0.594              pass              0.779             84.4                           0.704               -7.18             -0.967 downtrend_blocked_slope_and_streak           False                  False
   APP           91.30               46            0.46              1.45        447.59                70.64         0.507              pass              0.808             85.2                           0.545               11.30              1.323                                 ok           False                  False
  VRSK           94.74               38            0.10              0.14        206.80                28.69         0.473   below_threshold              0.906             93.2                           0.757                5.28              0.409                                 ok           False                  False
  GILD           97.30               37            0.30              0.33        155.10                28.96         0.460   below_threshold              0.864             79.2                           0.691               -9.45             -1.329 downtrend_blocked_slope_and_streak           False                  False
   WMT           86.11               36            0.10              0.09        119.39                18.96         0.444   below_threshold              0.653             90.8                           0.771               -5.15             -0.627 downtrend_blocked_slope_and_streak           False                  False
  GEHC           92.11               38            0.52              0.28         77.06                27.00         0.431   below_threshold              0.687             44.8                           0.386               -7.18             -1.100            downtrend_blocked_slope           False                  False
  MDLZ           94.59               37            0.14              0.06         62.56                16.33         0.427   below_threshold              0.883             90.4                           0.730               -5.95             -0.770 downtrend_blocked_slope_and_streak           False                  False
  AAPL             NaN                0            0.00              0.00        329.12                20.27           NaN no_signal_history                NaN              NaN                           0.755               -5.11             -0.772 downtrend_blocked_slope_and_streak           False                  False
  ABNB             NaN                0            0.00              0.00        183.01                35.97           NaN no_signal_history                NaN              NaN                           0.644                0.46             -0.005                                 ok           False                  False
  ADBE             NaN                0            0.00              0.00        202.65                39.98           NaN no_signal_history                NaN              NaN                           0.819               -6.96             -0.985            downtrend_blocked_slope           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             detail
2026-12-17T12:00:04.431867-05:00 early_entry_1200 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T11:55:05.308936-05:00 early_entry_1155 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T11:50:05.235061-05:00 early_entry_1150 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T11:45:05.296939-05:00 early_entry_1145 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T11:40:05.370435-05:00 early_entry_1140 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T11:35:05.231274-05:00 early_entry_1135 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T11:30:05.040220-05:00 early_entry_1130 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T11:25:06.153642-05:00 early_entry_1125 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T11:20:06.186215-05:00 early_entry_1120 early_entry_shadow {"contract_symbol": "APP270122C00445000", "current_drop_pct": 0.64, "early_entry_score": 0.775, "early_reclaim_pct": 79.5, "entry_ask": 38.4, "entry_bid": 30.1, "entry_mode": "early", "entry_option_price": 34.25, "hypothetical_budget": 36575.58, "hypothetical_contracts": 10, "matched_signals": 43, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 11.0, "option_spread_pct": 24.23, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.794, "shadow_only": true, "success_rate": 90.7, "ticker": "APP", "timing_score": 0.514, "top_candidates": [{"current_drop_pct": 0.64, "early_entry_score": 0.775, "early_reclaim_pct": 79.5, "matched_signals": 43, "recovery_stability_score": 0.794, "success_rate": 90.7, "ticker": "APP", "timing_score": 0.514, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-17T11:15:05.676568-05:00 early_entry_1115 early_entry_shadow   {"contract_symbol": "APP270122C00445000", "current_drop_pct": 0.6, "early_entry_score": 0.784, "early_reclaim_pct": 80.6, "entry_ask": 38.4, "entry_bid": 30.1, "entry_mode": "early", "entry_option_price": 34.25, "hypothetical_budget": 36575.58, "hypothetical_contracts": 10, "matched_signals": 44, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 11.0, "option_spread_pct": 24.23, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.828, "shadow_only": true, "success_rate": 90.91, "ticker": "APP", "timing_score": 0.51, "top_candidates": [{"current_drop_pct": 0.6, "early_entry_score": 0.784, "early_reclaim_pct": 80.6, "matched_signals": 44, "recovery_stability_score": 0.828, "success_rate": 90.91, "ticker": "APP", "timing_score": 0.51, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261217124505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261217124505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261217124505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261217124505)

</details>
