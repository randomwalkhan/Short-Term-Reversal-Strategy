# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-03 14:50:04 EST`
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

- Cash: `$45,266.80`
- Equity: `$89,541.80`
- Realized PnL: `$79,541.80`
- Unrealized PnL: `$0.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  AMGN     option         option AMGN270115C00480000       2026-12-03                   0     23     44275.0                 44275.0        19.25          19.25      477.92        478.14          bid_ask_mid                      19.25                bid_ask_mid                    True             0.0                    0.0         100.0               14              0.93         31.53           31.53                  35.54                 927.0           68.0               0.08                      ok
```

## Today's Closed Trades (2026-12-03)

```text
ticker asset_type execution_mode         instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct           exit_reason
   APP     option         option APP270115C00420000     12          2026-12-02         2026-12-03         36.7       33.03 -4404.0       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  UPRO           82.35               34            0.62              0.55        127.41                95.64         0.721          pass              0.548             84.4                           0.584                1.16              0.970                  ok            True                  False
  AMGN          100.00               14            0.93              3.14        481.06                35.54         0.611          pass              0.610             40.9                           0.406                8.29              0.984                  ok            True                  False
  ABNB           88.46               26            1.41              1.81        183.54                56.95         0.585          pass              0.539             49.4                           0.520                0.84              0.564                  ok            True                  False
  SHOP           84.85               33            1.24              1.24        142.03                67.83         0.546          pass              0.532             64.8                           0.636                0.98              0.777                  ok            True                  False
  IDXX          100.00               12            2.00             10.08        716.60                33.45         0.544          pass              0.561             31.1                           0.539                1.15              0.413                  ok            True                  False
  PYPL          100.00               16            1.75              0.72         58.68                36.83         0.543          pass              0.614             39.8                           0.479                0.12              0.649                  ok            True                  False
  SBUX           96.30               27            0.63              0.48        109.80                34.97         0.540          pass              0.748             60.1                           0.315                0.19              0.429                  ok            True                  False
  ORLY          100.00               10            1.59              1.04         92.64                19.76         0.534          pass              0.518             21.5                           0.313               -1.90             -0.042                  ok            True                  False
  GOOG           81.25               32            0.53              1.07        288.03                44.75         0.532          pass              0.460             75.5                           0.523                2.78              0.734                  ok            True                  False
  AMZN           80.95               21            1.51              2.78        261.28                45.41         0.528          pass              0.288             45.6                           0.489               -3.45              0.110                  ok            True                  False
  VRTX           91.67               24            1.34              5.06        537.70                40.09         0.520          pass              0.599             47.5                           0.567               -0.71              0.004                  ok            True                  False
  MDLZ          100.00               23            0.63              0.29         66.83                18.27         0.505          pass              0.700             54.4                           0.534               -0.04              0.107                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            detail
2026-12-03T14:50:04.681630-05:00       entry_1500                   entry                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              {"allocated_cash": 44275.0, "asset_type": "option", "contract_symbol": "AMGN270115C00480000", "contracts": 23, "early_entry_score": 0.61, "entry_mode": "regular", "entry_option_price": 19.25, "execution_mode": "option", "matched_signals": 14, "option_liquidity_status": "ok", "option_open_interest": 927.0, "option_spread_pct": 7.79, "option_volume": 68.0, "success_rate": 100.0, "ticker": "AMGN", "timing_score": 0.611}
2026-12-03T14:50:04.681630-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"early_entry_score": 0.548, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 2.0, "option_spread_pct": 28.17, "option_volume": 1.0, "reason": "no_trade_low_option_liquidity", "ticker": "UPRO", "timing_score": 0.721}
2026-12-03T14:50:04.681630-05:00       entry_1500          timing_overlay                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-03", "training_samples": 6196, "window": 5}
2026-12-03T12:00:04.593328-05:00 early_entry_1200      early_entry_shadow                     {"contract_symbol": "GEHC270115C00085000", "current_drop_pct": 0.74, "early_entry_score": 0.787, "early_reclaim_pct": 68.5, "entry_ask": 2.3, "entry_bid": 2.1, "entry_mode": "early", "entry_option_price": 2.2, "hypothetical_budget": 44770.9, "hypothetical_contracts": 203, "matched_signals": 34, "option_liquidity_status": "ok", "option_open_interest": 1066.0, "option_spread_pct": 9.09, "option_volume": 21.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.705, "shadow_only": true, "success_rate": 94.12, "ticker": "GEHC", "timing_score": 0.447, "top_candidates": [{"current_drop_pct": 0.74, "early_entry_score": 0.787, "early_reclaim_pct": 68.5, "matched_signals": 34, "recovery_stability_score": 0.705, "success_rate": 94.12, "ticker": "GEHC", "timing_score": 0.447, "trend_health_status": "ok"}, {"current_drop_pct": 0.8, "early_entry_score": 0.697, "early_reclaim_pct": 72.5, "matched_signals": 44, "recovery_stability_score": 0.637, "success_rate": 88.64, "ticker": "DASH", "timing_score": 0.489, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-03T11:55:05.570087-05:00 early_entry_1155      early_entry_shadow                  {"contract_symbol": "GEHC270115C00085000", "current_drop_pct": 0.89, "early_entry_score": 0.723, "early_reclaim_pct": 62.4, "entry_ask": 2.25, "entry_bid": 2.05, "entry_mode": "early", "entry_option_price": 2.15, "hypothetical_budget": 44770.9, "hypothetical_contracts": 208, "matched_signals": 30, "option_liquidity_status": "ok", "option_open_interest": 1066.0, "option_spread_pct": 9.3, "option_volume": 21.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.664, "shadow_only": true, "success_rate": 93.33, "ticker": "GEHC", "timing_score": 0.463, "top_candidates": [{"current_drop_pct": 0.89, "early_entry_score": 0.723, "early_reclaim_pct": 62.4, "matched_signals": 30, "recovery_stability_score": 0.664, "success_rate": 93.33, "ticker": "GEHC", "timing_score": 0.463, "trend_health_status": "ok"}, {"current_drop_pct": 0.81, "early_entry_score": 0.696, "early_reclaim_pct": 72.2, "matched_signals": 44, "recovery_stability_score": 0.655, "success_rate": 88.64, "ticker": "DASH", "timing_score": 0.488, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-03T11:50:04.689293-05:00 early_entry_1150      early_entry_shadow                                                                                                                                                                                                                                                           {"contract_symbol": "DASH270115C00180000", "current_drop_pct": 0.81, "early_entry_score": 0.696, "early_reclaim_pct": 72.2, "entry_ask": 8.7, "entry_bid": 8.25, "entry_mode": "early", "entry_option_price": 8.475, "hypothetical_budget": 44770.9, "hypothetical_contracts": 52, "matched_signals": 44, "option_liquidity_status": "ok", "option_open_interest": 13996.0, "option_spread_pct": 5.31, "option_volume": 28.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.679, "shadow_only": true, "success_rate": 88.64, "ticker": "DASH", "timing_score": 0.488, "top_candidates": [{"current_drop_pct": 0.81, "early_entry_score": 0.696, "early_reclaim_pct": 72.2, "matched_signals": 44, "recovery_stability_score": 0.679, "success_rate": 88.64, "ticker": "DASH", "timing_score": 0.488, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-03T11:45:05.600899-05:00 early_entry_1145      early_entry_shadow                {"contract_symbol": "GEHC270115C00085000", "current_drop_pct": 0.85, "early_entry_score": 0.739, "early_reclaim_pct": 64.0, "entry_ask": 2.3, "entry_bid": 2.05, "entry_mode": "early", "entry_option_price": 2.175, "hypothetical_budget": 44770.9, "hypothetical_contracts": 205, "matched_signals": 31, "option_liquidity_status": "ok", "option_open_interest": 1066.0, "option_spread_pct": 11.49, "option_volume": 21.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.709, "shadow_only": true, "success_rate": 93.55, "ticker": "GEHC", "timing_score": 0.459, "top_candidates": [{"current_drop_pct": 0.85, "early_entry_score": 0.739, "early_reclaim_pct": 64.0, "matched_signals": 31, "recovery_stability_score": 0.709, "success_rate": 93.55, "ticker": "GEHC", "timing_score": 0.459, "trend_health_status": "ok"}, {"current_drop_pct": 0.72, "early_entry_score": 0.712, "early_reclaim_pct": 75.3, "matched_signals": 45, "recovery_stability_score": 0.691, "success_rate": 88.89, "ticker": "DASH", "timing_score": 0.488, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-03T11:40:04.853745-05:00 early_entry_1140      early_entry_shadow                                                                                                                                                                                                                                                            {"contract_symbol": "DASH270115C00180000", "current_drop_pct": 0.63, "early_entry_score": 0.721, "early_reclaim_pct": 78.4, "entry_ask": 8.9, "entry_bid": 8.15, "entry_mode": "early", "entry_option_price": 8.525, "hypothetical_budget": 44770.9, "hypothetical_contracts": 52, "matched_signals": 45, "option_liquidity_status": "ok", "option_open_interest": 13996.0, "option_spread_pct": 8.8, "option_volume": 28.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.668, "shadow_only": true, "success_rate": 88.89, "ticker": "DASH", "timing_score": 0.493, "top_candidates": [{"current_drop_pct": 0.63, "early_entry_score": 0.721, "early_reclaim_pct": 78.4, "matched_signals": 45, "recovery_stability_score": 0.668, "success_rate": 88.89, "ticker": "DASH", "timing_score": 0.493, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-03T11:35:06.676445-05:00 early_entry_1135      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-03T11:30:05.783584-05:00 early_entry_1130      early_entry_shadow {"contract_symbol": "ODFL270115C00185000", "current_drop_pct": 0.66, "early_entry_score": 0.723, "early_reclaim_pct": 81.2, "entry_ask": 7.8, "entry_bid": 6.2, "entry_mode": "early", "entry_option_price": 7.0, "hypothetical_budget": 44770.9, "hypothetical_contracts": 63, "matched_signals": 32, "option_liquidity_status": "wide_spread", "option_open_interest": 455.0, "option_spread_pct": 22.86, "option_volume": 21.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.854, "shadow_only": true, "success_rate": 90.62, "ticker": "ODFL", "timing_score": 0.498, "top_candidates": [{"current_drop_pct": 0.66, "early_entry_score": 0.723, "early_reclaim_pct": 81.2, "matched_signals": 32, "recovery_stability_score": 0.854, "success_rate": 90.62, "ticker": "ODFL", "timing_score": 0.498, "trend_health_status": "ok"}, {"current_drop_pct": 0.75, "early_entry_score": 0.709, "early_reclaim_pct": 74.5, "matched_signals": 45, "recovery_stability_score": 0.625, "success_rate": 88.89, "ticker": "DASH", "timing_score": 0.486, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261203145004)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261203145004)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261203145004)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261203145004)

</details>
