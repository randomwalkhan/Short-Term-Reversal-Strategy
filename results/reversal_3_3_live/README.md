# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-21 11:30:06 EST`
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
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day     trend_health_status  call_candidate  early_entry_candidate
   ADI           94.59               37            0.69              1.77        366.39               102.76         0.731          pass              0.848             68.4                           0.611                7.47              0.779                      ok            True                   True
   TXN           86.96               23            1.60              3.36        298.46                85.65         0.678          pass              0.444             34.6                           0.294                7.58              0.658                      ok            True                  False
  NXPI           82.35               17            2.31              4.42        271.70                79.05         0.648          pass              0.258             27.8                           0.276                3.91              0.525                      ok            True                  False
  PANW           81.08               37            0.74              2.52        486.37                69.75         0.547          pass              0.431             55.8                           0.404                6.31              0.527                      ok            True                  False
  CHTR           96.43               28            2.03              2.62        182.79                65.47         0.540          pass              0.645             23.7                           0.293               12.59              0.478                      ok            True                  False
  SOXL           57.69               26            7.59              2.40         44.24               284.77         0.789          pass              0.234             16.2                           0.196               25.40              3.022                      ok           False                  False
  DRAM           66.67               33            1.35              0.40         41.79               119.20         0.691          pass              0.293             23.6                           0.198                4.64              0.580                      ok           False                  False
  MPWR           65.22               23            2.80             30.18       1524.73               117.48         0.674          pass              0.177              7.6                           0.143               14.33              1.636                      ok           False                  False
  PCAR          100.00               12            0.14              0.11        103.56                32.89         0.661          pass              0.712             77.6                           0.465               -5.53             -0.717 downtrend_blocked_slope           False                  False
    MU           68.57               35            1.64              9.26        802.40               127.80         0.661          pass              0.372             46.5                           0.346               16.96              2.030                      ok           False                  False
  MCHP           71.43               21            2.26              1.02         64.07                86.35         0.648          pass              0.201             20.9                           0.204                4.12              0.673                      ok           False                  False
    ZS           78.57               42            0.47              0.93        284.05                96.09         0.627          pass              0.484             73.8                           0.465                3.39              0.053                      ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              detail
2026-12-21T11:30:06.642658-05:00 early_entry_1130 early_entry_shadow {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.69, "early_entry_score": 0.848, "early_reclaim_pct": 68.4, "entry_ask": 19.0, "entry_bid": 16.3, "entry_mode": "early", "entry_option_price": 17.65, "hypothetical_budget": 34939.95, "hypothetical_contracts": 19, "matched_signals": 37, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 15.3, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.611, "shadow_only": true, "success_rate": 94.59, "ticker": "ADI", "timing_score": 0.731, "top_candidates": [{"current_drop_pct": 0.69, "early_entry_score": 0.848, "early_reclaim_pct": 68.4, "matched_signals": 37, "recovery_stability_score": 0.611, "success_rate": 94.59, "ticker": "ADI", "timing_score": 0.731, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T11:25:05.423607-05:00 early_entry_1125 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T11:20:07.000572-05:00 early_entry_1120 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T11:15:06.222454-05:00 early_entry_1115 early_entry_shadow   {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.83, "early_entry_score": 0.807, "early_reclaim_pct": 62.0, "entry_ask": 19.0, "entry_bid": 16.3, "entry_mode": "early", "entry_option_price": 17.65, "hypothetical_budget": 34939.95, "hypothetical_contracts": 19, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 15.3, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.62, "shadow_only": true, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.734, "top_candidates": [{"current_drop_pct": 0.83, "early_entry_score": 0.807, "early_reclaim_pct": 62.0, "matched_signals": 35, "recovery_stability_score": 0.62, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.734, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T11:10:07.259153-05:00 early_entry_1110 early_entry_shadow {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.83, "early_entry_score": 0.807, "early_reclaim_pct": 61.9, "entry_ask": 19.0, "entry_bid": 16.2, "entry_mode": "early", "entry_option_price": 17.6, "hypothetical_budget": 34939.95, "hypothetical_contracts": 19, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 15.91, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.662, "shadow_only": true, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.734, "top_candidates": [{"current_drop_pct": 0.83, "early_entry_score": 0.807, "early_reclaim_pct": 61.9, "matched_signals": 35, "recovery_stability_score": 0.662, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.734, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T11:05:05.132302-05:00 early_entry_1105 early_entry_shadow   {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.6, "early_entry_score": 0.871, "early_reclaim_pct": 72.8, "entry_ask": 19.0, "entry_bid": 16.0, "entry_mode": "early", "entry_option_price": 17.5, "hypothetical_budget": 34939.95, "hypothetical_contracts": 19, "matched_signals": 38, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 17.14, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.753, "shadow_only": true, "success_rate": 94.74, "ticker": "ADI", "timing_score": 0.731, "top_candidates": [{"current_drop_pct": 0.6, "early_entry_score": 0.871, "early_reclaim_pct": 72.8, "matched_signals": 38, "recovery_stability_score": 0.753, "success_rate": 94.74, "ticker": "ADI", "timing_score": 0.731, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T11:00:06.456986-05:00 early_entry_1100 early_entry_shadow {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.84, "early_entry_score": 0.806, "early_reclaim_pct": 61.6, "entry_ask": 19.0, "entry_bid": 16.0, "entry_mode": "early", "entry_option_price": 17.5, "hypothetical_budget": 34939.95, "hypothetical_contracts": 19, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 17.14, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.702, "shadow_only": true, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.734, "top_candidates": [{"current_drop_pct": 0.84, "early_entry_score": 0.806, "early_reclaim_pct": 61.6, "matched_signals": 35, "recovery_stability_score": 0.702, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.734, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T10:55:06.031536-05:00 early_entry_1055 early_entry_shadow {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.65, "early_entry_score": 0.864, "early_reclaim_pct": 70.5, "entry_ask": 18.6, "entry_bid": 16.0, "entry_mode": "early", "entry_option_price": 17.3, "hypothetical_budget": 34939.95, "hypothetical_contracts": 20, "matched_signals": 38, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 15.03, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.788, "shadow_only": true, "success_rate": 94.74, "ticker": "ADI", "timing_score": 0.728, "top_candidates": [{"current_drop_pct": 0.65, "early_entry_score": 0.864, "early_reclaim_pct": 70.5, "matched_signals": 38, "recovery_stability_score": 0.788, "success_rate": 94.74, "ticker": "ADI", "timing_score": 0.728, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T10:50:05.576051-05:00 early_entry_1050 early_entry_shadow {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.65, "early_entry_score": 0.863, "early_reclaim_pct": 70.2, "entry_ask": 18.6, "entry_bid": 16.0, "entry_mode": "early", "entry_option_price": 17.3, "hypothetical_budget": 34939.95, "hypothetical_contracts": 20, "matched_signals": 38, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 15.03, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.808, "shadow_only": true, "success_rate": 94.74, "ticker": "ADI", "timing_score": 0.728, "top_candidates": [{"current_drop_pct": 0.65, "early_entry_score": 0.863, "early_reclaim_pct": 70.2, "matched_signals": 38, "recovery_stability_score": 0.808, "success_rate": 94.74, "ticker": "ADI", "timing_score": 0.728, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T10:45:05.217059-05:00 early_entry_1045 early_entry_shadow {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.76, "early_entry_score": 0.828, "early_reclaim_pct": 65.4, "entry_ask": 18.6, "entry_bid": 15.8, "entry_mode": "early", "entry_option_price": 17.2, "hypothetical_budget": 34939.95, "hypothetical_contracts": 20, "matched_signals": 36, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 16.28, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.796, "shadow_only": true, "success_rate": 94.44, "ticker": "ADI", "timing_score": 0.733, "top_candidates": [{"current_drop_pct": 0.76, "early_entry_score": 0.828, "early_reclaim_pct": 65.4, "matched_signals": 36, "recovery_stability_score": 0.796, "success_rate": 94.44, "ticker": "ADI", "timing_score": 0.733, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261221113006)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261221113006)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261221113006)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261221113006)

</details>
