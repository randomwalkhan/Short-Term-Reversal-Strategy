# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-21 11:20:07 EST`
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
   ADI           93.55               31            1.01              2.59        366.04               102.76         0.745          pass              0.738             53.9                           0.526                7.13              0.765                  ok            True                  False
   TXN           86.96               23            1.67              3.51        298.40                85.65         0.675          pass              0.435             31.8                           0.342                7.50              0.655                  ok            True                  False
  NXPI           81.25               16            2.39              4.58        271.63                79.05         0.648          pass              0.214             25.2                           0.303                3.82              0.521                  ok            True                  False
 CMCSA           93.33               30            0.66              0.12         26.57                40.94         0.548          pass              0.594             16.7                           0.226                5.11             -0.104                  ok            True                  False
  CHTR           95.65               23            2.53              3.26        182.51                65.47         0.542          pass              0.556              5.0                           0.185               12.02              0.455                  ok            True                  False
  PANW           81.08               37            0.87              2.98        486.17                69.75         0.539          pass              0.406             47.9                           0.400                6.16              0.521                  ok            True                  False
  SOXL           60.71               28            7.19              2.28         44.29               284.77         0.799          pass              0.262             20.6                           0.272               25.94              3.041                  ok           False                  False
  DRAM           66.67               33            1.22              0.36         41.81               119.20         0.698          pass              0.316             31.1                           0.298                4.78              0.586                  ok           False                  False
  MPWR           62.50               24            2.62             28.18       1525.59               117.48         0.675          pass              0.202             13.7                           0.186               14.54              1.644                  ok           False                  False
    MU           68.57               35            1.50              8.45        802.75               127.80         0.669          pass              0.387             51.2                           0.437               17.13              2.037                  ok           False                  False
  MCHP           72.73               22            2.02              0.91         64.12                86.35         0.656          pass              0.234             29.3                           0.278                4.38              0.685                  ok           False                  False
    ZS           78.05               41            0.55              1.09        283.98                96.09         0.628          pass              0.471             69.3                           0.499                3.30              0.049                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              detail
2026-12-21T11:20:07.000572-05:00 early_entry_1120 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T11:15:06.222454-05:00 early_entry_1115 early_entry_shadow   {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.83, "early_entry_score": 0.807, "early_reclaim_pct": 62.0, "entry_ask": 19.0, "entry_bid": 16.3, "entry_mode": "early", "entry_option_price": 17.65, "hypothetical_budget": 34939.95, "hypothetical_contracts": 19, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 15.3, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.62, "shadow_only": true, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.734, "top_candidates": [{"current_drop_pct": 0.83, "early_entry_score": 0.807, "early_reclaim_pct": 62.0, "matched_signals": 35, "recovery_stability_score": 0.62, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.734, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T11:10:07.259153-05:00 early_entry_1110 early_entry_shadow {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.83, "early_entry_score": 0.807, "early_reclaim_pct": 61.9, "entry_ask": 19.0, "entry_bid": 16.2, "entry_mode": "early", "entry_option_price": 17.6, "hypothetical_budget": 34939.95, "hypothetical_contracts": 19, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 15.91, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.662, "shadow_only": true, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.734, "top_candidates": [{"current_drop_pct": 0.83, "early_entry_score": 0.807, "early_reclaim_pct": 61.9, "matched_signals": 35, "recovery_stability_score": 0.662, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.734, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T11:05:05.132302-05:00 early_entry_1105 early_entry_shadow   {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.6, "early_entry_score": 0.871, "early_reclaim_pct": 72.8, "entry_ask": 19.0, "entry_bid": 16.0, "entry_mode": "early", "entry_option_price": 17.5, "hypothetical_budget": 34939.95, "hypothetical_contracts": 19, "matched_signals": 38, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 17.14, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.753, "shadow_only": true, "success_rate": 94.74, "ticker": "ADI", "timing_score": 0.731, "top_candidates": [{"current_drop_pct": 0.6, "early_entry_score": 0.871, "early_reclaim_pct": 72.8, "matched_signals": 38, "recovery_stability_score": 0.753, "success_rate": 94.74, "ticker": "ADI", "timing_score": 0.731, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T11:00:06.456986-05:00 early_entry_1100 early_entry_shadow {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.84, "early_entry_score": 0.806, "early_reclaim_pct": 61.6, "entry_ask": 19.0, "entry_bid": 16.0, "entry_mode": "early", "entry_option_price": 17.5, "hypothetical_budget": 34939.95, "hypothetical_contracts": 19, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 17.14, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.702, "shadow_only": true, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.734, "top_candidates": [{"current_drop_pct": 0.84, "early_entry_score": 0.806, "early_reclaim_pct": 61.6, "matched_signals": 35, "recovery_stability_score": 0.702, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.734, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T10:55:06.031536-05:00 early_entry_1055 early_entry_shadow {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.65, "early_entry_score": 0.864, "early_reclaim_pct": 70.5, "entry_ask": 18.6, "entry_bid": 16.0, "entry_mode": "early", "entry_option_price": 17.3, "hypothetical_budget": 34939.95, "hypothetical_contracts": 20, "matched_signals": 38, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 15.03, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.788, "shadow_only": true, "success_rate": 94.74, "ticker": "ADI", "timing_score": 0.728, "top_candidates": [{"current_drop_pct": 0.65, "early_entry_score": 0.864, "early_reclaim_pct": 70.5, "matched_signals": 38, "recovery_stability_score": 0.788, "success_rate": 94.74, "ticker": "ADI", "timing_score": 0.728, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T10:50:05.576051-05:00 early_entry_1050 early_entry_shadow {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.65, "early_entry_score": 0.863, "early_reclaim_pct": 70.2, "entry_ask": 18.6, "entry_bid": 16.0, "entry_mode": "early", "entry_option_price": 17.3, "hypothetical_budget": 34939.95, "hypothetical_contracts": 20, "matched_signals": 38, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 15.03, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.808, "shadow_only": true, "success_rate": 94.74, "ticker": "ADI", "timing_score": 0.728, "top_candidates": [{"current_drop_pct": 0.65, "early_entry_score": 0.863, "early_reclaim_pct": 70.2, "matched_signals": 38, "recovery_stability_score": 0.808, "success_rate": 94.74, "ticker": "ADI", "timing_score": 0.728, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T10:45:05.217059-05:00 early_entry_1045 early_entry_shadow {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.76, "early_entry_score": 0.828, "early_reclaim_pct": 65.4, "entry_ask": 18.6, "entry_bid": 15.8, "entry_mode": "early", "entry_option_price": 17.2, "hypothetical_budget": 34939.95, "hypothetical_contracts": 20, "matched_signals": 36, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 16.28, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.796, "shadow_only": true, "success_rate": 94.44, "ticker": "ADI", "timing_score": 0.733, "top_candidates": [{"current_drop_pct": 0.76, "early_entry_score": 0.828, "early_reclaim_pct": 65.4, "matched_signals": 36, "recovery_stability_score": 0.796, "success_rate": 94.44, "ticker": "ADI", "timing_score": 0.733, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T10:40:06.279379-05:00 early_entry_1040 early_entry_shadow   {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.83, "early_entry_score": 0.808, "early_reclaim_pct": 62.3, "entry_ask": 18.6, "entry_bid": 15.6, "entry_mode": "early", "entry_option_price": 17.1, "hypothetical_budget": 34939.95, "hypothetical_contracts": 20, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 17.54, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.78, "shadow_only": true, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.734, "top_candidates": [{"current_drop_pct": 0.83, "early_entry_score": 0.808, "early_reclaim_pct": 62.3, "matched_signals": 35, "recovery_stability_score": 0.78, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.734, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T10:35:06.717720-05:00 early_entry_1035 early_entry_shadow               {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.82, "early_entry_score": 0.808, "early_reclaim_pct": 62.5, "entry_ask": 17.5, "entry_bid": 15.5, "entry_mode": "early", "entry_option_price": 16.5, "hypothetical_budget": 34939.95, "hypothetical_contracts": 21, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 18.0, "option_spread_pct": 12.12, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.76, "shadow_only": true, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.735, "top_candidates": [{"current_drop_pct": 0.82, "early_entry_score": 0.808, "early_reclaim_pct": 62.5, "matched_signals": 35, "recovery_stability_score": 0.76, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.735, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261221112007)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261221112007)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261221112007)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261221112007)

</details>
