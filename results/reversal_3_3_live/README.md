# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-04 11:15:04 EST`
Last processed slot: `early_entry_1115`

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

- Cash: `$99,604.30`
- Equity: `$99,604.30`
- Realized PnL: `$89,604.30`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-04)

```text
ticker asset_type execution_mode          instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct                  exit_reason
  AMGN     option         option AMGN270115C00480000     23          2026-12-03         2026-12-04        19.25      23.625 10062.5   22.727273 take_profit_day1_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
   ADI           81.82               11            3.24              8.29        362.34               108.26         0.710          pass              0.219             31.0                           0.362               -6.20              0.059                  ok            True                  False
  CRWD           82.14               28            1.79              3.41        270.16                87.35         0.583          pass              0.391             51.9                           0.369                9.57              1.686                  ok            True                  False
  QCOM           80.00               15            2.54              3.01        167.74                73.82         0.579          pass              0.227             45.3                           0.504                2.24              0.650                  ok            True                  False
   BKR           80.00               25            1.23              0.43         49.23                43.55         0.504          pass              0.282             43.8                           0.591                4.56              0.907                  ok            True                  False
    ZS           77.78               27            1.90              4.02        301.02                96.13         0.628          pass              0.295             39.6                           0.361               44.38              3.972                  ok           False                  False
   TXN           87.50                8            3.75              7.74        291.31                88.12         0.621          pass              0.317             18.1                           0.255               -0.76              0.595                  ok           False                  False
  UPRO           66.67               12            3.41              3.05        126.39                93.65         0.619          pass              0.131             18.6                           0.346                4.63              1.281                  ok           False                  False
    MU           57.89               19            5.05             26.90        749.57               140.27         0.595          pass              0.212             30.7                           0.624                4.67              1.549                  ok           False                  False
  DRAM           61.11               18            5.43              1.69         43.84               138.07         0.582          pass              0.204             30.7                           0.615                9.68              2.102                  ok           False                  False
 GOOGL           73.68               19            1.41              2.87        290.48                46.03         0.561          pass              0.262             48.5                           0.523                5.48              0.881                  ok           False                  False
  ASML           70.59               17            2.55             24.42       1357.75                71.03         0.557          pass              0.259             52.3                           0.470               -1.69              0.062                  ok           False                  False
  MCHP           75.00                4            5.32              2.49         65.77                99.08         0.551          pass              0.077              7.3                           0.216                9.12              1.442                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   detail
2026-12-04T11:15:04.055986-05:00 early_entry_1115 early_entry_shadow   {"contract_symbol": "ODFL270115C00185000", "current_drop_pct": 0.65, "early_entry_score": 0.756, "early_reclaim_pct": 65.1, "entry_ask": 9.5, "entry_bid": 7.0, "entry_mode": "early", "entry_option_price": 8.25, "hypothetical_budget": 49802.15, "hypothetical_contracts": 60, "matched_signals": 32, "option_liquidity_status": "wide_spread", "option_open_interest": 455.0, "option_spread_pct": 30.3, "option_volume": 21.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.67, "shadow_only": true, "success_rate": 93.75, "ticker": "ODFL", "timing_score": 0.471, "top_candidates": [{"current_drop_pct": 0.65, "early_entry_score": 0.756, "early_reclaim_pct": 65.1, "matched_signals": 32, "recovery_stability_score": 0.67, "success_rate": 93.75, "ticker": "ODFL", "timing_score": 0.471, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-04T11:10:06.713206-05:00 early_entry_1110 early_entry_shadow     {"contract_symbol": "ODFL270115C00185000", "current_drop_pct": 0.67, "early_entry_score": 0.752, "early_reclaim_pct": 63.8, "entry_ask": 9.5, "entry_bid": 7.0, "entry_mode": "early", "entry_option_price": 8.25, "hypothetical_budget": 49802.15, "hypothetical_contracts": 60, "matched_signals": 32, "option_liquidity_status": "wide_spread", "option_open_interest": 455.0, "option_spread_pct": 30.3, "option_volume": 21.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.66, "shadow_only": true, "success_rate": 93.75, "ticker": "ODFL", "timing_score": 0.47, "top_candidates": [{"current_drop_pct": 0.67, "early_entry_score": 0.752, "early_reclaim_pct": 63.8, "matched_signals": 32, "recovery_stability_score": 0.66, "success_rate": 93.75, "ticker": "ODFL", "timing_score": 0.47, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-04T11:05:06.191749-05:00 early_entry_1105 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T11:00:06.092447-05:00 early_entry_1100 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T10:55:06.057388-05:00 early_entry_1055 early_entry_shadow {"contract_symbol": "ODFL270115C00185000", "current_drop_pct": 0.58, "early_entry_score": 0.778, "early_reclaim_pct": 68.7, "entry_ask": 9.5, "entry_bid": 7.0, "entry_mode": "early", "entry_option_price": 8.25, "hypothetical_budget": 49802.15, "hypothetical_contracts": 60, "matched_signals": 33, "option_liquidity_status": "wide_spread", "option_open_interest": 455.0, "option_spread_pct": 30.3, "option_volume": 21.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.705, "shadow_only": true, "success_rate": 93.94, "ticker": "ODFL", "timing_score": 0.469, "top_candidates": [{"current_drop_pct": 0.58, "early_entry_score": 0.778, "early_reclaim_pct": 68.7, "matched_signals": 33, "recovery_stability_score": 0.705, "success_rate": 93.94, "ticker": "ODFL", "timing_score": 0.469, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-04T10:50:07.018626-05:00 early_entry_1050 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T10:45:06.075798-05:00 early_entry_1045 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T10:40:03.182971-05:00 early_entry_1040 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T10:35:06.131877-05:00 early_entry_1035 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T10:30:05.203187-05:00 early_entry_1030 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261204111504)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261204111504)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261204111504)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261204111504)

</details>
