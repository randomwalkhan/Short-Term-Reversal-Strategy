# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-18 11:10:05 EST`
Last processed slot: `manage_1100`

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
  MCHP           82.35               34            0.58              0.26         63.49                86.75         0.689          pass              0.525             77.7                           0.792                1.17              0.126                  ok            True                  False
  DRAM           80.00               10            7.15              2.22         43.45               117.38         0.538          pass              0.110             18.8                           0.538               -2.38              0.249                  ok            True                  False
  SOXL           64.52               31            4.78              1.51         44.45               286.31         0.931          pass              0.396             54.4                           0.777               12.42              1.571                  ok           False                  False
  NVDA           65.00               40            0.21              0.20        137.68               134.01         0.809          pass              0.554             91.1                           0.841               -0.96             -0.209                  ok           False                  False
  MPWR           70.97               31            1.44             15.47       1533.34               117.65         0.739          pass              0.404             63.5                           0.810               13.30              1.225                  ok           False                  False
  KLAC           74.29               35            0.68              0.72        150.99                96.62         0.701          pass              0.473             78.7                           0.772                3.17              0.293                  ok           False                  False
  NXPI           92.50               40            0.36              0.68        272.47                79.09         0.656          pass              0.840             80.5                           0.808                1.59              0.083                  ok           False                  False
  AVGO           75.68               37            0.11              0.29        388.92                78.61         0.650          pass              0.529             94.6                           0.775               22.53              2.394                  ok           False                  False
  MRVL           73.53               34            2.15              2.65        175.55               110.35         0.647          pass              0.367             47.5                           0.495               13.81              1.443                  ok           False                  False
  AMAT           64.00               25            2.80              6.40        323.83                98.03         0.626          pass              0.288             41.8                           0.562               -1.30             -0.206                  ok           False                  False
  QCOM           85.00               40            0.43              0.50        167.80                76.04         0.623          pass              0.639             81.0                           0.819                3.29              0.228                  ok           False                  False
  LRCX           70.83               24            3.48              4.87        197.56                99.21         0.604          pass              0.253             33.0                           0.427               -1.94             -0.199                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 detail
2026-12-18T11:10:05.855631-05:00 early_entry_1110 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:05:04.725856-05:00 early_entry_1105 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:00:06.606555-05:00 early_entry_1100 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T10:55:06.222424-05:00 early_entry_1055 early_entry_shadow                                                                                                                                                                                                                                                              {"current_drop_pct": 0.63, "early_entry_score": 0.771, "early_reclaim_pct": 65.5, "entry_mode": "early", "error": "NXPI: no call expiries found in the 21-40 trading-day window.", "matched_signals": 38, "reason": "shadow_option_unavailable", "recovery_stability_score": 0.764, "shadow_only": true, "success_rate": 92.11, "ticker": "NXPI", "timing_score": 0.652, "top_candidates": [{"current_drop_pct": 0.63, "early_entry_score": 0.771, "early_reclaim_pct": 65.5, "matched_signals": 38, "recovery_stability_score": 0.764, "success_rate": 92.11, "ticker": "NXPI", "timing_score": 0.652, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-18T10:50:05.552955-05:00 early_entry_1050 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T10:45:05.701065-05:00 early_entry_1045 early_entry_shadow                                                                                                                                                                                                                                                                {"current_drop_pct": 0.56, "early_entry_score": 0.794, "early_reclaim_pct": 69.0, "entry_mode": "early", "error": "NXPI: no call expiries found in the 21-40 trading-day window.", "matched_signals": 39, "reason": "shadow_option_unavailable", "recovery_stability_score": 0.726, "shadow_only": true, "success_rate": 92.31, "ticker": "NXPI", "timing_score": 0.65, "top_candidates": [{"current_drop_pct": 0.56, "early_entry_score": 0.794, "early_reclaim_pct": 69.0, "matched_signals": 39, "recovery_stability_score": 0.726, "success_rate": 92.31, "ticker": "NXPI", "timing_score": 0.65, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-18T10:40:06.464670-05:00 early_entry_1040 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T10:35:05.713337-05:00 early_entry_1035 early_entry_shadow {"contract_symbol": "TXN270122C00290000", "current_drop_pct": 0.64, "early_entry_score": 0.756, "early_reclaim_pct": 71.8, "entry_ask": 15.7, "entry_bid": 13.35, "entry_mode": "early", "entry_option_price": 14.525, "hypothetical_budget": 36575.58, "hypothetical_contracts": 25, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 0.0, "option_spread_pct": 16.18, "option_volume": 12.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.781, "shadow_only": true, "success_rate": 91.43, "ticker": "TXN", "timing_score": 0.692, "top_candidates": [{"current_drop_pct": 0.64, "early_entry_score": 0.756, "early_reclaim_pct": 71.8, "matched_signals": 35, "recovery_stability_score": 0.781, "success_rate": 91.43, "ticker": "TXN", "timing_score": 0.692, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-18T10:30:06.576973-05:00 early_entry_1030 early_entry_shadow {"contract_symbol": "TXN270122C00290000", "current_drop_pct": 0.68, "early_entry_score": 0.738, "early_reclaim_pct": 70.2, "entry_ask": 15.55, "entry_bid": 13.15, "entry_mode": "early", "entry_option_price": 14.35, "hypothetical_budget": 36575.58, "hypothetical_contracts": 25, "matched_signals": 34, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 0.0, "option_spread_pct": 16.72, "option_volume": 12.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.767, "shadow_only": true, "success_rate": 91.18, "ticker": "TXN", "timing_score": 0.695, "top_candidates": [{"current_drop_pct": 0.68, "early_entry_score": 0.738, "early_reclaim_pct": 70.2, "matched_signals": 34, "recovery_stability_score": 0.767, "success_rate": 91.18, "ticker": "TXN", "timing_score": 0.695, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-18T10:25:06.109539-05:00 early_entry_1025 early_entry_shadow  {"contract_symbol": "TXN270122C00290000", "current_drop_pct": 0.67, "early_entry_score": 0.752, "early_reclaim_pct": 70.5, "entry_ask": 15.5, "entry_bid": 13.15, "entry_mode": "early", "entry_option_price": 14.325, "hypothetical_budget": 36575.58, "hypothetical_contracts": 25, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 0.0, "option_spread_pct": 16.4, "option_volume": 12.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.704, "shadow_only": true, "success_rate": 91.43, "ticker": "TXN", "timing_score": 0.691, "top_candidates": [{"current_drop_pct": 0.67, "early_entry_score": 0.752, "early_reclaim_pct": 70.5, "matched_signals": 35, "recovery_stability_score": 0.704, "success_rate": 91.43, "ticker": "TXN", "timing_score": 0.691, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261218111005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261218111005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261218111005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261218111005)

</details>
