# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-28 10:20:04 EST`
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

- Cash: `$69,168.90`
- Equity: `$69,168.90`
- Realized PnL: `$59,168.90`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-28)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  MCHP           81.82               33            0.59              0.28         67.18                67.55         0.632          pass              0.465             66.7                           0.732               12.44              1.822                  ok            True                  False
  QCOM           85.29               34            0.69              0.80        164.52                61.61         0.593          pass              0.537             58.7                           0.681                5.18              0.971                  ok            True                  False
   APP           94.74               38            0.71              2.52        504.57                61.43         0.572          pass              0.858             73.6                           0.812               11.93              1.740                  ok            True                   True
  SOXL           66.67               36            1.43              0.39         38.60               198.16         0.856          pass              0.508             83.1                           0.937               13.30              2.280                  ok           False                  False
  PCAR          100.00               14            0.11              0.08        107.50                29.92         0.680          pass              0.750             85.0                           0.616                2.11              0.404                  ok           False                  False
   STX           71.43               42            0.13              0.54        600.80                88.40         0.643          pass              0.555             96.9                           0.865               17.96              1.752                  ok           False                  False
  MPWR           72.22               36            0.59              5.97       1432.71                87.22         0.638          pass              0.478             80.3                           0.806                4.81              0.987                  ok           False                  False
  AVGO           79.41               34            0.02              0.05        398.36                57.93         0.628          pass              0.520             98.9                           0.855               13.75              1.617                  ok           False                  False
    ZS           80.49               41            0.46              0.94        289.02                75.75         0.627          pass              0.514             79.6                           0.849               11.67              1.462                  ok           False                  False
  CRWD           79.49               39            0.63              1.15        259.15                74.31         0.619          pass              0.484             76.3                           0.772               11.50              1.452                  ok           False                  False
  UPRO           71.43               28            1.14              1.01        126.39                63.71         0.613          pass              0.324             47.5                           0.706               14.27              2.107                  ok           False                  False
   WDC           78.95               38            1.03              2.60        358.66                82.52         0.606          pass              0.470             74.3                           0.757               17.17              1.585                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      detail
2026-12-28T10:20:04.545675-05:00 early_entry_1020 early_entry_shadow {"contract_symbol": "APP270219C00520000", "current_drop_pct": 0.71, "early_entry_score": 0.858, "early_reclaim_pct": 73.6, "entry_ask": 46.0, "entry_bid": 40.7, "entry_mode": "early", "entry_option_price": 43.35, "hypothetical_budget": 34584.45, "hypothetical_contracts": 7, "matched_signals": 38, "option_liquidity_status": "ok", "option_open_interest": 269.0, "option_spread_pct": 12.23, "option_volume": 59.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.812, "shadow_only": true, "success_rate": 94.74, "ticker": "APP", "timing_score": 0.572, "top_candidates": [{"current_drop_pct": 0.71, "early_entry_score": 0.858, "early_reclaim_pct": 73.6, "matched_signals": 38, "recovery_stability_score": 0.812, "success_rate": 94.74, "ticker": "APP", "timing_score": 0.572, "trend_health_status": "ok"}, {"current_drop_pct": 0.57, "early_entry_score": 0.75, "early_reclaim_pct": 74.2, "matched_signals": 42, "recovery_stability_score": 0.8, "success_rate": 90.48, "ticker": "DASH", "timing_score": 0.482, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-28T10:15:05.430201-05:00 early_entry_1015 early_entry_shadow                                                                                                                                                                                                                        {"contract_symbol": "APP270219C00500000", "current_drop_pct": 0.94, "early_entry_score": 0.831, "early_reclaim_pct": 65.2, "entry_ask": 52.1, "entry_bid": 49.3, "entry_mode": "early", "entry_option_price": 50.7, "hypothetical_budget": 34584.45, "hypothetical_contracts": 6, "matched_signals": 38, "option_liquidity_status": "low_volume", "option_open_interest": 908.0, "option_spread_pct": 5.52, "option_volume": 2.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.749, "shadow_only": true, "success_rate": 94.74, "ticker": "APP", "timing_score": 0.556, "top_candidates": [{"current_drop_pct": 0.94, "early_entry_score": 0.831, "early_reclaim_pct": 65.2, "matched_signals": 38, "recovery_stability_score": 0.749, "success_rate": 94.74, "ticker": "APP", "timing_score": 0.556, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-28T10:10:04.419529-05:00 early_entry_1010 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T10:05:05.397709-05:00 early_entry_1005 early_entry_shadow                                                                                                                                                                                                                                     {"contract_symbol": "TXN270219C00290000", "current_drop_pct": 0.66, "early_entry_score": 0.718, "early_reclaim_pct": 63.2, "entry_ask": 22.1, "entry_bid": 19.75, "entry_mode": "early", "entry_option_price": 20.925, "hypothetical_budget": 34584.45, "hypothetical_contracts": 16, "matched_signals": 35, "option_liquidity_status": "ok", "option_open_interest": 309.0, "option_spread_pct": 11.23, "option_volume": 62.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.609, "shadow_only": true, "success_rate": 91.43, "ticker": "TXN", "timing_score": 0.569, "top_candidates": [{"current_drop_pct": 0.66, "early_entry_score": 0.718, "early_reclaim_pct": 63.2, "matched_signals": 35, "recovery_stability_score": 0.609, "success_rate": 91.43, "ticker": "TXN", "timing_score": 0.569, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-28T10:00:05.372928-05:00 early_entry_1000 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T09:20:04.352619-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   {'saved': 91, 'empty': 2}
2026-12-25T14:25:04.271107-05:00      manage_1430       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"reason": "already_processed"}
2026-12-25T14:20:05.352649-05:00      manage_1430      market_closed                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 {"holiday_name": "Christmas Day", "reason": "nyse_holiday"}
2026-12-25T14:15:06.426214-05:00           manual      market_closed                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 {"holiday_name": "Christmas Day", "reason": "nyse_holiday"}
2026-12-25T14:10:05.847124-05:00      manage_1400       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"reason": "already_processed"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261228102004)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261228102004)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261228102004)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261228102004)

</details>
