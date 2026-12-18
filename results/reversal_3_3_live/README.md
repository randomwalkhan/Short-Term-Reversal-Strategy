# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-18 11:15:06 EST`
Last processed slot: `early_entry_1115`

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
  DRAM           80.00               10            6.88              2.14         43.48               117.38         0.554          pass              0.121             21.9                           0.635               -2.10              0.263                  ok            True                  False
  SOXL           64.52               31            4.50              1.42         44.49               286.31         0.935          pass              0.405             57.0                           0.764               12.75              1.584                  ok           False                  False
  NVDA           65.00               40            0.29              0.28        137.65               134.01         0.806          pass              0.544             87.8                           0.840               -1.04             -0.213                  ok           False                  False
  MPWR           68.75               32            1.40             15.08       1533.51               117.65         0.733          pass              0.413             64.5                           0.775               13.34              1.227                  ok           False                  False
  KLAC           72.22               36            0.50              0.53        151.07                96.62         0.702          pass              0.497             84.3                           0.784                3.36              0.301                  ok           False                  False
  MCHP           85.00               40            0.19              0.08         63.56                86.75         0.680          pass              0.680             92.8                           0.850                1.57              0.144                  ok           False                  False
  NXPI           90.70               43            0.13              0.25        272.65                79.09         0.649          pass              0.828             92.8                           0.849                1.82              0.093                  ok           False                  False
  MRVL           73.53               34            2.16              2.67        175.54               110.35         0.647          pass              0.366             47.2                           0.460               13.80              1.442                  ok           False                  False
  AMAT           65.38               26            2.77              6.32        323.86                98.03         0.623          pass              0.297             42.5                           0.612               -1.26             -0.204                  ok           False                  False
  QCOM           85.71               42            0.29              0.34        167.87                76.04         0.620          pass              0.676             87.2                           0.838                3.43              0.234                  ok           False                  False
  LRCX           70.83               24            3.41              4.76        197.61                99.21         0.608          pass              0.258             34.5                           0.425               -1.86             -0.195                  ok           False                  False
  INTC           64.71               34            2.11              0.87         58.22               100.12         0.599          pass              0.387             55.6                           0.758               -1.98             -0.221                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 detail
2026-12-18T11:15:06.018691-05:00 early_entry_1115 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:10:05.855631-05:00 early_entry_1110 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:05:04.725856-05:00 early_entry_1105 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:00:06.606555-05:00 early_entry_1100 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T10:55:06.222424-05:00 early_entry_1055 early_entry_shadow                                                                                                                                                                                                                                                              {"current_drop_pct": 0.63, "early_entry_score": 0.771, "early_reclaim_pct": 65.5, "entry_mode": "early", "error": "NXPI: no call expiries found in the 21-40 trading-day window.", "matched_signals": 38, "reason": "shadow_option_unavailable", "recovery_stability_score": 0.764, "shadow_only": true, "success_rate": 92.11, "ticker": "NXPI", "timing_score": 0.652, "top_candidates": [{"current_drop_pct": 0.63, "early_entry_score": 0.771, "early_reclaim_pct": 65.5, "matched_signals": 38, "recovery_stability_score": 0.764, "success_rate": 92.11, "ticker": "NXPI", "timing_score": 0.652, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-18T10:50:05.552955-05:00 early_entry_1050 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T10:45:05.701065-05:00 early_entry_1045 early_entry_shadow                                                                                                                                                                                                                                                                {"current_drop_pct": 0.56, "early_entry_score": 0.794, "early_reclaim_pct": 69.0, "entry_mode": "early", "error": "NXPI: no call expiries found in the 21-40 trading-day window.", "matched_signals": 39, "reason": "shadow_option_unavailable", "recovery_stability_score": 0.726, "shadow_only": true, "success_rate": 92.31, "ticker": "NXPI", "timing_score": 0.65, "top_candidates": [{"current_drop_pct": 0.56, "early_entry_score": 0.794, "early_reclaim_pct": 69.0, "matched_signals": 39, "recovery_stability_score": 0.726, "success_rate": 92.31, "ticker": "NXPI", "timing_score": 0.65, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-18T10:40:06.464670-05:00 early_entry_1040 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T10:35:05.713337-05:00 early_entry_1035 early_entry_shadow {"contract_symbol": "TXN270122C00290000", "current_drop_pct": 0.64, "early_entry_score": 0.756, "early_reclaim_pct": 71.8, "entry_ask": 15.7, "entry_bid": 13.35, "entry_mode": "early", "entry_option_price": 14.525, "hypothetical_budget": 36575.58, "hypothetical_contracts": 25, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 0.0, "option_spread_pct": 16.18, "option_volume": 12.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.781, "shadow_only": true, "success_rate": 91.43, "ticker": "TXN", "timing_score": 0.692, "top_candidates": [{"current_drop_pct": 0.64, "early_entry_score": 0.756, "early_reclaim_pct": 71.8, "matched_signals": 35, "recovery_stability_score": 0.781, "success_rate": 91.43, "ticker": "TXN", "timing_score": 0.692, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-18T10:30:06.576973-05:00 early_entry_1030 early_entry_shadow {"contract_symbol": "TXN270122C00290000", "current_drop_pct": 0.68, "early_entry_score": 0.738, "early_reclaim_pct": 70.2, "entry_ask": 15.55, "entry_bid": 13.15, "entry_mode": "early", "entry_option_price": 14.35, "hypothetical_budget": 36575.58, "hypothetical_contracts": 25, "matched_signals": 34, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 0.0, "option_spread_pct": 16.72, "option_volume": 12.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.767, "shadow_only": true, "success_rate": 91.18, "ticker": "TXN", "timing_score": 0.695, "top_candidates": [{"current_drop_pct": 0.68, "early_entry_score": 0.738, "early_reclaim_pct": 70.2, "matched_signals": 34, "recovery_stability_score": 0.767, "success_rate": 91.18, "ticker": "TXN", "timing_score": 0.695, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261218111506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261218111506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261218111506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261218111506)

</details>
