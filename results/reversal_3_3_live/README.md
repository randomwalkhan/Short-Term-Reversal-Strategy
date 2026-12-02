# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-02 11:55:05 EST`
Last processed slot: `manage_1200`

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

- Cash: `$93,945.80`
- Equity: `$93,945.80`
- Realized PnL: `$83,945.80`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-02)

```text
ticker asset_type execution_mode          instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct           exit_reason
  PANW     option         option PANW270115C00400000     16          2026-12-01         2026-12-02       30.525     27.4725 -4884.0       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
   ADI           82.35               17            2.17              5.61        366.78               106.65         0.764          pass              0.313             42.3                           0.522               -5.86             -0.714                  ok            True                  False
    ZS           82.50               40            0.81              1.46        257.27                85.15         0.611          pass              0.574             82.1                           0.835               38.13              3.458                  ok            True                  False
  NXPI           90.00               30            1.51              2.85        269.05                65.51         0.575          pass              0.621             54.6                           0.659                5.42              0.639                  ok            True                  False
  CDNS           80.95               21            2.18              4.75        310.09                56.99         0.562          pass              0.256             33.8                           0.604               -0.53              0.179                  ok            True                  False
   MAR          100.00               20            0.75              2.23        426.68                21.77         0.551          pass              0.644             40.8                           0.273                0.58              0.156                  ok            True                  False
  CRWD           85.00               40            1.05              1.71        232.24                74.39         0.550          pass              0.619             76.9                           0.820                4.98             -0.034                  ok            True                  False
  SOXL           56.52               23            7.47              2.39         44.65               318.02         0.939          pass              0.290             36.5                           0.698              -13.88             -1.286                  ok           False                  False
  DRAM           57.14               28            1.73              0.52         42.66               137.77         0.803          pass              0.367             55.7                           0.446                8.25              0.963                  ok           False                  False
    MU           69.23               39            0.50              2.58        730.47               141.08         0.793          pass              0.534             87.2                           0.507                2.17              0.236                  ok           False                  False
  NVDA           70.59               17            3.13              3.43        154.95               128.46         0.781          pass              0.221             31.9                           0.525               -2.53              0.377                  ok           False                  False
   STX           70.00               40            0.65              2.69        592.50               126.69         0.742          pass              0.534             86.6                           0.554               16.93              1.544                  ok           False                  False
  MPWR           63.16               19            3.11             31.02       1412.48               126.99         0.736          pass              0.252             39.5                           0.474                4.86              0.649                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    detail
2026-12-02T11:55:05.348663-05:00 early_entry_1155 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T11:50:04.358354-05:00 early_entry_1150 early_entry_shadow {"contract_symbol": "APP270115C00440000", "current_drop_pct": 0.72, "early_entry_score": 0.714, "early_reclaim_pct": 70.2, "entry_ask": 28.5, "entry_bid": 27.1, "entry_mode": "early", "entry_option_price": 27.8, "hypothetical_budget": 46972.9, "hypothetical_contracts": 16, "matched_signals": 44, "option_liquidity_status": "ok", "option_open_interest": 561.0, "option_spread_pct": 5.04, "option_volume": 21.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.778, "shadow_only": true, "success_rate": 88.64, "ticker": "APP", "timing_score": 0.73, "top_candidates": [{"current_drop_pct": 0.72, "early_entry_score": 0.714, "early_reclaim_pct": 70.2, "matched_signals": 44, "recovery_stability_score": 0.778, "success_rate": 88.64, "ticker": "APP", "timing_score": 0.73, "trend_health_status": "ok"}, {"current_drop_pct": 1.31, "early_entry_score": 0.67, "early_reclaim_pct": 60.7, "matched_signals": 32, "recovery_stability_score": 0.643, "success_rate": 90.62, "ticker": "NXPI", "timing_score": 0.575, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-02T11:45:01.420655-05:00 early_entry_1145 early_entry_shadow                                                                                                                                                                                                                                            {"contract_symbol": "APP270115C00440000", "current_drop_pct": 0.8, "early_entry_score": 0.704, "early_reclaim_pct": 66.9, "entry_ask": 28.6, "entry_bid": 27.7, "entry_mode": "early", "entry_option_price": 28.15, "hypothetical_budget": 46972.9, "hypothetical_contracts": 16, "matched_signals": 44, "option_liquidity_status": "ok", "option_open_interest": 561.0, "option_spread_pct": 3.2, "option_volume": 21.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.75, "shadow_only": true, "success_rate": 88.64, "ticker": "APP", "timing_score": 0.727, "top_candidates": [{"current_drop_pct": 0.8, "early_entry_score": 0.704, "early_reclaim_pct": 66.9, "matched_signals": 44, "recovery_stability_score": 0.75, "success_rate": 88.64, "ticker": "APP", "timing_score": 0.727, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-02T11:40:06.270965-05:00 early_entry_1140 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T11:35:01.353771-05:00 early_entry_1135 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T11:30:04.428164-05:00 early_entry_1130 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T11:25:06.226804-05:00 early_entry_1125 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T11:20:05.331290-05:00 early_entry_1120 early_entry_shadow                                                                                                                                                                                                                                        {"contract_symbol": "TTWO270115C00240000", "current_drop_pct": 0.51, "early_entry_score": 0.797, "early_reclaim_pct": 70.0, "entry_ask": 14.8, "entry_bid": 13.8, "entry_mode": "early", "entry_option_price": 14.3, "hypothetical_budget": 46972.9, "hypothetical_contracts": 32, "matched_signals": 40, "option_liquidity_status": "ok", "option_open_interest": 2058.0, "option_spread_pct": 6.99, "option_volume": 71.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.57, "shadow_only": true, "success_rate": 92.5, "ticker": "TTWO", "timing_score": 0.539, "top_candidates": [{"current_drop_pct": 0.51, "early_entry_score": 0.797, "early_reclaim_pct": 70.0, "matched_signals": 40, "recovery_stability_score": 0.57, "success_rate": 92.5, "ticker": "TTWO", "timing_score": 0.539, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-02T11:15:04.425992-05:00 early_entry_1115 early_entry_shadow                                                                                                                                                                                                                       {"contract_symbol": "NXPI270115C00270000", "current_drop_pct": 1.3, "early_entry_score": 0.67, "early_reclaim_pct": 60.9, "entry_ask": 14.7, "entry_bid": 13.3, "entry_mode": "early", "entry_option_price": 14.0, "hypothetical_budget": 46972.9, "hypothetical_contracts": 33, "matched_signals": 32, "option_liquidity_status": "low_volume", "option_open_interest": 483.0, "option_spread_pct": 10.0, "option_volume": 9.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.799, "shadow_only": true, "success_rate": 90.62, "ticker": "NXPI", "timing_score": 0.575, "top_candidates": [{"current_drop_pct": 1.3, "early_entry_score": 0.67, "early_reclaim_pct": 60.9, "matched_signals": 32, "recovery_stability_score": 0.799, "success_rate": 90.62, "ticker": "NXPI", "timing_score": 0.575, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-02T11:10:02.428230-05:00 early_entry_1110 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261202115505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261202115505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261202115505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261202115505)

</details>
