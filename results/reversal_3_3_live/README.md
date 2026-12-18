# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-18 10:25:06 EST`
Last processed slot: `manage_1030`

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

- Cash: `$73,151.15`
- Equity: `$73,151.15`
- Realized PnL: `$63,151.15`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-18)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
   ADI           94.29               35            0.90              2.28        361.88               102.70         0.750          pass              0.798             58.5                           0.495                3.04              0.265                  ok            True                  False
   TXN           91.43               35            0.67              1.37        290.29                85.43         0.691          pass              0.752             70.5                           0.704                2.39              0.094                  ok            True                   True
  MCHP           80.65               31            0.99              0.44         63.41                86.75         0.682          pass              0.412             62.0                           0.628                0.75              0.108                  ok            True                  False
  NXPI           90.00               30            1.17              2.24        271.80                79.09         0.667          pass              0.574             35.8                           0.443                0.76              0.045                  ok            True                  False
  QCOM           82.76               29            1.49              1.76        167.26                76.04         0.626          pass              0.363             33.2                           0.378                2.18              0.179                  ok            True                  False
  SOXL           60.00               25            7.83              2.47         44.04               286.31         0.880          pass              0.264             25.3                           0.274                8.82              1.423                  ok           False                  False
  NVDA           62.50               32            1.34              1.29        137.22               134.01         0.796          pass              0.357             43.7                           0.349               -2.07             -0.261                  ok           False                  False
  MPWR           65.22               23            3.14             33.88       1525.45               117.65         0.691          pass              0.216             20.2                           0.226               11.33              1.146                  ok           False                  False
  KLAC           72.73               33            1.76              1.87        150.50                96.62         0.653          pass              0.354             45.0                           0.364                2.05              0.243                  ok           False                  False
  AVGO           74.29               35            0.57              1.55        388.38                78.61         0.634          pass              0.445             71.7                           0.547               21.96              2.373                  ok           False                  False
  MRVL           73.33               30            3.06              3.78        175.06               110.35         0.621          pass              0.271             25.1                           0.239               12.75              1.400                  ok           False                  False
  ASML           75.00               40            0.03              0.26       1396.09                62.72         0.603          pass              0.552             97.1                           0.663                5.48              0.374                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                detail
2026-12-18T10:25:06.109539-05:00 early_entry_1025 early_entry_shadow {"contract_symbol": "TXN270122C00290000", "current_drop_pct": 0.67, "early_entry_score": 0.752, "early_reclaim_pct": 70.5, "entry_ask": 15.5, "entry_bid": 13.15, "entry_mode": "early", "entry_option_price": 14.325, "hypothetical_budget": 36575.58, "hypothetical_contracts": 25, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 0.0, "option_spread_pct": 16.4, "option_volume": 12.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.704, "shadow_only": true, "success_rate": 91.43, "ticker": "TXN", "timing_score": 0.691, "top_candidates": [{"current_drop_pct": 0.67, "early_entry_score": 0.752, "early_reclaim_pct": 70.5, "matched_signals": 35, "recovery_stability_score": 0.704, "success_rate": 91.43, "ticker": "TXN", "timing_score": 0.691, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-18T10:20:05.484194-05:00 early_entry_1020 early_entry_shadow   {"contract_symbol": "TXN270122C00290000", "current_drop_pct": 0.83, "early_entry_score": 0.691, "early_reclaim_pct": 63.6, "entry_ask": 15.5, "entry_bid": 13.15, "entry_mode": "early", "entry_option_price": 14.325, "hypothetical_budget": 36575.58, "hypothetical_contracts": 25, "matched_signals": 32, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 0.0, "option_spread_pct": 16.4, "option_volume": 12.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.58, "shadow_only": true, "success_rate": 90.62, "ticker": "TXN", "timing_score": 0.698, "top_candidates": [{"current_drop_pct": 0.83, "early_entry_score": 0.691, "early_reclaim_pct": 63.6, "matched_signals": 32, "recovery_stability_score": 0.58, "success_rate": 90.62, "ticker": "TXN", "timing_score": 0.698, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-18T10:15:05.758311-05:00 early_entry_1015 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T10:10:05.624143-05:00 early_entry_1010 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T10:05:06.365287-05:00 early_entry_1005 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T10:00:05.751629-05:00 early_entry_1000 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T09:20:06.696773-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {'saved': 91, 'empty': 2}
2026-12-17T15:10:06.298420-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       {"reason": "already_processed"}
2026-12-17T15:05:05.204367-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       {"reason": "already_processed"}
2026-12-17T15:00:06.268677-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       {"reason": "already_processed"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261218102506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261218102506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261218102506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261218102506)

</details>
