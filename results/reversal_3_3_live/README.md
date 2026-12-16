# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-16 12:50:06 EST`
Last processed slot: `manage_1300`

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
  CHTR           94.59               37            0.89              1.08        173.01                66.50         0.575          pass              0.795             56.0                           0.481               12.89              1.615                                 ok            True                  False
  SHOP           81.48               27            1.60              1.89        167.71                70.33         0.575          pass              0.295             28.3                           0.288               16.32              1.880                                 ok            True                  False
 CMCSA           91.67               12            1.90              0.34         25.64                38.99         0.547          pass              0.505             42.0                           0.540                0.04              0.358                                 ok            True                  False
  INSM           85.37               41            0.08              0.09        170.16                82.18         0.726          pass              0.513             32.5                           0.270               -0.31             -0.028                                 ok           False                  False
   KHC           92.86               14            0.51              0.08         23.60                34.31         0.606          pass              0.654             74.7                           0.616               -6.48             -0.732 downtrend_blocked_slope_and_streak           False                  False
   PEP           90.00               10            0.93              0.89        136.98                22.90         0.575          pass              0.493             56.4                           0.547               -2.71             -0.199           downtrend_blocked_streak           False                  False
   TRI           95.65               23            0.76              0.53         99.51                44.03         0.561          pass              0.768             75.2                           0.775               -9.97             -1.031 downtrend_blocked_slope_and_streak           False                  False
  TTWO          100.00               13            2.98              4.33        205.82                62.85         0.551          pass              0.592             39.0                           0.611              -16.15             -1.479            downtrend_blocked_slope           False                  False
   MAR          100.00               18            0.94              2.61        396.89                22.22         0.526          pass              0.635             43.0                           0.280               -7.70             -0.741 downtrend_blocked_slope_and_streak           False                  False
  SBUX           91.30               23            0.80              0.57        102.65                27.29         0.518          pass              0.634             64.6                           0.618               -7.21             -0.837 downtrend_blocked_slope_and_streak           False                  False
   HON           91.30               23            1.24              1.88        216.47                32.21         0.508          pass              0.550             37.1                           0.584               -9.18             -0.899            downtrend_blocked_slope           False                  False
  AMZN           83.33               30            0.70              1.23        250.34                38.11         0.506          pass              0.474             66.9                           0.777               -5.09             -0.418            downtrend_blocked_slope           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                detail
2026-12-16T12:00:05.898691-05:00 early_entry_1200 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T11:55:05.092567-05:00 early_entry_1155 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T11:50:06.823376-05:00 early_entry_1150 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T11:45:06.092713-05:00 early_entry_1145 early_entry_shadow {"contract_symbol": "CHTR270129C00170000", "current_drop_pct": 0.69, "early_entry_score": 0.844, "early_reclaim_pct": 65.7, "entry_ask": 20.0, "entry_bid": 14.2, "entry_mode": "early", "entry_option_price": 17.1, "hypothetical_budget": 36575.58, "hypothetical_contracts": 21, "matched_signals": 39, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 1.0, "option_spread_pct": 33.92, "option_volume": 7.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.676, "shadow_only": true, "success_rate": 94.87, "ticker": "CHTR", "timing_score": 0.574, "top_candidates": [{"current_drop_pct": 0.69, "early_entry_score": 0.844, "early_reclaim_pct": 65.7, "matched_signals": 39, "recovery_stability_score": 0.676, "success_rate": 94.87, "ticker": "CHTR", "timing_score": 0.574, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-16T11:40:05.865276-05:00 early_entry_1140 early_entry_shadow         {"contract_symbol": "CHTR270122C00170000", "current_drop_pct": 0.71, "early_entry_score": 0.831, "early_reclaim_pct": 64.6, "entry_ask": 15.6, "entry_bid": 10.9, "entry_mode": "early", "entry_option_price": 13.25, "hypothetical_budget": 36575.58, "hypothetical_contracts": 27, "matched_signals": 38, "option_liquidity_status": "low_open_interest,wide_spread", "option_open_interest": 23.0, "option_spread_pct": 35.47, "option_volume": 20.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.661, "shadow_only": true, "success_rate": 94.74, "ticker": "CHTR", "timing_score": 0.579, "top_candidates": [{"current_drop_pct": 0.71, "early_entry_score": 0.831, "early_reclaim_pct": 64.6, "matched_signals": 38, "recovery_stability_score": 0.661, "success_rate": 94.74, "ticker": "CHTR", "timing_score": 0.579, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-16T11:35:06.009495-05:00 early_entry_1135 early_entry_shadow           {"contract_symbol": "CHTR270122C00170000", "current_drop_pct": 0.59, "early_entry_score": 0.869, "early_reclaim_pct": 70.6, "entry_ask": 15.6, "entry_bid": 10.9, "entry_mode": "early", "entry_option_price": 13.25, "hypothetical_budget": 36575.58, "hypothetical_contracts": 27, "matched_signals": 40, "option_liquidity_status": "low_open_interest,wide_spread", "option_open_interest": 23.0, "option_spread_pct": 35.47, "option_volume": 20.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.655, "shadow_only": true, "success_rate": 95.0, "ticker": "CHTR", "timing_score": 0.573, "top_candidates": [{"current_drop_pct": 0.59, "early_entry_score": 0.869, "early_reclaim_pct": 70.6, "matched_signals": 40, "recovery_stability_score": 0.655, "success_rate": 95.0, "ticker": "CHTR", "timing_score": 0.573, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-16T11:30:05.751236-05:00 early_entry_1130 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T11:25:05.655769-05:00 early_entry_1125 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T11:20:06.977553-05:00 early_entry_1120 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T11:15:06.025396-05:00 early_entry_1115 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261216125006)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261216125006)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261216125006)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261216125006)

</details>
