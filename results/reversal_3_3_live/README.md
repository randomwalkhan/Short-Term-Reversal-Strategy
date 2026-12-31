# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-31 12:40:06 EST`
Last processed slot: `manage_1230`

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

- Cash: `$35,520.90`
- Equity: `$69,645.90`
- Realized PnL: `$60,770.90`
- Unrealized PnL: `$-1,125.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode           instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
 CMCSA     option         option CMCSA270219C00027000       2026-12-30                   1    250     35250.0                 34125.0         1.41           1.36       27.34         27.12          bid_ask_mid                       1.36                bid_ask_mid                    True         -1125.0                  -3.19         94.12               34              0.62         30.96            33.4                  40.28                 630.0          257.0               0.04                      ok
```

## Today's Closed Trades (2026-12-31)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  DXCM           87.10               31            1.02              0.59         81.76                68.51         0.653          pass              0.458             21.1                           0.377                4.24              0.450                  ok            True                  False
   APP           92.59               27            1.67              5.80        492.65                59.28         0.571          pass              0.624             39.3                           0.544                8.62              0.760                  ok            True                  False
  NXPI           84.21               19            2.48              4.62        264.32                61.18         0.562          pass              0.228              0.0                           0.158                2.78             -0.001                  ok            True                  False
  TTWO           85.19               27            1.33              1.92        204.96                49.69         0.542          pass              0.333              9.1                           0.187                0.72              0.020                  ok            True                  False
  CHTR          100.00               35            1.18              1.48        178.56                58.31         0.539          pass              0.802             60.5                           0.639                2.74              0.385                  ok            True                   True
   ADP           93.75               16            1.19              2.67        320.36                18.84         0.534          pass              0.477              5.8                           0.238                4.20              0.532                  ok            True                  False
   ADI           92.00               25            1.80              4.47        352.65                52.68         0.534          pass              0.476              0.9                           0.175                2.64             -0.052                  ok            True                  False
 CMCSA           93.75               32            0.90              0.17         27.30                40.10         0.533          pass              0.637             23.4                           0.331                6.00              0.708                  ok            True                  False
  ORLY           81.82               11            1.74              1.09         89.31                25.25         0.530          pass              0.111              1.0                           0.183                2.66              0.469                  ok            True                  False
  VRSK           92.59               27            0.67              1.00        213.87                27.85         0.525          pass              0.567             21.9                           0.278                2.91              0.488                  ok            True                  False
   TXN           87.50               24            2.06              4.13        285.31                52.57         0.522          pass              0.345              0.0                           0.205                2.90             -0.008                  ok            True                  False
  GILD           92.86               28            0.72              0.83        164.24                26.85         0.514          pass              0.552             12.6                           0.244                5.26              0.742                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               detail
2026-12-31T12:00:06.489359-05:00 early_entry_1200 early_entry_shadow {"contract_symbol": "CHTR270219C00175000", "current_drop_pct": 1.1, "early_entry_score": 0.811, "early_reclaim_pct": 63.3, "entry_ask": 18.2, "entry_bid": 15.6, "entry_mode": "early", "entry_option_price": 16.9, "hypothetical_budget": 17760.45, "hypothetical_contracts": 10, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 56.0, "option_spread_pct": 15.38, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.688, "shadow_only": true, "success_rate": 100.0, "ticker": "CHTR", "timing_score": 0.545, "top_candidates": [{"current_drop_pct": 1.1, "early_entry_score": 0.811, "early_reclaim_pct": 63.3, "matched_signals": 35, "recovery_stability_score": 0.688, "success_rate": 100.0, "ticker": "CHTR", "timing_score": 0.545, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-31T11:55:06.476569-05:00 early_entry_1155 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:50:06.738700-05:00 early_entry_1150 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:45:06.142611-05:00 early_entry_1145 early_entry_shadow {"contract_symbol": "CHTR270219C00175000", "current_drop_pct": 1.14, "early_entry_score": 0.807, "early_reclaim_pct": 62.0, "entry_ask": 18.2, "entry_bid": 15.6, "entry_mode": "early", "entry_option_price": 16.9, "hypothetical_budget": 17760.45, "hypothetical_contracts": 10, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 56.0, "option_spread_pct": 15.38, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.71, "shadow_only": true, "success_rate": 100.0, "ticker": "CHTR", "timing_score": 0.542, "top_candidates": [{"current_drop_pct": 1.14, "early_entry_score": 0.807, "early_reclaim_pct": 62.0, "matched_signals": 35, "recovery_stability_score": 0.71, "success_rate": 100.0, "ticker": "CHTR", "timing_score": 0.542, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-31T11:40:05.485100-05:00 early_entry_1140 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:35:06.486427-05:00 early_entry_1135 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:30:04.408906-05:00 early_entry_1130 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:25:05.877798-05:00 early_entry_1125 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:20:02.215951-05:00 early_entry_1120 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:15:05.482387-05:00 early_entry_1115 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261231124006)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261231124006)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261231124006)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261231124006)

</details>
