# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-21 13:45:06 EST`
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
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day     trend_health_status  call_candidate  early_entry_candidate
   ADI           93.55               31            1.04              2.68        366.00               102.76         0.743          pass              0.733             52.3                           0.610                7.09              0.763                      ok            True                  False
   TXN           87.50               24            1.44              3.01        298.61                85.65         0.682          pass              0.486             41.4                           0.579                7.76              0.666                      ok            True                  False
  NXPI           86.96               23            1.63              3.12        272.25                79.05         0.655          pass              0.485             49.0                           0.671                4.63              0.556                      ok            True                  False
  AMGN          100.00               20            0.78              2.60        474.42                29.81         0.576          pass              0.617             31.0                           0.274               -1.96             -0.224                      ok            True                  False
 CMCSA           93.55               31            0.53              0.10         26.58                40.94         0.547          pass              0.711             51.7                           0.570                5.25             -0.098                      ok            True                  False
  CHTR           94.44               18            2.85              3.67        182.34                65.47         0.547          pass              0.548             18.4                           0.464               11.65              0.440                      ok            True                  False
  SOXL           60.71               28            5.74              1.82         44.49               284.77         0.849          pass              0.315             36.6                           0.501               27.91              3.112                      ok           False                  False
  DRAM           66.67               36            0.57              0.17         41.89               119.20         0.714          pass              0.447             67.6                           0.677                5.46              0.616                      ok           False                  False
  MPWR           67.86               28            1.92             20.68       1528.81               117.48         0.694          pass              0.300             36.7                           0.589               15.36              1.677                      ok           False                  False
    MU           68.57               35            1.45              8.17        802.87               127.80         0.672          pass              0.392             52.8                           0.421               17.19              2.039                      ok           False                  False
  MCHP           78.57               28            1.24              0.56         64.27                86.35         0.670          pass              0.357             56.5                           0.712                5.20              0.720                      ok           False                  False
  PCAR          100.00               12            0.17              0.13        103.56                32.89         0.659          pass              0.699             73.1                           0.426               -5.56             -0.718 downtrend_blocked_slope           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              detail
2026-12-21T12:00:03.627302-05:00 early_entry_1200 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T11:55:06.371428-05:00 early_entry_1155 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T11:50:06.291087-05:00 early_entry_1150 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T11:45:06.635622-05:00 early_entry_1145 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T11:40:06.448119-05:00 early_entry_1140 early_entry_shadow {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.86, "early_entry_score": 0.802, "early_reclaim_pct": 60.5, "entry_ask": 19.0, "entry_bid": 16.4, "entry_mode": "early", "entry_option_price": 17.7, "hypothetical_budget": 34939.95, "hypothetical_contracts": 19, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 14.69, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.604, "shadow_only": true, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.733, "top_candidates": [{"current_drop_pct": 0.86, "early_entry_score": 0.802, "early_reclaim_pct": 60.5, "matched_signals": 35, "recovery_stability_score": 0.604, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.733, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T11:35:06.768898-05:00 early_entry_1135 early_entry_shadow {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.85, "early_entry_score": 0.805, "early_reclaim_pct": 61.3, "entry_ask": 19.0, "entry_bid": 16.4, "entry_mode": "early", "entry_option_price": 17.7, "hypothetical_budget": 34939.95, "hypothetical_contracts": 19, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 14.69, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.581, "shadow_only": true, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.733, "top_candidates": [{"current_drop_pct": 0.85, "early_entry_score": 0.805, "early_reclaim_pct": 61.3, "matched_signals": 35, "recovery_stability_score": 0.581, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.733, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T11:30:06.642658-05:00 early_entry_1130 early_entry_shadow {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.69, "early_entry_score": 0.848, "early_reclaim_pct": 68.4, "entry_ask": 19.0, "entry_bid": 16.3, "entry_mode": "early", "entry_option_price": 17.65, "hypothetical_budget": 34939.95, "hypothetical_contracts": 19, "matched_signals": 37, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 15.3, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.611, "shadow_only": true, "success_rate": 94.59, "ticker": "ADI", "timing_score": 0.731, "top_candidates": [{"current_drop_pct": 0.69, "early_entry_score": 0.848, "early_reclaim_pct": 68.4, "matched_signals": 37, "recovery_stability_score": 0.611, "success_rate": 94.59, "ticker": "ADI", "timing_score": 0.731, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T11:25:05.423607-05:00 early_entry_1125 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T11:20:07.000572-05:00 early_entry_1120 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T11:15:06.222454-05:00 early_entry_1115 early_entry_shadow   {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.83, "early_entry_score": 0.807, "early_reclaim_pct": 62.0, "entry_ask": 19.0, "entry_bid": 16.3, "entry_mode": "early", "entry_option_price": 17.65, "hypothetical_budget": 34939.95, "hypothetical_contracts": 19, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 15.3, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.62, "shadow_only": true, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.734, "top_candidates": [{"current_drop_pct": 0.83, "early_entry_score": 0.807, "early_reclaim_pct": 62.0, "matched_signals": 35, "recovery_stability_score": 0.62, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.734, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261221134506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261221134506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261221134506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261221134506)

</details>
