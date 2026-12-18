# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-18 11:30:05 EST`
Last processed slot: `manage_1130`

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
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
  DRAM           80.00               10            6.80              2.11         43.49               117.38         0.558          pass              0.124             22.8                           0.636               -2.01              0.266                                 ok            True                  False
  SOXL           64.52               31            4.33              1.37         44.51               286.31         0.938          pass              0.410             58.7                           0.723               12.96              1.592                                 ok           False                  False
  NVDA           65.85               41            0.05              0.05        137.75               134.01         0.812          pass              0.575             98.0                           0.827               -0.80             -0.202                                 ok           False                  False
  MPWR           70.00               30            1.77             19.03       1531.81               117.65         0.727          pass              0.371             55.1                           0.547               12.92              1.210                                 ok           False                  False
  KLAC           72.22               36            0.49              0.51        151.08                96.62         0.703          pass              0.498             84.9                           0.763                3.37              0.302                                 ok           False                  False
  NXPI           90.70               43            0.14              0.27        272.65                79.09         0.648          pass              0.827             92.4                           0.765                1.81              0.093                                 ok           False                  False
  MRVL           73.53               34            2.14              2.65        175.55               110.35         0.647          pass              0.367             47.5                           0.497               13.82              1.443                                 ok           False                  False
  QCOM           86.36               44            0.03              0.03        168.00                76.04         0.623          pass              0.728             98.7                           0.866                3.70              0.246                                 ok           False                  False
  MSTR           66.67               33            2.33              0.96         58.39               112.33         0.616          pass              0.410             65.1                           0.599              -10.82             -1.850 downtrend_blocked_slope_and_streak           False                  False
  AMAT           62.96               27            2.76              6.31        323.87                98.03         0.614          pass              0.303             42.7                           0.557               -1.26             -0.204                                 ok           False                  False
  LRCX           70.83               24            3.47              4.84        197.57                99.21         0.605          pass              0.254             33.3                           0.406               -1.92             -0.198                                 ok           False                  False
  INTC           64.71               34            2.14              0.88         58.21               100.12         0.598          pass              0.385             55.0                           0.710               -2.01             -0.222                                 ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    detail
2026-12-18T11:30:05.550866-05:00 early_entry_1130 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:25:05.609678-05:00 early_entry_1125 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:20:06.836337-05:00 early_entry_1120 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:15:06.018691-05:00 early_entry_1115 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:10:05.855631-05:00 early_entry_1110 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:05:04.725856-05:00 early_entry_1105 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:00:06.606555-05:00 early_entry_1100 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T10:55:06.222424-05:00 early_entry_1055 early_entry_shadow {"current_drop_pct": 0.63, "early_entry_score": 0.771, "early_reclaim_pct": 65.5, "entry_mode": "early", "error": "NXPI: no call expiries found in the 21-40 trading-day window.", "matched_signals": 38, "reason": "shadow_option_unavailable", "recovery_stability_score": 0.764, "shadow_only": true, "success_rate": 92.11, "ticker": "NXPI", "timing_score": 0.652, "top_candidates": [{"current_drop_pct": 0.63, "early_entry_score": 0.771, "early_reclaim_pct": 65.5, "matched_signals": 38, "recovery_stability_score": 0.764, "success_rate": 92.11, "ticker": "NXPI", "timing_score": 0.652, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-18T10:50:05.552955-05:00 early_entry_1050 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T10:45:05.701065-05:00 early_entry_1045 early_entry_shadow   {"current_drop_pct": 0.56, "early_entry_score": 0.794, "early_reclaim_pct": 69.0, "entry_mode": "early", "error": "NXPI: no call expiries found in the 21-40 trading-day window.", "matched_signals": 39, "reason": "shadow_option_unavailable", "recovery_stability_score": 0.726, "shadow_only": true, "success_rate": 92.31, "ticker": "NXPI", "timing_score": 0.65, "top_candidates": [{"current_drop_pct": 0.56, "early_entry_score": 0.794, "early_reclaim_pct": 69.0, "matched_signals": 39, "recovery_stability_score": 0.726, "success_rate": 92.31, "ticker": "NXPI", "timing_score": 0.65, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261218113005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261218113005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261218113005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261218113005)

</details>
