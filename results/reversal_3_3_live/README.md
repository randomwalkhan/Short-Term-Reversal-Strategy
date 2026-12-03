# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-03 10:40:05 EST`
Last processed slot: `manage_1030`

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

- Cash: `$89,541.80`
- Equity: `$89,541.80`
- Realized PnL: `$79,541.80`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-03)

```text
ticker asset_type execution_mode         instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct           exit_reason
   APP     option         option APP270115C00420000     12          2026-12-02         2026-12-03         36.7       33.03 -4404.0       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  UPRO           83.33               30            1.23              1.10        127.18                95.64         0.714          pass              0.500             68.9                           0.665                0.54              0.942                  ok            True                  False
  ABNB           86.96               23            1.56              2.01        183.46                56.95         0.593          pass              0.463             43.8                           0.469                0.69              0.557                  ok            True                  False
  PYPL          100.00               11            2.14              0.89         58.61                36.83         0.551          pass              0.540             26.0                           0.374               -0.29              0.631                  ok            True                  False
   CSX           96.15               26            0.63              0.23         52.48                28.22         0.541          pass              0.706             48.4                           0.615                2.07              0.532                  ok            True                  False
  ODFL           86.67               15            1.81              2.34        183.07                37.39         0.532          pass              0.410             48.5                           0.596                3.37              0.679                  ok            True                  False
  GOOG           81.25               32            0.57              1.15        288.00                44.75         0.530          pass              0.454             73.8                           0.683                2.74              0.732                  ok            True                  False
  AMZN           83.33               18            1.85              3.40        261.01                45.41         0.529          pass              0.295             33.4                           0.567               -3.78              0.094                  ok            True                  False
   KHC           94.44               18            1.76              0.31         25.42                34.42         0.516          pass              0.530             13.5                           0.248               -1.34              0.017                  ok            True                  False
  VRTX           92.86               28            1.11              4.19        538.08                40.09         0.513          pass              0.659             48.4                           0.389               -0.48              0.015                  ok            True                  False
  TMUS           81.25               16            1.13              1.37        173.03                24.60         0.513          pass              0.337             71.0                           0.771                5.40              0.664                  ok            True                  False
  NVDA           68.42               19            2.22              2.36        150.71               127.91         0.806          pass              0.288             49.1                           0.452               -1.57              0.506                  ok           False                  False
  AVGO           75.00               36            0.34              0.81        340.01                86.86         0.690          pass              0.496             84.5                           0.478               -4.19              0.150                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      detail
2026-12-03T10:40:05.954537-05:00 early_entry_1040 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-03T10:35:05.605152-05:00 early_entry_1035 early_entry_shadow                                                                                                                                                                                                                                       {"contract_symbol": "REGN270115C00990000", "current_drop_pct": 0.54, "early_entry_score": 0.798, "early_reclaim_pct": 60.0, "entry_ask": 53.0, "entry_bid": 46.4, "entry_mode": "early", "entry_option_price": 49.7, "hypothetical_budget": 44770.9, "hypothetical_contracts": 9, "matched_signals": 37, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 6.0, "option_spread_pct": 13.28, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.58, "shadow_only": true, "success_rate": 94.59, "ticker": "REGN", "timing_score": 0.487, "top_candidates": [{"current_drop_pct": 0.54, "early_entry_score": 0.798, "early_reclaim_pct": 60.0, "matched_signals": 37, "recovery_stability_score": 0.58, "success_rate": 94.59, "ticker": "REGN", "timing_score": 0.487, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-03T10:30:04.554641-05:00 early_entry_1030 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-03T10:25:06.132603-05:00 early_entry_1025 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-03T10:20:05.634426-05:00 early_entry_1020 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-03T10:15:05.631293-05:00 early_entry_1015 early_entry_shadow                                                                                                                                                                                                                                                       {"contract_symbol": "HON270115C00230000", "current_drop_pct": 0.68, "early_entry_score": 0.731, "early_reclaim_pct": 62.6, "entry_ask": 13.2, "entry_bid": 11.6, "entry_mode": "early", "entry_option_price": 12.4, "hypothetical_budget": 44770.9, "hypothetical_contracts": 36, "matched_signals": 30, "option_liquidity_status": "low_volume", "option_open_interest": 1316.0, "option_spread_pct": 12.9, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.666, "shadow_only": true, "success_rate": 93.33, "ticker": "HON", "timing_score": 0.537, "top_candidates": [{"current_drop_pct": 0.68, "early_entry_score": 0.731, "early_reclaim_pct": 62.6, "matched_signals": 30, "recovery_stability_score": 0.666, "success_rate": 93.33, "ticker": "HON", "timing_score": 0.537, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-03T10:10:05.937607-05:00 early_entry_1010 early_entry_shadow {"contract_symbol": "GEHC270115C00082500", "current_drop_pct": 0.78, "early_entry_score": 0.76, "early_reclaim_pct": 67.0, "entry_ask": 3.6, "entry_bid": 2.65, "entry_mode": "early", "entry_option_price": 3.125, "hypothetical_budget": 44770.9, "hypothetical_contracts": 143, "matched_signals": 32, "option_liquidity_status": "low_volume,wide_spread", "option_open_interest": 430.0, "option_spread_pct": 30.4, "option_volume": 3.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.789, "shadow_only": true, "success_rate": 93.75, "ticker": "GEHC", "timing_score": 0.458, "top_candidates": [{"current_drop_pct": 0.78, "early_entry_score": 0.76, "early_reclaim_pct": 67.0, "matched_signals": 32, "recovery_stability_score": 0.789, "success_rate": 93.75, "ticker": "GEHC", "timing_score": 0.458, "trend_health_status": "ok"}, {"current_drop_pct": 0.54, "early_entry_score": 0.675, "early_reclaim_pct": 66.7, "matched_signals": 32, "recovery_stability_score": 0.684, "success_rate": 90.62, "ticker": "WMT", "timing_score": 0.451, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-03T10:05:05.609224-05:00 early_entry_1005 early_entry_shadow                                                                                                                                                                                                                                             {"contract_symbol": "HON270115C00240000", "current_drop_pct": 0.51, "early_entry_score": 0.815, "early_reclaim_pct": 71.7, "entry_ask": 7.4, "entry_bid": 6.3, "entry_mode": "early", "entry_option_price": 6.85, "hypothetical_budget": 44770.9, "hypothetical_contracts": 65, "matched_signals": 35, "option_liquidity_status": "low_volume,wide_spread", "option_open_interest": 643.0, "option_spread_pct": 16.06, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.775, "shadow_only": true, "success_rate": 94.29, "ticker": "HON", "timing_score": 0.517, "top_candidates": [{"current_drop_pct": 0.51, "early_entry_score": 0.815, "early_reclaim_pct": 71.7, "matched_signals": 35, "recovery_stability_score": 0.775, "success_rate": 94.29, "ticker": "HON", "timing_score": 0.517, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-03T10:00:04.712726-05:00 early_entry_1000 early_entry_shadow               {"contract_symbol": "HON270115C00230000", "current_drop_pct": 0.55, "early_entry_score": 0.775, "early_reclaim_pct": 69.5, "entry_ask": 12.8, "entry_bid": 11.6, "entry_mode": "early", "entry_option_price": 12.2, "hypothetical_budget": 44770.9, "hypothetical_contracts": 36, "matched_signals": 32, "option_liquidity_status": "low_volume", "option_open_interest": 1316.0, "option_spread_pct": 9.84, "option_volume": 3.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.727, "shadow_only": true, "success_rate": 93.75, "ticker": "HON", "timing_score": 0.533, "top_candidates": [{"current_drop_pct": 0.55, "early_entry_score": 0.775, "early_reclaim_pct": 69.5, "matched_signals": 32, "recovery_stability_score": 0.727, "success_rate": 93.75, "ticker": "HON", "timing_score": 0.533, "trend_health_status": "ok"}, {"current_drop_pct": 0.8, "early_entry_score": 0.697, "early_reclaim_pct": 72.5, "matched_signals": 44, "recovery_stability_score": 0.82, "success_rate": 88.64, "ticker": "DASH", "timing_score": 0.489, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-03T09:50:05.684627-05:00      manage_1000               exit                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"asset_type": "option", "contract_symbol": "APP270115C00420000", "fill_price": 33.03, "pnl": -4404.0, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "APP"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261203104005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261203104005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261203104005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261203104005)

</details>
