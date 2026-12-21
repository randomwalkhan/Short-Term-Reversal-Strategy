# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-21 11:50:06 EST`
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
   ADI           93.55               31            1.05              2.71        365.99               102.76         0.743          pass              0.731             51.8                           0.433                7.08              0.763                  ok            True                  False
   TXN           86.36               22            1.83              3.84        298.26                85.65         0.671          pass              0.393             25.4                           0.247                7.33              0.648                  ok            True                  False
  NXPI           81.25               16            2.49              4.77        271.55                79.05         0.643          pass              0.204             22.1                           0.226                3.71              0.516                  ok            True                  False
  CRWD           80.00               40            0.57              1.02        254.70                86.04         0.596          pass              0.470             70.1                           0.521                3.34              0.067                  ok            True                  False
  AMGN          100.00               23            0.68              2.25        474.58                29.81         0.564          pass              0.664             40.4                           0.317               -1.86             -0.219                  ok            True                  False
 CMCSA           93.33               30            0.73              0.14         26.56                40.94         0.543          pass              0.567              8.0                           0.222                5.04             -0.107                  ok            True                  False
  CHTR           95.65               23            2.61              3.36        182.47                65.47         0.537          pass              0.559              6.1                           0.258               11.93              0.451                  ok            True                  False
  VRSK           92.59               27            0.67              0.97        206.50                28.33         0.502          pass              0.658             52.9                           0.572                1.75             -0.072                  ok            True                  False
  SOXL           60.71               28            7.38              2.34         44.27               284.77         0.791          pass              0.255             18.5                           0.268               25.69              3.032                  ok           False                  False
  DRAM           66.67               33            1.22              0.36         41.81               119.20         0.698          pass              0.316             31.1                           0.325                4.78              0.586                  ok           False                  False
  MPWR           62.50               24            2.56             27.60       1525.84               117.48         0.678          pass              0.208             15.5                           0.231               14.61              1.647                  ok           False                  False
    MU           68.57               35            1.37              7.73        803.06               127.80         0.676          pass              0.400             55.3                           0.624               17.28              2.043                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              detail
2026-12-21T11:50:06.291087-05:00 early_entry_1150 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T11:45:06.635622-05:00 early_entry_1145 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T11:40:06.448119-05:00 early_entry_1140 early_entry_shadow {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.86, "early_entry_score": 0.802, "early_reclaim_pct": 60.5, "entry_ask": 19.0, "entry_bid": 16.4, "entry_mode": "early", "entry_option_price": 17.7, "hypothetical_budget": 34939.95, "hypothetical_contracts": 19, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 14.69, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.604, "shadow_only": true, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.733, "top_candidates": [{"current_drop_pct": 0.86, "early_entry_score": 0.802, "early_reclaim_pct": 60.5, "matched_signals": 35, "recovery_stability_score": 0.604, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.733, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T11:35:06.768898-05:00 early_entry_1135 early_entry_shadow {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.85, "early_entry_score": 0.805, "early_reclaim_pct": 61.3, "entry_ask": 19.0, "entry_bid": 16.4, "entry_mode": "early", "entry_option_price": 17.7, "hypothetical_budget": 34939.95, "hypothetical_contracts": 19, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 14.69, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.581, "shadow_only": true, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.733, "top_candidates": [{"current_drop_pct": 0.85, "early_entry_score": 0.805, "early_reclaim_pct": 61.3, "matched_signals": 35, "recovery_stability_score": 0.581, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.733, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T11:30:06.642658-05:00 early_entry_1130 early_entry_shadow {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.69, "early_entry_score": 0.848, "early_reclaim_pct": 68.4, "entry_ask": 19.0, "entry_bid": 16.3, "entry_mode": "early", "entry_option_price": 17.65, "hypothetical_budget": 34939.95, "hypothetical_contracts": 19, "matched_signals": 37, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 15.3, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.611, "shadow_only": true, "success_rate": 94.59, "ticker": "ADI", "timing_score": 0.731, "top_candidates": [{"current_drop_pct": 0.69, "early_entry_score": 0.848, "early_reclaim_pct": 68.4, "matched_signals": 37, "recovery_stability_score": 0.611, "success_rate": 94.59, "ticker": "ADI", "timing_score": 0.731, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T11:25:05.423607-05:00 early_entry_1125 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T11:20:07.000572-05:00 early_entry_1120 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T11:15:06.222454-05:00 early_entry_1115 early_entry_shadow   {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.83, "early_entry_score": 0.807, "early_reclaim_pct": 62.0, "entry_ask": 19.0, "entry_bid": 16.3, "entry_mode": "early", "entry_option_price": 17.65, "hypothetical_budget": 34939.95, "hypothetical_contracts": 19, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 15.3, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.62, "shadow_only": true, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.734, "top_candidates": [{"current_drop_pct": 0.83, "early_entry_score": 0.807, "early_reclaim_pct": 62.0, "matched_signals": 35, "recovery_stability_score": 0.62, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.734, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T11:10:07.259153-05:00 early_entry_1110 early_entry_shadow {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.83, "early_entry_score": 0.807, "early_reclaim_pct": 61.9, "entry_ask": 19.0, "entry_bid": 16.2, "entry_mode": "early", "entry_option_price": 17.6, "hypothetical_budget": 34939.95, "hypothetical_contracts": 19, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 15.91, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.662, "shadow_only": true, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.734, "top_candidates": [{"current_drop_pct": 0.83, "early_entry_score": 0.807, "early_reclaim_pct": 61.9, "matched_signals": 35, "recovery_stability_score": 0.662, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.734, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T11:05:05.132302-05:00 early_entry_1105 early_entry_shadow   {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.6, "early_entry_score": 0.871, "early_reclaim_pct": 72.8, "entry_ask": 19.0, "entry_bid": 16.0, "entry_mode": "early", "entry_option_price": 17.5, "hypothetical_budget": 34939.95, "hypothetical_contracts": 19, "matched_signals": 38, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 17.14, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.753, "shadow_only": true, "success_rate": 94.74, "ticker": "ADI", "timing_score": 0.731, "top_candidates": [{"current_drop_pct": 0.6, "early_entry_score": 0.871, "early_reclaim_pct": 72.8, "matched_signals": 38, "recovery_stability_score": 0.753, "success_rate": 94.74, "ticker": "ADI", "timing_score": 0.731, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261221115006)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261221115006)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261221115006)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261221115006)

</details>
