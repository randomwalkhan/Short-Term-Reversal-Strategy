# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-21 11:05:05 EST`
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

- Cash: `$69,879.90`
- Equity: `$69,879.90`
- Realized PnL: `$59,879.90`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-21)

```text
ticker asset_type execution_mode        instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price      pnl  return_pct           exit_reason
    MU     option         option MU270129C00800000      5          2026-12-18         2026-12-21       65.425     58.8825 -3271.25       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
   ADI           94.74               38            0.60              1.53        366.49               102.76         0.731          pass              0.871             72.8                           0.753                7.58              0.784                  ok            True                   True
   TXN           89.29               28            1.08              2.26        298.93                85.65         0.680          pass              0.604             56.1                           0.738                8.15              0.682                  ok            True                  False
  NXPI           85.00               20            1.81              3.46        272.11                79.05         0.661          pass              0.396             43.5                           0.653                4.44              0.548                  ok            True                  False
   PEP           90.00               10            1.13              1.10        138.90                20.81         0.559          pass              0.458             45.1                           0.698                0.11              0.114                  ok            True                  False
 CMCSA           93.33               30            0.62              0.12         26.57                40.94         0.550          pass              0.608             21.4                           0.281                5.15             -0.103                  ok            True                  False
  PANW           81.58               38            0.62              2.13        486.54                69.75         0.548          pass              0.472             62.7                           0.574                6.43              0.532                  ok            True                  False
  CHTR           96.00               25            2.32              2.98        182.63                65.47         0.543          pass              0.588             11.2                           0.233               12.27              0.464                  ok            True                  False
  VRSK           92.59               27            0.66              0.95        206.50                28.33         0.502          pass              0.660             53.6                           0.692                1.76             -0.072                  ok            True                  False
  SOXL           60.71               28            5.82              1.84         44.48               284.77         0.846          pass              0.312             35.7                           0.472               27.80              3.108                  ok           False                  False
  DRAM           68.57               35            0.93              0.27         41.84               119.20         0.704          pass              0.379             47.3                           0.521                5.08              0.599                  ok           False                  False
  MPWR           67.86               28            1.97             21.19       1528.59               117.48         0.692          pass              0.295             35.1                           0.391               15.31              1.675                  ok           False                  False
    MU           68.57               35            1.18              6.67        803.51               127.80         0.685          pass              0.419             61.4                           0.765               17.51              2.051                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              detail
2026-12-21T11:05:05.132302-05:00 early_entry_1105 early_entry_shadow   {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.6, "early_entry_score": 0.871, "early_reclaim_pct": 72.8, "entry_ask": 19.0, "entry_bid": 16.0, "entry_mode": "early", "entry_option_price": 17.5, "hypothetical_budget": 34939.95, "hypothetical_contracts": 19, "matched_signals": 38, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 17.14, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.753, "shadow_only": true, "success_rate": 94.74, "ticker": "ADI", "timing_score": 0.731, "top_candidates": [{"current_drop_pct": 0.6, "early_entry_score": 0.871, "early_reclaim_pct": 72.8, "matched_signals": 38, "recovery_stability_score": 0.753, "success_rate": 94.74, "ticker": "ADI", "timing_score": 0.731, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T11:00:06.456986-05:00 early_entry_1100 early_entry_shadow {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.84, "early_entry_score": 0.806, "early_reclaim_pct": 61.6, "entry_ask": 19.0, "entry_bid": 16.0, "entry_mode": "early", "entry_option_price": 17.5, "hypothetical_budget": 34939.95, "hypothetical_contracts": 19, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 17.14, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.702, "shadow_only": true, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.734, "top_candidates": [{"current_drop_pct": 0.84, "early_entry_score": 0.806, "early_reclaim_pct": 61.6, "matched_signals": 35, "recovery_stability_score": 0.702, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.734, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T10:55:06.031536-05:00 early_entry_1055 early_entry_shadow {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.65, "early_entry_score": 0.864, "early_reclaim_pct": 70.5, "entry_ask": 18.6, "entry_bid": 16.0, "entry_mode": "early", "entry_option_price": 17.3, "hypothetical_budget": 34939.95, "hypothetical_contracts": 20, "matched_signals": 38, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 15.03, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.788, "shadow_only": true, "success_rate": 94.74, "ticker": "ADI", "timing_score": 0.728, "top_candidates": [{"current_drop_pct": 0.65, "early_entry_score": 0.864, "early_reclaim_pct": 70.5, "matched_signals": 38, "recovery_stability_score": 0.788, "success_rate": 94.74, "ticker": "ADI", "timing_score": 0.728, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T10:50:05.576051-05:00 early_entry_1050 early_entry_shadow {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.65, "early_entry_score": 0.863, "early_reclaim_pct": 70.2, "entry_ask": 18.6, "entry_bid": 16.0, "entry_mode": "early", "entry_option_price": 17.3, "hypothetical_budget": 34939.95, "hypothetical_contracts": 20, "matched_signals": 38, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 15.03, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.808, "shadow_only": true, "success_rate": 94.74, "ticker": "ADI", "timing_score": 0.728, "top_candidates": [{"current_drop_pct": 0.65, "early_entry_score": 0.863, "early_reclaim_pct": 70.2, "matched_signals": 38, "recovery_stability_score": 0.808, "success_rate": 94.74, "ticker": "ADI", "timing_score": 0.728, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T10:45:05.217059-05:00 early_entry_1045 early_entry_shadow {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.76, "early_entry_score": 0.828, "early_reclaim_pct": 65.4, "entry_ask": 18.6, "entry_bid": 15.8, "entry_mode": "early", "entry_option_price": 17.2, "hypothetical_budget": 34939.95, "hypothetical_contracts": 20, "matched_signals": 36, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 16.28, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.796, "shadow_only": true, "success_rate": 94.44, "ticker": "ADI", "timing_score": 0.733, "top_candidates": [{"current_drop_pct": 0.76, "early_entry_score": 0.828, "early_reclaim_pct": 65.4, "matched_signals": 36, "recovery_stability_score": 0.796, "success_rate": 94.44, "ticker": "ADI", "timing_score": 0.733, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T10:40:06.279379-05:00 early_entry_1040 early_entry_shadow   {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.83, "early_entry_score": 0.808, "early_reclaim_pct": 62.3, "entry_ask": 18.6, "entry_bid": 15.6, "entry_mode": "early", "entry_option_price": 17.1, "hypothetical_budget": 34939.95, "hypothetical_contracts": 20, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 17.54, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.78, "shadow_only": true, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.734, "top_candidates": [{"current_drop_pct": 0.83, "early_entry_score": 0.808, "early_reclaim_pct": 62.3, "matched_signals": 35, "recovery_stability_score": 0.78, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.734, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T10:35:06.717720-05:00 early_entry_1035 early_entry_shadow               {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.82, "early_entry_score": 0.808, "early_reclaim_pct": 62.5, "entry_ask": 17.5, "entry_bid": 15.5, "entry_mode": "early", "entry_option_price": 16.5, "hypothetical_budget": 34939.95, "hypothetical_contracts": 21, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 18.0, "option_spread_pct": 12.12, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.76, "shadow_only": true, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.735, "top_candidates": [{"current_drop_pct": 0.82, "early_entry_score": 0.808, "early_reclaim_pct": 62.5, "matched_signals": 35, "recovery_stability_score": 0.76, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.735, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T10:30:04.255204-05:00 early_entry_1030 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T10:25:05.650871-05:00 early_entry_1025 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T10:20:06.058821-05:00 early_entry_1020 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261221110505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261221110505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261221110505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261221110505)

</details>
