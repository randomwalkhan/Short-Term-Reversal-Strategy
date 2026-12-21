# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-21 11:45:06 EST`
Last processed slot: `early_entry_1145`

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
   ADI           93.10               29            1.08              2.79        365.96               102.76         0.751          pass              0.702             50.4                           0.440                7.05              0.761                      ok            True                  False
   TXN           86.96               23            1.66              3.48        298.41                85.65         0.675          pass              0.437             32.4                           0.287                7.52              0.656                      ok            True                  False
  NXPI           80.00               15            2.67              5.12        271.40                79.05         0.637          pass              0.146             16.4                           0.173                3.52              0.507                      ok            True                  False
  AMGN          100.00               24            0.67              2.23        474.59                29.81         0.558          pass              0.672             41.0                           0.335               -1.85             -0.219                      ok            True                  False
 CMCSA           93.33               30            0.62              0.12         26.57                40.94         0.550          pass              0.608             21.4                           0.313                5.15             -0.103                      ok            True                  False
  CHTR           95.83               24            2.45              3.16        182.56                65.47         0.541          pass              0.571              8.0                           0.230               12.11              0.458                      ok            True                  False
  SOXL           60.71               28            7.33              2.32         44.27               284.77         0.793          pass              0.256             19.0                           0.202               25.75              3.034                      ok           False                  False
  DRAM           66.67               33            1.25              0.37         41.80               119.20         0.696          pass              0.310             29.1                           0.277                4.74              0.584                      ok           False                  False
    MU           68.57               35            1.20              6.80        803.46               127.80         0.684          pass              0.417             60.7                           0.621               17.48              2.050                      ok           False                  False
  MPWR           62.50               24            2.63             28.33       1525.53               117.48         0.675          pass              0.201             13.3                           0.162               14.53              1.644                      ok           False                  False
  PCAR          100.00               12            0.17              0.13        103.56                32.89         0.659          pass              0.699             73.1                           0.343               -5.56             -0.718 downtrend_blocked_slope           False                  False
  MCHP           72.73               22            2.02              0.91         64.12                86.35         0.656          pass              0.234             29.3                           0.279                4.38              0.685                      ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              detail
2026-12-21T11:45:06.635622-05:00 early_entry_1145 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T11:40:06.448119-05:00 early_entry_1140 early_entry_shadow {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.86, "early_entry_score": 0.802, "early_reclaim_pct": 60.5, "entry_ask": 19.0, "entry_bid": 16.4, "entry_mode": "early", "entry_option_price": 17.7, "hypothetical_budget": 34939.95, "hypothetical_contracts": 19, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 14.69, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.604, "shadow_only": true, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.733, "top_candidates": [{"current_drop_pct": 0.86, "early_entry_score": 0.802, "early_reclaim_pct": 60.5, "matched_signals": 35, "recovery_stability_score": 0.604, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.733, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T11:35:06.768898-05:00 early_entry_1135 early_entry_shadow {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.85, "early_entry_score": 0.805, "early_reclaim_pct": 61.3, "entry_ask": 19.0, "entry_bid": 16.4, "entry_mode": "early", "entry_option_price": 17.7, "hypothetical_budget": 34939.95, "hypothetical_contracts": 19, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 14.69, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.581, "shadow_only": true, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.733, "top_candidates": [{"current_drop_pct": 0.85, "early_entry_score": 0.805, "early_reclaim_pct": 61.3, "matched_signals": 35, "recovery_stability_score": 0.581, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.733, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T11:30:06.642658-05:00 early_entry_1130 early_entry_shadow {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.69, "early_entry_score": 0.848, "early_reclaim_pct": 68.4, "entry_ask": 19.0, "entry_bid": 16.3, "entry_mode": "early", "entry_option_price": 17.65, "hypothetical_budget": 34939.95, "hypothetical_contracts": 19, "matched_signals": 37, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 15.3, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.611, "shadow_only": true, "success_rate": 94.59, "ticker": "ADI", "timing_score": 0.731, "top_candidates": [{"current_drop_pct": 0.69, "early_entry_score": 0.848, "early_reclaim_pct": 68.4, "matched_signals": 37, "recovery_stability_score": 0.611, "success_rate": 94.59, "ticker": "ADI", "timing_score": 0.731, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T11:25:05.423607-05:00 early_entry_1125 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T11:20:07.000572-05:00 early_entry_1120 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T11:15:06.222454-05:00 early_entry_1115 early_entry_shadow   {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.83, "early_entry_score": 0.807, "early_reclaim_pct": 62.0, "entry_ask": 19.0, "entry_bid": 16.3, "entry_mode": "early", "entry_option_price": 17.65, "hypothetical_budget": 34939.95, "hypothetical_contracts": 19, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 15.3, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.62, "shadow_only": true, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.734, "top_candidates": [{"current_drop_pct": 0.83, "early_entry_score": 0.807, "early_reclaim_pct": 62.0, "matched_signals": 35, "recovery_stability_score": 0.62, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.734, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T11:10:07.259153-05:00 early_entry_1110 early_entry_shadow {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.83, "early_entry_score": 0.807, "early_reclaim_pct": 61.9, "entry_ask": 19.0, "entry_bid": 16.2, "entry_mode": "early", "entry_option_price": 17.6, "hypothetical_budget": 34939.95, "hypothetical_contracts": 19, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 15.91, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.662, "shadow_only": true, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.734, "top_candidates": [{"current_drop_pct": 0.83, "early_entry_score": 0.807, "early_reclaim_pct": 61.9, "matched_signals": 35, "recovery_stability_score": 0.662, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.734, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T11:05:05.132302-05:00 early_entry_1105 early_entry_shadow   {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.6, "early_entry_score": 0.871, "early_reclaim_pct": 72.8, "entry_ask": 19.0, "entry_bid": 16.0, "entry_mode": "early", "entry_option_price": 17.5, "hypothetical_budget": 34939.95, "hypothetical_contracts": 19, "matched_signals": 38, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 17.14, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.753, "shadow_only": true, "success_rate": 94.74, "ticker": "ADI", "timing_score": 0.731, "top_candidates": [{"current_drop_pct": 0.6, "early_entry_score": 0.871, "early_reclaim_pct": 72.8, "matched_signals": 38, "recovery_stability_score": 0.753, "success_rate": 94.74, "ticker": "ADI", "timing_score": 0.731, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T11:00:06.456986-05:00 early_entry_1100 early_entry_shadow {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.84, "early_entry_score": 0.806, "early_reclaim_pct": 61.6, "entry_ask": 19.0, "entry_bid": 16.0, "entry_mode": "early", "entry_option_price": 17.5, "hypothetical_budget": 34939.95, "hypothetical_contracts": 19, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 17.14, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.702, "shadow_only": true, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.734, "top_candidates": [{"current_drop_pct": 0.84, "early_entry_score": 0.806, "early_reclaim_pct": 61.6, "matched_signals": 35, "recovery_stability_score": 0.702, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.734, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261221114506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261221114506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261221114506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261221114506)

</details>
