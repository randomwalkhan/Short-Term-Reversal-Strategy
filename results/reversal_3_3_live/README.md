# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-04 11:45:06 EST`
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
   TXN           80.00               10            3.21              6.62        291.79                88.12         0.633          pass              0.153             30.1                           0.572               -0.20              0.621                  ok            True                  False
  CRWD           82.14               28            1.75              3.33        270.19                87.35         0.585          pass              0.395             53.0                           0.406                9.61              1.687                  ok            True                  False
  QCOM           88.00               25            1.71              2.02        168.16                73.82         0.573          pass              0.560             63.3                           0.757                3.12              0.689                  ok            True                  False
  AMZN           83.33               18            1.86              3.38        257.33                40.37         0.526          pass              0.270             25.2                           0.513               -1.33              0.310                  ok            True                  False
   BKR           80.00               25            1.25              0.43         49.22                43.55         0.503          pass              0.279             42.9                           0.537                4.54              0.906                  ok            True                  False
   CEG           80.00               10            4.40              8.12        260.02                64.67         0.501          pass              0.106             18.8                           0.487               -0.05              0.557                  ok            True                  False
   ADI           76.92               13            2.79              7.14        362.83               108.26         0.719          pass              0.213             40.5                           0.623               -5.76              0.080                  ok           False                  False
    ZS           76.92               26            2.10              4.46        300.84                96.13         0.622          pass              0.268             33.1                           0.357               44.08              3.963                  ok           False                  False
  UPRO           66.67               12            3.36              3.00        126.41                93.65         0.622          pass              0.135             19.9                           0.408                4.69              1.283                  ok           False                  False
    MU           59.09               22            4.49             23.93        750.84               140.27         0.610          pass              0.256             38.4                           0.614                5.28              1.576                  ok           False                  False
  DRAM           57.89               19            5.16              1.61         43.88               138.07         0.588          pass              0.221             34.1                           0.594                9.99              2.115                  ok           False                  False
 GOOGL           73.68               19            1.38              2.83        290.50                46.03         0.562          pass              0.264             49.2                           0.548                5.51              0.882                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    detail
2026-12-04T11:45:06.089632-05:00 early_entry_1145 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T11:40:05.874547-05:00 early_entry_1140 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T11:35:06.364038-05:00 early_entry_1135 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T11:30:06.079092-05:00 early_entry_1130 early_entry_shadow {"contract_symbol": "ODFL270115C00185000", "current_drop_pct": 0.64, "early_entry_score": 0.757, "early_reclaim_pct": 65.5, "entry_ask": 8.9, "entry_bid": 7.6, "entry_mode": "early", "entry_option_price": 8.25, "hypothetical_budget": 49802.15, "hypothetical_contracts": 60, "matched_signals": 32, "option_liquidity_status": "wide_spread", "option_open_interest": 455.0, "option_spread_pct": 15.76, "option_volume": 21.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.608, "shadow_only": true, "success_rate": 93.75, "ticker": "ODFL", "timing_score": 0.472, "top_candidates": [{"current_drop_pct": 0.64, "early_entry_score": 0.757, "early_reclaim_pct": 65.5, "matched_signals": 32, "recovery_stability_score": 0.608, "success_rate": 93.75, "ticker": "ODFL", "timing_score": 0.472, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-04T11:25:06.453705-05:00 early_entry_1125 early_entry_shadow   {"contract_symbol": "ODFL270115C00185000", "current_drop_pct": 0.68, "early_entry_score": 0.751, "early_reclaim_pct": 63.5, "entry_ask": 8.9, "entry_bid": 7.6, "entry_mode": "early", "entry_option_price": 8.25, "hypothetical_budget": 49802.15, "hypothetical_contracts": 60, "matched_signals": 32, "option_liquidity_status": "wide_spread", "option_open_interest": 455.0, "option_spread_pct": 15.76, "option_volume": 21.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.587, "shadow_only": true, "success_rate": 93.75, "ticker": "ODFL", "timing_score": 0.47, "top_candidates": [{"current_drop_pct": 0.68, "early_entry_score": 0.751, "early_reclaim_pct": 63.5, "matched_signals": 32, "recovery_stability_score": 0.587, "success_rate": 93.75, "ticker": "ODFL", "timing_score": 0.47, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-04T11:20:06.273078-05:00 early_entry_1120 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T11:15:04.055986-05:00 early_entry_1115 early_entry_shadow    {"contract_symbol": "ODFL270115C00185000", "current_drop_pct": 0.65, "early_entry_score": 0.756, "early_reclaim_pct": 65.1, "entry_ask": 9.5, "entry_bid": 7.0, "entry_mode": "early", "entry_option_price": 8.25, "hypothetical_budget": 49802.15, "hypothetical_contracts": 60, "matched_signals": 32, "option_liquidity_status": "wide_spread", "option_open_interest": 455.0, "option_spread_pct": 30.3, "option_volume": 21.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.67, "shadow_only": true, "success_rate": 93.75, "ticker": "ODFL", "timing_score": 0.471, "top_candidates": [{"current_drop_pct": 0.65, "early_entry_score": 0.756, "early_reclaim_pct": 65.1, "matched_signals": 32, "recovery_stability_score": 0.67, "success_rate": 93.75, "ticker": "ODFL", "timing_score": 0.471, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-04T11:10:06.713206-05:00 early_entry_1110 early_entry_shadow      {"contract_symbol": "ODFL270115C00185000", "current_drop_pct": 0.67, "early_entry_score": 0.752, "early_reclaim_pct": 63.8, "entry_ask": 9.5, "entry_bid": 7.0, "entry_mode": "early", "entry_option_price": 8.25, "hypothetical_budget": 49802.15, "hypothetical_contracts": 60, "matched_signals": 32, "option_liquidity_status": "wide_spread", "option_open_interest": 455.0, "option_spread_pct": 30.3, "option_volume": 21.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.66, "shadow_only": true, "success_rate": 93.75, "ticker": "ODFL", "timing_score": 0.47, "top_candidates": [{"current_drop_pct": 0.67, "early_entry_score": 0.752, "early_reclaim_pct": 63.8, "matched_signals": 32, "recovery_stability_score": 0.66, "success_rate": 93.75, "ticker": "ODFL", "timing_score": 0.47, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-04T11:05:06.191749-05:00 early_entry_1105 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T11:00:06.092447-05:00 early_entry_1100 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261204114506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261204114506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261204114506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261204114506)

</details>
