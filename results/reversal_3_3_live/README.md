# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-28 13:15:05 EST`
Last processed slot: `manual`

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
    ZS           80.00               40            0.52              1.05        288.97                75.75         0.629          pass              0.494             77.1                           0.570               11.61              1.460                  ok            True                  False
  PANW           82.05               39            0.55              1.93        500.12                65.08         0.596          pass              0.524             72.1                           0.423               13.27              1.649                  ok            True                  False
   APP           93.10               29            1.49              5.27        503.39                61.43         0.573          pass              0.668             44.8                           0.426               11.06              1.704                  ok            True                  False
  QCOM           86.21               29            1.42              1.64        164.16                61.61         0.573          pass              0.441             30.4                           0.486                4.41              0.937                  ok            True                  False
  CSCO           80.00               35            0.72              0.67        132.94                39.42         0.511          pass              0.296             26.2                           0.331               12.49              1.419                  ok            True                  False
  SOXL           62.50               32            2.91              0.79         38.43               198.16         0.816          pass              0.425             65.7                           0.660               11.59              2.211                  ok           False                  False
  PCAR          100.00               13            0.20              0.15        107.47                29.92         0.679          pass              0.706             72.5                           0.438                2.02              0.400                  ok           False                  False
   STX           71.43               42            0.11              0.47        600.83                88.40         0.644          pass              0.556             97.3                           0.656               17.98              1.753                  ok           False                  False
  MCHP           83.33               36            0.33              0.16         67.23                67.55         0.632          pass              0.569             81.2                           0.683               12.73              1.834                  ok           False                  False
  FTNT           85.71               42            0.09              0.13        202.08                66.82         0.624          pass              0.695             93.5                           0.657               16.66              2.073                  ok           False                  False
  MPWR           70.59               34            1.12             11.27       1430.44                87.22         0.616          pass              0.410             62.8                           0.503                4.26              0.963                  ok           False                  False
  UPRO           71.43               28            1.13              1.00        126.39                63.71         0.614          pass              0.325             47.9                           0.501               14.28              2.108                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    detail
2026-12-28T12:00:05.366292-05:00 early_entry_1200 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T11:55:06.371538-05:00 early_entry_1155 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T11:50:04.392383-05:00 early_entry_1150 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T11:45:01.361799-05:00 early_entry_1145 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T11:40:05.915456-05:00 early_entry_1140 early_entry_shadow                                         {"contract_symbol": "TXN270129C00280000", "current_drop_pct": 0.6, "early_entry_score": 0.729, "early_reclaim_pct": 66.6, "entry_ask": 24.2, "entry_bid": 21.5, "entry_mode": "early", "entry_option_price": 22.85, "hypothetical_budget": 34584.45, "hypothetical_contracts": 15, "matched_signals": 35, "option_liquidity_status": "ok", "option_open_interest": 282.0, "option_spread_pct": 11.82, "option_volume": 38.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.59, "shadow_only": true, "success_rate": 91.43, "ticker": "TXN", "timing_score": 0.573, "top_candidates": [{"current_drop_pct": 0.6, "early_entry_score": 0.729, "early_reclaim_pct": 66.6, "matched_signals": 35, "recovery_stability_score": 0.59, "success_rate": 91.43, "ticker": "TXN", "timing_score": 0.573, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-28T11:35:06.366656-05:00 early_entry_1135 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T11:30:03.403950-05:00 early_entry_1130 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T11:25:06.435092-05:00 early_entry_1125 early_entry_shadow {"contract_symbol": "ADI270129C00355000", "current_drop_pct": 0.51, "early_entry_score": 0.841, "early_reclaim_pct": 68.3, "entry_ask": 20.7, "entry_bid": 17.6, "entry_mode": "early", "entry_option_price": 19.15, "hypothetical_budget": 34584.45, "hypothetical_contracts": 18, "matched_signals": 38, "option_liquidity_status": "low_open_interest,wide_spread", "option_open_interest": 0.0, "option_spread_pct": 16.19, "option_volume": 24.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.639, "shadow_only": true, "success_rate": 94.74, "ticker": "ADI", "timing_score": 0.564, "top_candidates": [{"current_drop_pct": 0.51, "early_entry_score": 0.841, "early_reclaim_pct": 68.3, "matched_signals": 38, "recovery_stability_score": 0.639, "success_rate": 94.74, "ticker": "ADI", "timing_score": 0.564, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-28T11:20:05.736092-05:00 early_entry_1120 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T11:15:04.423695-05:00 early_entry_1115 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261228131505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261228131505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261228131505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261228131505)

</details>
