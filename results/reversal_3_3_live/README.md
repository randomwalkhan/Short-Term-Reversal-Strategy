# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-04 13:20:04 EST`
Last processed slot: `manage_1330`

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

- Cash: `$99,604.30`
- Equity: `$99,604.30`
- Realized PnL: `$89,604.30`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-04)

```text
ticker asset_type execution_mode          instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct                  exit_reason
  AMGN     option         option AMGN270115C00480000     23          2026-12-03         2026-12-04        19.25      23.625 10062.5   22.727273 take_profit_day1_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
   ADI           80.00               15            2.56              6.56        363.08               108.26         0.722          pass              0.242             45.4                           0.561               -5.54              0.091                  ok            True                  False
   TXN           81.82               11            2.81              5.80        292.14                88.12         0.652          pass              0.236             38.6                           0.531                0.21              0.639                  ok            True                  False
  QCOM           82.35               17            2.32              2.74        167.85                73.82         0.582          pass              0.318             50.1                           0.496                2.48              0.660                  ok            True                  False
  PANW           84.21               38            0.70              2.27        460.94                86.68         0.573          pass              0.596             80.0                           0.455               26.80              2.857                  ok            True                  False
  ABNB           92.31               39            0.53              0.67        181.89                54.05         0.556          pass              0.783             68.5                           0.383                4.88              0.762                  ok            True                  False
  MPWR           80.00               10            6.83             69.68       1428.23               126.00         0.546          pass              0.138             27.9                           0.533                4.84              1.595                  ok            True                  False
  TTWO           92.11               38            0.58              0.93        228.80                60.41         0.544          pass              0.697             44.4                           0.209                9.21              1.295                  ok            True                  False
  NXPI           83.33               12            3.74              7.52        283.60                72.35         0.512          pass              0.242             29.7                           0.476                9.66              1.494                  ok            True                  False
   HON           93.55               31            0.58              0.96        236.91                36.92         0.511          pass              0.627             24.7                           0.256                8.31              1.017                  ok            True                  False
  ODFL           94.12               17            1.62              2.11        184.53                37.34         0.510          pass              0.512             12.8                           0.159                5.11              0.935                  ok            True                  False
   BKR           80.77               26            1.16              0.40         49.24                43.55         0.503          pass              0.318             47.0                           0.541                4.64              0.910                  ok            True                  False
    MU           57.14               21            4.60             24.50        750.60               140.27         0.608          pass              0.245             36.9                           0.539                5.16              1.570                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    detail
2026-12-04T12:00:06.182518-05:00 early_entry_1200 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T11:55:06.970204-05:00 early_entry_1155 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T11:50:04.123928-05:00 early_entry_1150 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T11:45:06.089632-05:00 early_entry_1145 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T11:40:05.874547-05:00 early_entry_1140 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T11:35:06.364038-05:00 early_entry_1135 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T11:30:06.079092-05:00 early_entry_1130 early_entry_shadow {"contract_symbol": "ODFL270115C00185000", "current_drop_pct": 0.64, "early_entry_score": 0.757, "early_reclaim_pct": 65.5, "entry_ask": 8.9, "entry_bid": 7.6, "entry_mode": "early", "entry_option_price": 8.25, "hypothetical_budget": 49802.15, "hypothetical_contracts": 60, "matched_signals": 32, "option_liquidity_status": "wide_spread", "option_open_interest": 455.0, "option_spread_pct": 15.76, "option_volume": 21.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.608, "shadow_only": true, "success_rate": 93.75, "ticker": "ODFL", "timing_score": 0.472, "top_candidates": [{"current_drop_pct": 0.64, "early_entry_score": 0.757, "early_reclaim_pct": 65.5, "matched_signals": 32, "recovery_stability_score": 0.608, "success_rate": 93.75, "ticker": "ODFL", "timing_score": 0.472, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-04T11:25:06.453705-05:00 early_entry_1125 early_entry_shadow   {"contract_symbol": "ODFL270115C00185000", "current_drop_pct": 0.68, "early_entry_score": 0.751, "early_reclaim_pct": 63.5, "entry_ask": 8.9, "entry_bid": 7.6, "entry_mode": "early", "entry_option_price": 8.25, "hypothetical_budget": 49802.15, "hypothetical_contracts": 60, "matched_signals": 32, "option_liquidity_status": "wide_spread", "option_open_interest": 455.0, "option_spread_pct": 15.76, "option_volume": 21.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.587, "shadow_only": true, "success_rate": 93.75, "ticker": "ODFL", "timing_score": 0.47, "top_candidates": [{"current_drop_pct": 0.68, "early_entry_score": 0.751, "early_reclaim_pct": 63.5, "matched_signals": 32, "recovery_stability_score": 0.587, "success_rate": 93.75, "ticker": "ODFL", "timing_score": 0.47, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-04T11:20:06.273078-05:00 early_entry_1120 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T11:15:04.055986-05:00 early_entry_1115 early_entry_shadow    {"contract_symbol": "ODFL270115C00185000", "current_drop_pct": 0.65, "early_entry_score": 0.756, "early_reclaim_pct": 65.1, "entry_ask": 9.5, "entry_bid": 7.0, "entry_mode": "early", "entry_option_price": 8.25, "hypothetical_budget": 49802.15, "hypothetical_contracts": 60, "matched_signals": 32, "option_liquidity_status": "wide_spread", "option_open_interest": 455.0, "option_spread_pct": 30.3, "option_volume": 21.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.67, "shadow_only": true, "success_rate": 93.75, "ticker": "ODFL", "timing_score": 0.471, "top_candidates": [{"current_drop_pct": 0.65, "early_entry_score": 0.756, "early_reclaim_pct": 65.1, "matched_signals": 32, "recovery_stability_score": 0.67, "success_rate": 93.75, "ticker": "ODFL", "timing_score": 0.471, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261204132004)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261204132004)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261204132004)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261204132004)

</details>
