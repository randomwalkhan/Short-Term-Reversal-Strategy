# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-28 11:15:04 EST`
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

- Cash: `$69,168.90`
- Equity: `$69,168.90`
- Realized PnL: `$59,168.90`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-28)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  FTNT           85.37               41            0.61              0.86        201.77                66.82         0.598          pass              0.577             58.0                           0.410               16.06              2.049                  ok            True                  False
  PANW           80.56               36            0.96              3.36        499.51                65.08         0.586          pass              0.401             51.4                           0.371               12.81              1.630                  ok            True                  False
  QCOM           80.95               21            1.97              2.27        163.89                61.61         0.581          pass              0.163              2.1                           0.167                3.84              0.912                  ok            True                  False
   TXN           90.91               33            0.75              1.54        293.03                55.58         0.575          pass              0.677             58.5                           0.398                5.67              1.155                  ok            True                  False
   ADI           94.74               38            0.61              1.52        358.67                57.11         0.558          pass              0.823             62.5                           0.476                5.47              1.005                  ok            True                  False
   APP           94.29               35            1.17              4.16        503.87                61.43         0.558          pass              0.773             56.5                           0.349               11.41              1.719                  ok            True                  False
  MSFT           85.71               35            0.62              2.01        465.77                38.24         0.535          pass              0.518             48.6                           0.338                5.42              0.978                  ok            True                  False
  GOOG           80.00               20            1.78              3.60        287.66                39.47         0.524          pass              0.169             16.6                           0.312                7.27              1.124                  ok            True                  False
  PYPL           93.55               31            0.63              0.25         57.06                26.37         0.503          pass              0.690             46.3                           0.338                2.38              0.540                  ok            True                  False
  SOXL           63.33               30            3.89              1.06         38.32               198.16         0.786          pass              0.374             54.1                           0.318               10.47              2.165                  ok           False                  False
  PCAR          100.00               14            0.07              0.05        107.51                29.92         0.681          pass              0.767             90.8                           0.667                2.15              0.406                  ok           False                  False
  DXCM           88.89               45            0.05              0.03         81.61                70.16         0.651          pass              0.778             92.0                           0.614                5.07              0.609                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     detail
2026-12-28T11:15:04.423695-05:00 early_entry_1115 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T11:10:02.499700-05:00 early_entry_1110 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T11:05:04.402616-05:00 early_entry_1105 early_entry_shadow                                                                                                                                                                                                                         {"contract_symbol": "APP270219C00500000", "current_drop_pct": 0.83, "early_entry_score": 0.843, "early_reclaim_pct": 69.2, "entry_ask": 54.1, "entry_bid": 51.7, "entry_mode": "early", "entry_option_price": 52.9, "hypothetical_budget": 34584.45, "hypothetical_contracts": 6, "matched_signals": 38, "option_liquidity_status": "low_volume", "option_open_interest": 908.0, "option_spread_pct": 4.54, "option_volume": 4.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.59, "shadow_only": true, "success_rate": 94.74, "ticker": "APP", "timing_score": 0.563, "top_candidates": [{"current_drop_pct": 0.83, "early_entry_score": 0.843, "early_reclaim_pct": 69.2, "matched_signals": 38, "recovery_stability_score": 0.59, "success_rate": 94.74, "ticker": "APP", "timing_score": 0.563, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-28T11:00:02.343844-05:00 early_entry_1100 early_entry_shadow                                                                                                                                                                                                                        {"contract_symbol": "APP270219C00500000", "current_drop_pct": 0.65, "early_entry_score": 0.884, "early_reclaim_pct": 76.0, "entry_ask": 54.1, "entry_bid": 51.1, "entry_mode": "early", "entry_option_price": 52.6, "hypothetical_budget": 34584.45, "hypothetical_contracts": 6, "matched_signals": 41, "option_liquidity_status": "low_volume", "option_open_interest": 908.0, "option_spread_pct": 5.7, "option_volume": 4.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.657, "shadow_only": true, "success_rate": 95.12, "ticker": "APP", "timing_score": 0.558, "top_candidates": [{"current_drop_pct": 0.65, "early_entry_score": 0.884, "early_reclaim_pct": 76.0, "matched_signals": 41, "recovery_stability_score": 0.657, "success_rate": 95.12, "ticker": "APP", "timing_score": 0.558, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-28T10:55:03.398194-05:00 early_entry_1055 early_entry_shadow                                                                                                                                                                                                                        {"contract_symbol": "APP270219C00500000", "current_drop_pct": 0.69, "early_entry_score": 0.87, "early_reclaim_pct": 74.5, "entry_ask": 54.2, "entry_bid": 51.1, "entry_mode": "early", "entry_option_price": 52.65, "hypothetical_budget": 34584.45, "hypothetical_contracts": 6, "matched_signals": 39, "option_liquidity_status": "low_volume", "option_open_interest": 908.0, "option_spread_pct": 5.89, "option_volume": 4.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.663, "shadow_only": true, "success_rate": 94.87, "ticker": "APP", "timing_score": 0.567, "top_candidates": [{"current_drop_pct": 0.69, "early_entry_score": 0.87, "early_reclaim_pct": 74.5, "matched_signals": 39, "recovery_stability_score": 0.663, "success_rate": 94.87, "ticker": "APP", "timing_score": 0.567, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-28T10:50:04.592254-05:00 early_entry_1050 early_entry_shadow                                                                                                                                                                                                                       {"contract_symbol": "APP270219C00500000", "current_drop_pct": 0.71, "early_entry_score": 0.858, "early_reclaim_pct": 73.7, "entry_ask": 54.2, "entry_bid": 52.2, "entry_mode": "early", "entry_option_price": 53.2, "hypothetical_budget": 34584.45, "hypothetical_contracts": 6, "matched_signals": 38, "option_liquidity_status": "low_volume", "option_open_interest": 908.0, "option_spread_pct": 3.76, "option_volume": 4.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.697, "shadow_only": true, "success_rate": 94.74, "ticker": "APP", "timing_score": 0.572, "top_candidates": [{"current_drop_pct": 0.71, "early_entry_score": 0.858, "early_reclaim_pct": 73.7, "matched_signals": 38, "recovery_stability_score": 0.697, "success_rate": 94.74, "ticker": "APP", "timing_score": 0.572, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-28T10:45:03.372384-05:00 early_entry_1045 early_entry_shadow                                                                                                                                                                                                                                           {"contract_symbol": "APP270219C00520000", "current_drop_pct": 0.67, "early_entry_score": 0.882, "early_reclaim_pct": 75.2, "entry_ask": 45.3, "entry_bid": 43.3, "entry_mode": "early", "entry_option_price": 44.3, "hypothetical_budget": 34584.45, "hypothetical_contracts": 7, "matched_signals": 40, "option_liquidity_status": "ok", "option_open_interest": 269.0, "option_spread_pct": 4.51, "option_volume": 59.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.749, "shadow_only": true, "success_rate": 95.0, "ticker": "APP", "timing_score": 0.562, "top_candidates": [{"current_drop_pct": 0.67, "early_entry_score": 0.882, "early_reclaim_pct": 75.2, "matched_signals": 40, "recovery_stability_score": 0.749, "success_rate": 95.0, "ticker": "APP", "timing_score": 0.562, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-28T10:40:06.230058-05:00 early_entry_1040 early_entry_shadow                                                                                                                                                                                                                                          {"contract_symbol": "APP270219C00520000", "current_drop_pct": 0.7, "early_entry_score": 0.869, "early_reclaim_pct": 74.1, "entry_ask": 44.8, "entry_bid": 43.3, "entry_mode": "early", "entry_option_price": 44.05, "hypothetical_budget": 34584.45, "hypothetical_contracts": 7, "matched_signals": 39, "option_liquidity_status": "ok", "option_open_interest": 269.0, "option_spread_pct": 3.41, "option_volume": 59.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.756, "shadow_only": true, "success_rate": 94.87, "ticker": "APP", "timing_score": 0.567, "top_candidates": [{"current_drop_pct": 0.7, "early_entry_score": 0.869, "early_reclaim_pct": 74.1, "matched_signals": 39, "recovery_stability_score": 0.756, "success_rate": 94.87, "ticker": "APP", "timing_score": 0.567, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-28T10:35:06.345346-05:00 early_entry_1035 early_entry_shadow {"contract_symbol": "APP270219C00520000", "current_drop_pct": 0.66, "early_entry_score": 0.883, "early_reclaim_pct": 75.4, "entry_ask": 46.2, "entry_bid": 43.6, "entry_mode": "early", "entry_option_price": 44.9, "hypothetical_budget": 34584.45, "hypothetical_contracts": 7, "matched_signals": 40, "option_liquidity_status": "ok", "option_open_interest": 269.0, "option_spread_pct": 5.79, "option_volume": 59.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.791, "shadow_only": true, "success_rate": 95.0, "ticker": "APP", "timing_score": 0.563, "top_candidates": [{"current_drop_pct": 0.66, "early_entry_score": 0.883, "early_reclaim_pct": 75.4, "matched_signals": 40, "recovery_stability_score": 0.791, "success_rate": 95.0, "ticker": "APP", "timing_score": 0.563, "trend_health_status": "ok"}, {"current_drop_pct": 0.78, "early_entry_score": 0.714, "early_reclaim_pct": 64.4, "matched_signals": 41, "recovery_stability_score": 0.755, "success_rate": 90.24, "ticker": "DASH", "timing_score": 0.473, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-28T10:30:05.685498-05:00 early_entry_1030 early_entry_shadow {"contract_symbol": "APP270219C00520000", "current_drop_pct": 0.62, "early_entry_score": 0.887, "early_reclaim_pct": 76.9, "entry_ask": 44.5, "entry_bid": 42.9, "entry_mode": "early", "entry_option_price": 43.7, "hypothetical_budget": 34584.45, "hypothetical_contracts": 7, "matched_signals": 41, "option_liquidity_status": "ok", "option_open_interest": 269.0, "option_spread_pct": 3.66, "option_volume": 59.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.812, "shadow_only": true, "success_rate": 95.12, "ticker": "APP", "timing_score": 0.56, "top_candidates": [{"current_drop_pct": 0.62, "early_entry_score": 0.887, "early_reclaim_pct": 76.9, "matched_signals": 41, "recovery_stability_score": 0.812, "success_rate": 95.12, "ticker": "APP", "timing_score": 0.56, "trend_health_status": "ok"}, {"current_drop_pct": 0.76, "early_entry_score": 0.723, "early_reclaim_pct": 65.6, "matched_signals": 42, "recovery_stability_score": 0.784, "success_rate": 90.48, "ticker": "DASH", "timing_score": 0.469, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261228111504)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261228111504)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261228111504)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261228111504)

</details>
