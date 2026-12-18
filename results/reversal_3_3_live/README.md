# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-18 11:20:06 EST`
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
  DRAM           80.00               10            7.16              2.23         43.45               117.38         0.538          pass              0.110             18.7                           0.488               -2.39              0.249                                 ok            True                  False
  SOXL           63.33               30            5.01              1.58         44.42               286.31         0.929          pass              0.383             52.2                           0.755               12.15              1.560                                 ok           False                  False
  NVDA           65.00               40            0.31              0.30        137.64               134.01         0.805          pass              0.541             86.9                           0.834               -1.06             -0.214                                 ok           False                  False
  MPWR           70.97               31            1.73             18.66       1531.97               117.65         0.725          pass              0.381             56.0                           0.677               12.96              1.211                                 ok           False                  False
  KLAC           72.22               36            0.59              0.63        151.03                96.62         0.698          pass              0.487             81.5                           0.793                3.26              0.297                                 ok           False                  False
  MCHP           85.00               40            0.16              0.07         63.57                86.75         0.681          pass              0.683             94.0                           0.879                1.60              0.146                                 ok           False                  False
  NXPI           92.50               40            0.35              0.67        272.47                79.09         0.657          pass              0.842             80.9                           0.770                1.60              0.083                                 ok           False                  False
  AVGO           75.68               37            0.11              0.31        388.92                78.61         0.650          pass              0.528             94.4                           0.794               22.52              2.394                                 ok           False                  False
  MRVL           74.19               31            2.56              3.16        175.33               110.35         0.644          pass              0.317             37.4                           0.375               13.34              1.424                                 ok           False                  False
  QCOM           84.62               39            0.47              0.56        167.77                76.04         0.626          pass              0.616             78.9                           0.796                3.24              0.225                                 ok           False                  False
  AMAT           64.00               25            2.83              6.46        323.80                98.03         0.624          pass              0.286             41.2                           0.489               -1.33             -0.207                                 ok           False                  False
  MSTR           62.96               27            3.15              1.29         58.25               112.33         0.601          pass              0.332             52.8                           0.502              -11.57             -1.888 downtrend_blocked_slope_and_streak           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 detail
2026-12-18T11:20:06.836337-05:00 early_entry_1120 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:15:06.018691-05:00 early_entry_1115 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:10:05.855631-05:00 early_entry_1110 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:05:04.725856-05:00 early_entry_1105 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:00:06.606555-05:00 early_entry_1100 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T10:55:06.222424-05:00 early_entry_1055 early_entry_shadow                                                                                                                                                                                                                                                              {"current_drop_pct": 0.63, "early_entry_score": 0.771, "early_reclaim_pct": 65.5, "entry_mode": "early", "error": "NXPI: no call expiries found in the 21-40 trading-day window.", "matched_signals": 38, "reason": "shadow_option_unavailable", "recovery_stability_score": 0.764, "shadow_only": true, "success_rate": 92.11, "ticker": "NXPI", "timing_score": 0.652, "top_candidates": [{"current_drop_pct": 0.63, "early_entry_score": 0.771, "early_reclaim_pct": 65.5, "matched_signals": 38, "recovery_stability_score": 0.764, "success_rate": 92.11, "ticker": "NXPI", "timing_score": 0.652, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-18T10:50:05.552955-05:00 early_entry_1050 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T10:45:05.701065-05:00 early_entry_1045 early_entry_shadow                                                                                                                                                                                                                                                                {"current_drop_pct": 0.56, "early_entry_score": 0.794, "early_reclaim_pct": 69.0, "entry_mode": "early", "error": "NXPI: no call expiries found in the 21-40 trading-day window.", "matched_signals": 39, "reason": "shadow_option_unavailable", "recovery_stability_score": 0.726, "shadow_only": true, "success_rate": 92.31, "ticker": "NXPI", "timing_score": 0.65, "top_candidates": [{"current_drop_pct": 0.56, "early_entry_score": 0.794, "early_reclaim_pct": 69.0, "matched_signals": 39, "recovery_stability_score": 0.726, "success_rate": 92.31, "ticker": "NXPI", "timing_score": 0.65, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-18T10:40:06.464670-05:00 early_entry_1040 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T10:35:05.713337-05:00 early_entry_1035 early_entry_shadow {"contract_symbol": "TXN270122C00290000", "current_drop_pct": 0.64, "early_entry_score": 0.756, "early_reclaim_pct": 71.8, "entry_ask": 15.7, "entry_bid": 13.35, "entry_mode": "early", "entry_option_price": 14.525, "hypothetical_budget": 36575.58, "hypothetical_contracts": 25, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 0.0, "option_spread_pct": 16.18, "option_volume": 12.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.781, "shadow_only": true, "success_rate": 91.43, "ticker": "TXN", "timing_score": 0.692, "top_candidates": [{"current_drop_pct": 0.64, "early_entry_score": 0.756, "early_reclaim_pct": 71.8, "matched_signals": 35, "recovery_stability_score": 0.781, "success_rate": 91.43, "ticker": "TXN", "timing_score": 0.692, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261218112006)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261218112006)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261218112006)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261218112006)

</details>
