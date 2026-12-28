# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-28 11:55:06 EST`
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
  PANW           81.08               37            0.63              2.20        500.01                65.08         0.602          pass              0.474             68.2                           0.605               13.18              1.645                  ok            True                  False
  QCOM           85.19               27            1.56              1.81        164.09                61.61         0.575          pass              0.379             23.2                           0.452                4.26              0.931                  ok            True                  False
   APP           94.12               34            1.25              4.43        503.75                61.43         0.559          pass              0.753             53.6                           0.389               11.32              1.715                  ok            True                  False
  SOXL           62.50               32            2.42              0.66         38.49               198.16         0.834          pass              0.445             71.5                           0.833               12.16              2.234                  ok           False                  False
  PCAR          100.00               14            0.07              0.06        107.51                29.92         0.681          pass              0.763             89.5                           0.690                2.14              0.405                  ok           False                  False
   STX           71.43               42            0.14              0.61        600.77                88.40         0.642          pass              0.554             96.5                           0.850               17.94              1.752                  ok           False                  False
  MPWR           71.43               35            0.77              7.77       1431.94                87.22         0.632          pass              0.453             74.3                           0.705                4.63              0.979                  ok           False                  False
  MCHP           84.21               38            0.27              0.13         67.24                67.55         0.625          pass              0.615             84.6                           0.865               12.80              1.837                  ok           False                  False
    ZS           79.49               39            0.66              1.33        288.85                75.75         0.625          pass              0.469             71.0                           0.642               11.45              1.453                  ok           False                  False
  AVGO           78.79               33            0.18              0.50        398.16                57.93         0.623          pass              0.483             89.1                           0.791               13.57              1.610                  ok           False                  False
  FTNT           85.71               42            0.26              0.37        201.98                66.82         0.613          pass              0.659             81.8                           0.758               16.46              2.065                  ok           False                  False
  UPRO           71.43               28            1.16              1.03        126.38                63.71         0.611          pass              0.320             46.4                           0.667               14.24              2.106                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    detail
2026-12-28T11:55:06.371538-05:00 early_entry_1155 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T11:50:04.392383-05:00 early_entry_1150 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T11:45:01.361799-05:00 early_entry_1145 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T11:40:05.915456-05:00 early_entry_1140 early_entry_shadow                                         {"contract_symbol": "TXN270129C00280000", "current_drop_pct": 0.6, "early_entry_score": 0.729, "early_reclaim_pct": 66.6, "entry_ask": 24.2, "entry_bid": 21.5, "entry_mode": "early", "entry_option_price": 22.85, "hypothetical_budget": 34584.45, "hypothetical_contracts": 15, "matched_signals": 35, "option_liquidity_status": "ok", "option_open_interest": 282.0, "option_spread_pct": 11.82, "option_volume": 38.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.59, "shadow_only": true, "success_rate": 91.43, "ticker": "TXN", "timing_score": 0.573, "top_candidates": [{"current_drop_pct": 0.6, "early_entry_score": 0.729, "early_reclaim_pct": 66.6, "matched_signals": 35, "recovery_stability_score": 0.59, "success_rate": 91.43, "ticker": "TXN", "timing_score": 0.573, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-28T11:35:06.366656-05:00 early_entry_1135 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T11:30:03.403950-05:00 early_entry_1130 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T11:25:06.435092-05:00 early_entry_1125 early_entry_shadow {"contract_symbol": "ADI270129C00355000", "current_drop_pct": 0.51, "early_entry_score": 0.841, "early_reclaim_pct": 68.3, "entry_ask": 20.7, "entry_bid": 17.6, "entry_mode": "early", "entry_option_price": 19.15, "hypothetical_budget": 34584.45, "hypothetical_contracts": 18, "matched_signals": 38, "option_liquidity_status": "low_open_interest,wide_spread", "option_open_interest": 0.0, "option_spread_pct": 16.19, "option_volume": 24.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.639, "shadow_only": true, "success_rate": 94.74, "ticker": "ADI", "timing_score": 0.564, "top_candidates": [{"current_drop_pct": 0.51, "early_entry_score": 0.841, "early_reclaim_pct": 68.3, "matched_signals": 38, "recovery_stability_score": 0.639, "success_rate": 94.74, "ticker": "ADI", "timing_score": 0.564, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-28T11:20:05.736092-05:00 early_entry_1120 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T11:15:04.423695-05:00 early_entry_1115 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T11:10:02.499700-05:00 early_entry_1110 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261228115506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261228115506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261228115506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261228115506)

</details>
