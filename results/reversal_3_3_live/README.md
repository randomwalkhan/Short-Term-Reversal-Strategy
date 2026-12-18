# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-18 10:45:05 EST`
Last processed slot: `early_entry_1045`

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

## Today's Closed Trades (2026-12-18)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  MCHP           81.25               32            0.75              0.34         63.46                86.75         0.690          pass              0.462             71.1                           0.785                0.99              0.118                  ok            True                  False
  NXPI           92.31               39            0.56              1.08        272.30                79.09         0.650          pass              0.794             69.0                           0.726                1.38              0.073                  ok            True                   True
  QCOM           82.35               34            0.80              0.94        167.61                76.04         0.635          pass              0.479             64.4                           0.774                2.90              0.211                  ok            True                  False
  SOXL           62.07               29            5.38              1.70         44.37               286.31         0.924          pass              0.365             48.7                           0.786               11.71              1.542                  ok           False                  False
  NVDA           64.86               37            0.78              0.75        137.45               134.01         0.799          pass              0.461             67.1                           0.724               -1.52             -0.235                  ok           False                  False
  MPWR           68.97               29            2.14             23.08       1530.08               117.65         0.713          pass              0.335             45.6                           0.649               12.48              1.192                  ok           False                  False
  KLAC           74.29               35            0.73              0.78        150.97                96.62         0.698          pass              0.468             77.1                           0.887                3.12              0.291                  ok           False                  False
  MRVL           74.29               35            1.97              2.43        175.64               110.35         0.652          pass              0.387             51.8                           0.742               14.02              1.451                  ok           False                  False
  AVGO           75.68               37            0.10              0.27        388.93                78.61         0.651          pass              0.530             95.0                           0.837               22.54              2.395                  ok           False                  False
  AMAT           69.57               23            3.08              7.04        323.55                98.03         0.630          pass              0.258             36.0                           0.583               -1.58             -0.219                  ok           False                  False
  LRCX           69.23               26            3.15              4.40        197.77                99.21         0.608          pass              0.286             39.5                           0.604               -1.59             -0.183                  ok           False                  False
   STX           70.83               24            4.23             18.67        622.78               113.39         0.608          pass              0.250             32.1                           0.465               11.23              1.474                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 detail
2026-12-18T10:45:05.701065-05:00 early_entry_1045 early_entry_shadow                                                                                                                                                                                                                                                                {"current_drop_pct": 0.56, "early_entry_score": 0.794, "early_reclaim_pct": 69.0, "entry_mode": "early", "error": "NXPI: no call expiries found in the 21-40 trading-day window.", "matched_signals": 39, "reason": "shadow_option_unavailable", "recovery_stability_score": 0.726, "shadow_only": true, "success_rate": 92.31, "ticker": "NXPI", "timing_score": 0.65, "top_candidates": [{"current_drop_pct": 0.56, "early_entry_score": 0.794, "early_reclaim_pct": 69.0, "matched_signals": 39, "recovery_stability_score": 0.726, "success_rate": 92.31, "ticker": "NXPI", "timing_score": 0.65, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-18T10:40:06.464670-05:00 early_entry_1040 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T10:35:05.713337-05:00 early_entry_1035 early_entry_shadow {"contract_symbol": "TXN270122C00290000", "current_drop_pct": 0.64, "early_entry_score": 0.756, "early_reclaim_pct": 71.8, "entry_ask": 15.7, "entry_bid": 13.35, "entry_mode": "early", "entry_option_price": 14.525, "hypothetical_budget": 36575.58, "hypothetical_contracts": 25, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 0.0, "option_spread_pct": 16.18, "option_volume": 12.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.781, "shadow_only": true, "success_rate": 91.43, "ticker": "TXN", "timing_score": 0.692, "top_candidates": [{"current_drop_pct": 0.64, "early_entry_score": 0.756, "early_reclaim_pct": 71.8, "matched_signals": 35, "recovery_stability_score": 0.781, "success_rate": 91.43, "ticker": "TXN", "timing_score": 0.692, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-18T10:30:06.576973-05:00 early_entry_1030 early_entry_shadow {"contract_symbol": "TXN270122C00290000", "current_drop_pct": 0.68, "early_entry_score": 0.738, "early_reclaim_pct": 70.2, "entry_ask": 15.55, "entry_bid": 13.15, "entry_mode": "early", "entry_option_price": 14.35, "hypothetical_budget": 36575.58, "hypothetical_contracts": 25, "matched_signals": 34, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 0.0, "option_spread_pct": 16.72, "option_volume": 12.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.767, "shadow_only": true, "success_rate": 91.18, "ticker": "TXN", "timing_score": 0.695, "top_candidates": [{"current_drop_pct": 0.68, "early_entry_score": 0.738, "early_reclaim_pct": 70.2, "matched_signals": 34, "recovery_stability_score": 0.767, "success_rate": 91.18, "ticker": "TXN", "timing_score": 0.695, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-18T10:25:06.109539-05:00 early_entry_1025 early_entry_shadow  {"contract_symbol": "TXN270122C00290000", "current_drop_pct": 0.67, "early_entry_score": 0.752, "early_reclaim_pct": 70.5, "entry_ask": 15.5, "entry_bid": 13.15, "entry_mode": "early", "entry_option_price": 14.325, "hypothetical_budget": 36575.58, "hypothetical_contracts": 25, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 0.0, "option_spread_pct": 16.4, "option_volume": 12.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.704, "shadow_only": true, "success_rate": 91.43, "ticker": "TXN", "timing_score": 0.691, "top_candidates": [{"current_drop_pct": 0.67, "early_entry_score": 0.752, "early_reclaim_pct": 70.5, "matched_signals": 35, "recovery_stability_score": 0.704, "success_rate": 91.43, "ticker": "TXN", "timing_score": 0.691, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-18T10:20:05.484194-05:00 early_entry_1020 early_entry_shadow    {"contract_symbol": "TXN270122C00290000", "current_drop_pct": 0.83, "early_entry_score": 0.691, "early_reclaim_pct": 63.6, "entry_ask": 15.5, "entry_bid": 13.15, "entry_mode": "early", "entry_option_price": 14.325, "hypothetical_budget": 36575.58, "hypothetical_contracts": 25, "matched_signals": 32, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 0.0, "option_spread_pct": 16.4, "option_volume": 12.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.58, "shadow_only": true, "success_rate": 90.62, "ticker": "TXN", "timing_score": 0.698, "top_candidates": [{"current_drop_pct": 0.83, "early_entry_score": 0.691, "early_reclaim_pct": 63.6, "matched_signals": 32, "recovery_stability_score": 0.58, "success_rate": 90.62, "ticker": "TXN", "timing_score": 0.698, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-18T10:15:05.758311-05:00 early_entry_1015 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T10:10:05.624143-05:00 early_entry_1010 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T10:05:06.365287-05:00 early_entry_1005 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T10:00:05.751629-05:00 early_entry_1000 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261218104505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261218104505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261218104505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261218104505)

</details>
