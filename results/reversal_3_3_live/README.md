# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-16 11:45:06 EST`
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

## Today's Closed Trades (2026-12-16)

```text
ticker asset_type execution_mode         instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct           exit_reason
   PEP     option         option PEP270115C00140000    129          2026-12-15         2026-12-16         2.98       2.682 -3844.2       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
  CHTR           94.87               39            0.69              0.84        173.11                66.50         0.574          pass              0.844             65.7                           0.676               13.11              1.624                                 ok            True                   True
  SHOP           85.29               34            1.20              1.41        167.92                70.33         0.559          pass              0.496             46.4                           0.331               16.80              1.899                                 ok            True                  False
  NVDA           65.85               41            0.00              0.00        119.22               125.95         0.773          pass              0.576             99.5                           0.578              -21.42             -2.339 downtrend_blocked_slope_and_streak           False                  False
  INSM           86.36               44            0.04              0.05        170.18                82.18         0.715          pass              0.636             65.0                           0.486               -0.28             -0.026                                 ok           False                  False
   KHC           91.67               12            0.80              0.13         23.58                34.31         0.599          pass              0.564             60.0                           0.711               -6.75             -0.746 downtrend_blocked_slope_and_streak           False                  False
   PEP           90.00               10            0.80              0.77        137.03                22.90         0.583          pass              0.513             62.5                           0.751               -2.58             -0.193           downtrend_blocked_streak           False                  False
   TRI           94.12               17            1.40              0.98         99.32                44.03         0.560          pass              0.642             54.2                           0.707              -10.55             -1.061 downtrend_blocked_slope_and_streak           False                  False
  TTWO          100.00                8            3.70              5.38        205.37                62.85         0.542          pass              0.527             24.2                           0.530              -16.77             -1.513            downtrend_blocked_slope           False                  False
 CMCSA           87.50                8            2.35              0.42         25.61                38.99         0.540          pass              0.339             28.4                           0.610               -0.42              0.338                                 ok           False                  False
  SBUX           87.50               16            1.25              0.90        102.51                27.29         0.530          pass              0.426             44.3                           0.501               -7.63             -0.858 downtrend_blocked_slope_and_streak           False                  False
   HON           95.00               20            1.38              2.10        216.38                32.21         0.525          pass              0.609             29.9                           0.330               -9.31             -0.905            downtrend_blocked_slope           False                  False
  AMZN           83.33               24            1.27              2.24        249.91                38.11         0.510          pass              0.353             39.8                           0.550               -5.64             -0.445            downtrend_blocked_slope           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                detail
2026-12-16T11:45:06.092713-05:00 early_entry_1145 early_entry_shadow {"contract_symbol": "CHTR270129C00170000", "current_drop_pct": 0.69, "early_entry_score": 0.844, "early_reclaim_pct": 65.7, "entry_ask": 20.0, "entry_bid": 14.2, "entry_mode": "early", "entry_option_price": 17.1, "hypothetical_budget": 36575.58, "hypothetical_contracts": 21, "matched_signals": 39, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 1.0, "option_spread_pct": 33.92, "option_volume": 7.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.676, "shadow_only": true, "success_rate": 94.87, "ticker": "CHTR", "timing_score": 0.574, "top_candidates": [{"current_drop_pct": 0.69, "early_entry_score": 0.844, "early_reclaim_pct": 65.7, "matched_signals": 39, "recovery_stability_score": 0.676, "success_rate": 94.87, "ticker": "CHTR", "timing_score": 0.574, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-16T11:40:05.865276-05:00 early_entry_1140 early_entry_shadow         {"contract_symbol": "CHTR270122C00170000", "current_drop_pct": 0.71, "early_entry_score": 0.831, "early_reclaim_pct": 64.6, "entry_ask": 15.6, "entry_bid": 10.9, "entry_mode": "early", "entry_option_price": 13.25, "hypothetical_budget": 36575.58, "hypothetical_contracts": 27, "matched_signals": 38, "option_liquidity_status": "low_open_interest,wide_spread", "option_open_interest": 23.0, "option_spread_pct": 35.47, "option_volume": 20.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.661, "shadow_only": true, "success_rate": 94.74, "ticker": "CHTR", "timing_score": 0.579, "top_candidates": [{"current_drop_pct": 0.71, "early_entry_score": 0.831, "early_reclaim_pct": 64.6, "matched_signals": 38, "recovery_stability_score": 0.661, "success_rate": 94.74, "ticker": "CHTR", "timing_score": 0.579, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-16T11:35:06.009495-05:00 early_entry_1135 early_entry_shadow           {"contract_symbol": "CHTR270122C00170000", "current_drop_pct": 0.59, "early_entry_score": 0.869, "early_reclaim_pct": 70.6, "entry_ask": 15.6, "entry_bid": 10.9, "entry_mode": "early", "entry_option_price": 13.25, "hypothetical_budget": 36575.58, "hypothetical_contracts": 27, "matched_signals": 40, "option_liquidity_status": "low_open_interest,wide_spread", "option_open_interest": 23.0, "option_spread_pct": 35.47, "option_volume": 20.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.655, "shadow_only": true, "success_rate": 95.0, "ticker": "CHTR", "timing_score": 0.573, "top_candidates": [{"current_drop_pct": 0.59, "early_entry_score": 0.869, "early_reclaim_pct": 70.6, "matched_signals": 40, "recovery_stability_score": 0.655, "success_rate": 95.0, "ticker": "CHTR", "timing_score": 0.573, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-16T11:30:05.751236-05:00 early_entry_1130 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T11:25:05.655769-05:00 early_entry_1125 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T11:20:06.977553-05:00 early_entry_1120 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T11:15:06.025396-05:00 early_entry_1115 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T11:10:05.915246-05:00 early_entry_1110 early_entry_shadow  {"contract_symbol": "CHTR270122C00175000", "current_drop_pct": 0.51, "early_entry_score": 0.882, "early_reclaim_pct": 74.9, "entry_ask": 12.7, "entry_bid": 8.7, "entry_mode": "early", "entry_option_price": 10.7, "hypothetical_budget": 36575.58, "hypothetical_contracts": 34, "matched_signals": 41, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 2.0, "option_spread_pct": 37.38, "option_volume": 0.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.758, "shadow_only": true, "success_rate": 95.12, "ticker": "CHTR", "timing_score": 0.572, "top_candidates": [{"current_drop_pct": 0.51, "early_entry_score": 0.882, "early_reclaim_pct": 74.9, "matched_signals": 41, "recovery_stability_score": 0.758, "success_rate": 95.12, "ticker": "CHTR", "timing_score": 0.572, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-16T11:05:06.601211-05:00 early_entry_1105 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T11:00:05.871031-05:00 early_entry_1100 early_entry_shadow         {"contract_symbol": "CHTR270122C00170000", "current_drop_pct": 0.61, "early_entry_score": 0.857, "early_reclaim_pct": 69.7, "entry_ask": 15.6, "entry_bid": 10.9, "entry_mode": "early", "entry_option_price": 13.25, "hypothetical_budget": 36575.58, "hypothetical_contracts": 27, "matched_signals": 39, "option_liquidity_status": "low_open_interest,wide_spread", "option_open_interest": 23.0, "option_spread_pct": 35.47, "option_volume": 20.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.759, "shadow_only": true, "success_rate": 94.87, "ticker": "CHTR", "timing_score": 0.579, "top_candidates": [{"current_drop_pct": 0.61, "early_entry_score": 0.857, "early_reclaim_pct": 69.7, "matched_signals": 39, "recovery_stability_score": 0.759, "success_rate": 94.87, "ticker": "CHTR", "timing_score": 0.579, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261216114506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261216114506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261216114506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261216114506)

</details>
