# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-08 14:40:05 EST`
Last processed slot: `manage_1430`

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

- Cash: `$47,379.30`
- Equity: `$98,374.30`
- Realized PnL: `$84,654.30`
- Unrealized PnL: `$3,720.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  AMGN     option         option AMGN270115C00490000       2026-12-07                   1     31     47275.0                 50995.0        15.25          16.45      480.35        482.23          bid_ask_mid                      16.45                bid_ask_mid                    True          3720.0                   7.87         100.0               13              1.03         31.83            32.8                  30.47                1596.0           46.0               0.09                      ok
```

## Today's Closed Trades (2026-12-08)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
   LIN          100.00               11            0.76              2.78        520.97                18.38         0.591          pass              0.603             45.9                           0.482                0.54              0.081                                 ok            True                  False
  NXPI           91.43               35            0.97              1.75        257.51                71.71         0.572          pass              0.626             32.3                           0.382               -0.10              0.792                                 ok            True                  False
 GOOGL           80.00               30            0.50              1.01        287.32                46.04         0.556          pass              0.378             62.9                           0.518                1.57              0.402                                 ok            True                  False
  PYPL          100.00               21            1.08              0.44         57.65                34.50         0.551          pass              0.643             38.1                           0.376                3.83              0.241                                 ok            True                  False
  GOOG           80.00               30            0.57              1.13        283.49                43.43         0.540          pass              0.370             60.8                           0.409                1.09              0.344                                 ok            True                  False
  VRTX           93.55               31            0.84              3.21        544.67                39.36         0.534          pass              0.749             64.8                           0.626                0.54             -0.143                                 ok            True                   True
  SBUX           95.65               23            0.84              0.64        108.96                28.39         0.528          pass              0.666             42.1                           0.405                1.84              0.237                                 ok            True                  False
  SOXL           65.62               32            1.95              0.46         33.16               279.10         0.946          pass              0.424             60.8                           0.427              -24.30             -0.165                                 ok           False                  False
  NVDA           72.22               36            0.27              0.24        130.77               126.55         0.805          pass              0.504             83.5                           0.632              -20.79             -1.872 downtrend_blocked_slope_and_streak           False                  False
  MPWR           76.92               39            0.10              0.96       1306.87               122.82         0.746          pass              0.544             92.1                           0.488               -2.10              0.854                                 ok           False                  False
   ADI           97.44               39            0.29              0.68        338.97               101.36         0.744          pass              0.847             59.8                           0.411              -10.40              0.045                                 ok           False                  False
    MU           66.67               33            1.60              7.61        674.86               124.07         0.711          pass              0.360             45.0                           0.355               -5.71              0.853                                 ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     detail
2026-12-08T12:00:06.395130-05:00 early_entry_1200 early_entry_shadow {"contract_symbol": "ODFL270115C00175000", "current_drop_pct": 0.6, "early_entry_score": 0.763, "early_reclaim_pct": 67.9, "entry_ask": 9.1, "entry_bid": 7.5, "entry_mode": "early", "entry_option_price": 8.3, "hypothetical_budget": 23689.65, "hypothetical_contracts": 28, "matched_signals": 32, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 27.0, "option_spread_pct": 19.28, "option_volume": 4.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.753, "shadow_only": true, "success_rate": 93.75, "ticker": "ODFL", "timing_score": 0.461, "top_candidates": [{"current_drop_pct": 0.6, "early_entry_score": 0.763, "early_reclaim_pct": 67.9, "matched_signals": 32, "recovery_stability_score": 0.753, "success_rate": 93.75, "ticker": "ODFL", "timing_score": 0.461, "trend_health_status": "ok"}, {"current_drop_pct": 0.68, "early_entry_score": 0.75, "early_reclaim_pct": 71.5, "matched_signals": 36, "recovery_stability_score": 0.601, "success_rate": 91.67, "ticker": "VRTX", "timing_score": 0.508, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-08T11:55:05.405641-05:00 early_entry_1155 early_entry_shadow             {"contract_symbol": "VRTX270115C00540000", "current_drop_pct": 0.71, "early_entry_score": 0.747, "early_reclaim_pct": 70.5, "entry_ask": 27.0, "entry_bid": 21.8, "entry_mode": "early", "entry_option_price": 24.4, "hypothetical_budget": 23689.65, "hypothetical_contracts": 9, "matched_signals": 36, "option_liquidity_status": "low_volume,wide_spread", "option_open_interest": 513.0, "option_spread_pct": 21.31, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.572, "shadow_only": true, "success_rate": 91.67, "ticker": "VRTX", "timing_score": 0.507, "top_candidates": [{"current_drop_pct": 0.71, "early_entry_score": 0.747, "early_reclaim_pct": 70.5, "matched_signals": 36, "recovery_stability_score": 0.572, "success_rate": 91.67, "ticker": "VRTX", "timing_score": 0.507, "trend_health_status": "ok"}, {"current_drop_pct": 0.74, "early_entry_score": 0.728, "early_reclaim_pct": 60.3, "matched_signals": 31, "recovery_stability_score": 0.738, "success_rate": 93.55, "ticker": "ODFL", "timing_score": 0.459, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-08T11:50:04.440972-05:00 early_entry_1150 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-08T11:45:05.152466-05:00 early_entry_1145 early_entry_shadow                                                                                                                                                                                                                                         {"contract_symbol": "ODFL270115C00175000", "current_drop_pct": 0.7, "early_entry_score": 0.734, "early_reclaim_pct": 62.1, "entry_ask": 9.1, "entry_bid": 7.4, "entry_mode": "early", "entry_option_price": 8.25, "hypothetical_budget": 23689.65, "hypothetical_contracts": 28, "matched_signals": 31, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 27.0, "option_spread_pct": 20.61, "option_volume": 4.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.765, "shadow_only": true, "success_rate": 93.55, "ticker": "ODFL", "timing_score": 0.461, "top_candidates": [{"current_drop_pct": 0.7, "early_entry_score": 0.734, "early_reclaim_pct": 62.1, "matched_signals": 31, "recovery_stability_score": 0.765, "success_rate": 93.55, "ticker": "ODFL", "timing_score": 0.461, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-08T11:40:05.591477-05:00 early_entry_1140 early_entry_shadow                                                                                                                                                                                                                                                         {"contract_symbol": "VRTX270115C00540000", "current_drop_pct": 0.8, "early_entry_score": 0.788, "early_reclaim_pct": 66.4, "entry_ask": 27.0, "entry_bid": 21.8, "entry_mode": "early", "entry_option_price": 24.4, "hypothetical_budget": 23689.65, "hypothetical_contracts": 9, "matched_signals": 34, "option_liquidity_status": "low_volume,wide_spread", "option_open_interest": 513.0, "option_spread_pct": 21.31, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.556, "shadow_only": true, "success_rate": 94.12, "ticker": "VRTX", "timing_score": 0.518, "top_candidates": [{"current_drop_pct": 0.8, "early_entry_score": 0.788, "early_reclaim_pct": 66.4, "matched_signals": 34, "recovery_stability_score": 0.556, "success_rate": 94.12, "ticker": "VRTX", "timing_score": 0.518, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-08T11:35:05.290019-05:00 early_entry_1135 early_entry_shadow                                                                                                                                                                                                                                                           {"contract_symbol": "VRTX270115C00540000", "current_drop_pct": 0.66, "early_entry_score": 0.752, "early_reclaim_pct": 72.3, "entry_ask": 27.0, "entry_bid": 21.8, "entry_mode": "early", "entry_option_price": 24.4, "hypothetical_budget": 23689.65, "hypothetical_contracts": 9, "matched_signals": 36, "option_liquidity_status": "low_volume,wide_spread", "option_open_interest": 513.0, "option_spread_pct": 21.31, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.61, "shadow_only": true, "success_rate": 91.67, "ticker": "VRTX", "timing_score": 0.51, "top_candidates": [{"current_drop_pct": 0.66, "early_entry_score": 0.752, "early_reclaim_pct": 72.3, "matched_signals": 36, "recovery_stability_score": 0.61, "success_rate": 91.67, "ticker": "VRTX", "timing_score": 0.51, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-08T11:30:04.337104-05:00 early_entry_1130 early_entry_shadow                                                                                                                                                                                                                                                       {"contract_symbol": "VRTX270115C00540000", "current_drop_pct": 0.74, "early_entry_score": 0.742, "early_reclaim_pct": 69.0, "entry_ask": 27.0, "entry_bid": 21.6, "entry_mode": "early", "entry_option_price": 24.3, "hypothetical_budget": 23689.65, "hypothetical_contracts": 9, "matched_signals": 36, "option_liquidity_status": "low_volume,wide_spread", "option_open_interest": 513.0, "option_spread_pct": 22.22, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.638, "shadow_only": true, "success_rate": 91.67, "ticker": "VRTX", "timing_score": 0.505, "top_candidates": [{"current_drop_pct": 0.74, "early_entry_score": 0.742, "early_reclaim_pct": 69.0, "matched_signals": 36, "recovery_stability_score": 0.638, "success_rate": 91.67, "ticker": "VRTX", "timing_score": 0.505, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-08T11:25:02.301824-05:00 early_entry_1125 early_entry_shadow                                                                                                                                                                                                                                                       {"contract_symbol": "VRTX270115C00540000", "current_drop_pct": 0.71, "early_entry_score": 0.745, "early_reclaim_pct": 70.1, "entry_ask": 27.0, "entry_bid": 21.6, "entry_mode": "early", "entry_option_price": 24.3, "hypothetical_budget": 23689.65, "hypothetical_contracts": 9, "matched_signals": 36, "option_liquidity_status": "low_volume,wide_spread", "option_open_interest": 513.0, "option_spread_pct": 22.22, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.671, "shadow_only": true, "success_rate": 91.67, "ticker": "VRTX", "timing_score": 0.506, "top_candidates": [{"current_drop_pct": 0.71, "early_entry_score": 0.745, "early_reclaim_pct": 70.1, "matched_signals": 36, "recovery_stability_score": 0.671, "success_rate": 91.67, "ticker": "VRTX", "timing_score": 0.506, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-08T11:20:05.268753-05:00 early_entry_1120 early_entry_shadow                                                                                                                                                                                                                                                       {"contract_symbol": "VRTX270115C00540000", "current_drop_pct": 0.62, "early_entry_score": 0.793, "early_reclaim_pct": 74.2, "entry_ask": 27.0, "entry_bid": 21.6, "entry_mode": "early", "entry_option_price": 24.3, "hypothetical_budget": 23689.65, "hypothetical_contracts": 9, "matched_signals": 39, "option_liquidity_status": "low_volume,wide_spread", "option_open_interest": 513.0, "option_spread_pct": 22.22, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.737, "shadow_only": true, "success_rate": 92.31, "ticker": "VRTX", "timing_score": 0.494, "top_candidates": [{"current_drop_pct": 0.62, "early_entry_score": 0.793, "early_reclaim_pct": 74.2, "matched_signals": 39, "recovery_stability_score": 0.737, "success_rate": 92.31, "ticker": "VRTX", "timing_score": 0.494, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-08T11:15:06.249282-05:00 early_entry_1115 early_entry_shadow                                                                                                                                                                                                                                                      {"contract_symbol": "VRTX270115C00540000", "current_drop_pct": 0.69, "early_entry_score": 0.748, "early_reclaim_pct": 71.0, "entry_ask": 26.2, "entry_bid": 20.4, "entry_mode": "early", "entry_option_price": 23.3, "hypothetical_budget": 23689.65, "hypothetical_contracts": 10, "matched_signals": 36, "option_liquidity_status": "low_volume,wide_spread", "option_open_interest": 513.0, "option_spread_pct": 24.89, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.758, "shadow_only": true, "success_rate": 91.67, "ticker": "VRTX", "timing_score": 0.508, "top_candidates": [{"current_drop_pct": 0.69, "early_entry_score": 0.748, "early_reclaim_pct": 71.0, "matched_signals": 36, "recovery_stability_score": 0.758, "success_rate": 91.67, "ticker": "VRTX", "timing_score": 0.508, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261208144005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261208144005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261208144005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261208144005)

</details>
