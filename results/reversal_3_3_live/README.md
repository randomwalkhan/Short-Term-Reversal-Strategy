# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-21 10:45:05 EST`
Last processed slot: `early_entry_1045`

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
   ADI           94.44               36            0.76              1.95        366.32               102.76         0.733          pass              0.828             65.4                           0.796                7.40              0.776                  ok            True                   True
   TXN           88.46               26            1.26              2.64        298.77                85.65         0.681          pass              0.547             48.7                           0.663                7.95              0.674                  ok            True                  False
  NXPI           84.21               19            1.91              3.65        272.02                79.05         0.660          pass              0.359             40.3                           0.561                4.33              0.543                  ok            True                  False
   WDC           81.40               43            0.53              1.34        364.52               109.36         0.639          pass              0.528             75.6                           0.732               21.53              2.445                  ok            True                  False
  CRWD           80.00               40            0.50              0.90        254.76                86.04         0.600          pass              0.481             73.8                           0.654                3.42              0.070                  ok            True                  False
  AMGN          100.00               25            0.60              1.99        474.69                29.81         0.556          pass              0.697             47.2                           0.360               -1.78             -0.216                  ok            True                  False
  PANW           82.05               39            0.50              1.71        486.72                69.75         0.549          pass              0.513             70.0                           0.618                6.56              0.538                  ok            True                  False
  CHTR           96.97               33            1.61              2.07        183.02                65.47         0.534          pass              0.722             38.4                           0.355               13.08              0.497                  ok            True                  False
  SOXL           60.71               28            5.96              1.89         44.46               284.77         0.842          pass              0.307             34.1                           0.619               27.61              3.101                  ok           False                  False
  DRAM           68.57               35            1.04              0.30         41.83               119.20         0.698          pass              0.360             41.2                           0.451                4.97              0.594                  ok           False                  False
  MPWR           68.97               29            1.81             19.47       1529.33               117.48         0.696          pass              0.317             40.4                           0.541               15.50              1.682                  ok           False                  False
  MCHP           78.57               28            1.19              0.54         64.28                86.35         0.672          pass              0.362             58.2                           0.722                5.25              0.723                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              detail
2026-12-21T10:45:05.217059-05:00 early_entry_1045 early_entry_shadow {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.76, "early_entry_score": 0.828, "early_reclaim_pct": 65.4, "entry_ask": 18.6, "entry_bid": 15.8, "entry_mode": "early", "entry_option_price": 17.2, "hypothetical_budget": 34939.95, "hypothetical_contracts": 20, "matched_signals": 36, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 16.28, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.796, "shadow_only": true, "success_rate": 94.44, "ticker": "ADI", "timing_score": 0.733, "top_candidates": [{"current_drop_pct": 0.76, "early_entry_score": 0.828, "early_reclaim_pct": 65.4, "matched_signals": 36, "recovery_stability_score": 0.796, "success_rate": 94.44, "ticker": "ADI", "timing_score": 0.733, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T10:40:06.279379-05:00 early_entry_1040 early_entry_shadow   {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.83, "early_entry_score": 0.808, "early_reclaim_pct": 62.3, "entry_ask": 18.6, "entry_bid": 15.6, "entry_mode": "early", "entry_option_price": 17.1, "hypothetical_budget": 34939.95, "hypothetical_contracts": 20, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 17.54, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.78, "shadow_only": true, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.734, "top_candidates": [{"current_drop_pct": 0.83, "early_entry_score": 0.808, "early_reclaim_pct": 62.3, "matched_signals": 35, "recovery_stability_score": 0.78, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.734, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T10:35:06.717720-05:00 early_entry_1035 early_entry_shadow               {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.82, "early_entry_score": 0.808, "early_reclaim_pct": 62.5, "entry_ask": 17.5, "entry_bid": 15.5, "entry_mode": "early", "entry_option_price": 16.5, "hypothetical_budget": 34939.95, "hypothetical_contracts": 21, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 18.0, "option_spread_pct": 12.12, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.76, "shadow_only": true, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.735, "top_candidates": [{"current_drop_pct": 0.82, "early_entry_score": 0.808, "early_reclaim_pct": 62.5, "matched_signals": 35, "recovery_stability_score": 0.76, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.735, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T10:30:04.255204-05:00 early_entry_1030 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T10:25:05.650871-05:00 early_entry_1025 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T10:20:06.058821-05:00 early_entry_1020 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T10:15:05.300494-05:00 early_entry_1015 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T10:10:05.220089-05:00 early_entry_1010 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T10:05:06.402429-05:00 early_entry_1005 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T10:00:05.420634-05:00 early_entry_1000 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261221104505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261221104505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261221104505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261221104505)

</details>
