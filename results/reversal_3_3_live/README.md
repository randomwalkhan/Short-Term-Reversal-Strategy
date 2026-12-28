# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-28 11:40:05 EST`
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
  MCHP           80.65               31            0.79              0.37         67.14                67.55         0.631          pass              0.388             55.8                           0.680               12.22              1.813                  ok            True                  False
  PANW           81.08               37            0.76              2.67        499.81                65.08         0.594          pass              0.452             61.4                           0.520               13.03              1.639                  ok            True                  False
  QCOM           82.61               23            1.89              2.18        163.92                61.61         0.575          pass              0.235              7.1                           0.222                3.91              0.915                  ok            True                  False
   TXN           91.43               35            0.60              1.24        293.16                55.58         0.573          pass              0.729             66.6                           0.590                5.83              1.162                  ok            True                   True
   APP           93.10               29            1.52              5.38        503.34                61.43         0.571          pass              0.664             43.7                           0.262               11.02              1.703                  ok            True                  False
  GOOG           80.95               21            1.69              3.42        287.74                39.47         0.526          pass              0.214             20.8                           0.397                7.37              1.129                  ok            True                  False
  PYPL           93.75               32            0.59              0.24         57.07                26.37         0.500          pass              0.713             49.8                           0.461                2.42              0.542                  ok            True                  False
  SOXL           62.50               32            3.29              0.89         38.39               198.16         0.801          pass              0.411             61.2                           0.658               11.16              2.194                  ok           False                  False
  PCAR          100.00               14            0.11              0.08        107.49                29.92         0.679          pass              0.747             84.3                           0.574                2.11              0.403                  ok           False                  False
  DXCM           88.10               42            0.23              0.13         81.56                70.16         0.655          pass              0.667             62.0                           0.412                4.88              0.601                  ok           False                  False
    ZS           77.78               36            0.99              2.00        288.56                75.75         0.620          pass              0.404             56.4                           0.505               11.08              1.438                  ok           False                  False
  MPWR           70.59               34            1.13             11.35       1430.41                87.22         0.616          pass              0.409             62.5                           0.618                4.25              0.963                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    detail
2026-12-28T11:40:05.915456-05:00 early_entry_1140 early_entry_shadow                                         {"contract_symbol": "TXN270129C00280000", "current_drop_pct": 0.6, "early_entry_score": 0.729, "early_reclaim_pct": 66.6, "entry_ask": 24.2, "entry_bid": 21.5, "entry_mode": "early", "entry_option_price": 22.85, "hypothetical_budget": 34584.45, "hypothetical_contracts": 15, "matched_signals": 35, "option_liquidity_status": "ok", "option_open_interest": 282.0, "option_spread_pct": 11.82, "option_volume": 38.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.59, "shadow_only": true, "success_rate": 91.43, "ticker": "TXN", "timing_score": 0.573, "top_candidates": [{"current_drop_pct": 0.6, "early_entry_score": 0.729, "early_reclaim_pct": 66.6, "matched_signals": 35, "recovery_stability_score": 0.59, "success_rate": 91.43, "ticker": "TXN", "timing_score": 0.573, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-28T11:35:06.366656-05:00 early_entry_1135 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T11:30:03.403950-05:00 early_entry_1130 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T11:25:06.435092-05:00 early_entry_1125 early_entry_shadow {"contract_symbol": "ADI270129C00355000", "current_drop_pct": 0.51, "early_entry_score": 0.841, "early_reclaim_pct": 68.3, "entry_ask": 20.7, "entry_bid": 17.6, "entry_mode": "early", "entry_option_price": 19.15, "hypothetical_budget": 34584.45, "hypothetical_contracts": 18, "matched_signals": 38, "option_liquidity_status": "low_open_interest,wide_spread", "option_open_interest": 0.0, "option_spread_pct": 16.19, "option_volume": 24.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.639, "shadow_only": true, "success_rate": 94.74, "ticker": "ADI", "timing_score": 0.564, "top_candidates": [{"current_drop_pct": 0.51, "early_entry_score": 0.841, "early_reclaim_pct": 68.3, "matched_signals": 38, "recovery_stability_score": 0.639, "success_rate": 94.74, "ticker": "ADI", "timing_score": 0.564, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-28T11:20:05.736092-05:00 early_entry_1120 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T11:15:04.423695-05:00 early_entry_1115 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T11:10:02.499700-05:00 early_entry_1110 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T11:05:04.402616-05:00 early_entry_1105 early_entry_shadow                        {"contract_symbol": "APP270219C00500000", "current_drop_pct": 0.83, "early_entry_score": 0.843, "early_reclaim_pct": 69.2, "entry_ask": 54.1, "entry_bid": 51.7, "entry_mode": "early", "entry_option_price": 52.9, "hypothetical_budget": 34584.45, "hypothetical_contracts": 6, "matched_signals": 38, "option_liquidity_status": "low_volume", "option_open_interest": 908.0, "option_spread_pct": 4.54, "option_volume": 4.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.59, "shadow_only": true, "success_rate": 94.74, "ticker": "APP", "timing_score": 0.563, "top_candidates": [{"current_drop_pct": 0.83, "early_entry_score": 0.843, "early_reclaim_pct": 69.2, "matched_signals": 38, "recovery_stability_score": 0.59, "success_rate": 94.74, "ticker": "APP", "timing_score": 0.563, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-28T11:00:02.343844-05:00 early_entry_1100 early_entry_shadow                       {"contract_symbol": "APP270219C00500000", "current_drop_pct": 0.65, "early_entry_score": 0.884, "early_reclaim_pct": 76.0, "entry_ask": 54.1, "entry_bid": 51.1, "entry_mode": "early", "entry_option_price": 52.6, "hypothetical_budget": 34584.45, "hypothetical_contracts": 6, "matched_signals": 41, "option_liquidity_status": "low_volume", "option_open_interest": 908.0, "option_spread_pct": 5.7, "option_volume": 4.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.657, "shadow_only": true, "success_rate": 95.12, "ticker": "APP", "timing_score": 0.558, "top_candidates": [{"current_drop_pct": 0.65, "early_entry_score": 0.884, "early_reclaim_pct": 76.0, "matched_signals": 41, "recovery_stability_score": 0.657, "success_rate": 95.12, "ticker": "APP", "timing_score": 0.558, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-28T10:55:03.398194-05:00 early_entry_1055 early_entry_shadow                       {"contract_symbol": "APP270219C00500000", "current_drop_pct": 0.69, "early_entry_score": 0.87, "early_reclaim_pct": 74.5, "entry_ask": 54.2, "entry_bid": 51.1, "entry_mode": "early", "entry_option_price": 52.65, "hypothetical_budget": 34584.45, "hypothetical_contracts": 6, "matched_signals": 39, "option_liquidity_status": "low_volume", "option_open_interest": 908.0, "option_spread_pct": 5.89, "option_volume": 4.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.663, "shadow_only": true, "success_rate": 94.87, "ticker": "APP", "timing_score": 0.567, "top_candidates": [{"current_drop_pct": 0.69, "early_entry_score": 0.87, "early_reclaim_pct": 74.5, "matched_signals": 39, "recovery_stability_score": 0.663, "success_rate": 94.87, "ticker": "APP", "timing_score": 0.567, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261228114005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261228114005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261228114005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261228114005)

</details>
