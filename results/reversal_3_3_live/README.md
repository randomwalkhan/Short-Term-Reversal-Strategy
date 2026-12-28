# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-28 12:10:05 EST`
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
  PANW           82.05               39            0.50              1.76        500.20                65.08         0.599          pass              0.532             74.6                           0.647               13.33              1.651                  ok            True                  False
  QCOM           84.62               26            1.60              1.85        164.07                61.61         0.578          pass              0.352             21.4                           0.429                4.22              0.929                  ok            True                  False
   APP           93.94               33            1.28              4.54        503.71                61.43         0.563          pass              0.739             52.5                           0.509               11.29              1.714                  ok            True                  False
  CSCO           80.00               35            0.69              0.64        132.95                39.42         0.513          pass              0.305             29.2                           0.461               12.53              1.420                  ok            True                  False
  SOXL           62.50               32            2.89              0.78         38.43               198.16         0.817          pass              0.426             66.0                           0.701               11.62              2.213                  ok           False                  False
  PCAR          100.00               13            0.14              0.11        107.48                29.92         0.682          pass              0.727             79.7                           0.484                2.07              0.402                  ok           False                  False
   STX           71.43               42            0.18              0.74        600.71                88.40         0.640          pass              0.551             95.8                           0.846               17.90              1.750                  ok           False                  False
  MPWR           71.43               35            0.71              7.17       1432.20                87.22         0.636          pass              0.459             76.3                           0.736                4.69              0.982                  ok           False                  False
  MCHP           84.21               38            0.19              0.09         67.26                67.55         0.630          pass              0.631             89.6                           0.840               12.90              1.841                  ok           False                  False
    ZS           80.49               41            0.44              0.89        289.04                75.75         0.628          pass              0.518             80.6                           0.790               11.69              1.463                  ok           False                  False
  AVGO           79.41               34            0.05              0.13        398.33                57.93         0.626          pass              0.514             97.3                           0.836               13.72              1.616                  ok           False                  False
  CRWD           78.95               38            0.79              1.44        259.02                74.31         0.614          pass              0.459             70.3                           0.783               11.32              1.445                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    detail
2026-12-28T12:00:05.366292-05:00 early_entry_1200 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T11:55:06.371538-05:00 early_entry_1155 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T11:50:04.392383-05:00 early_entry_1150 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T11:45:01.361799-05:00 early_entry_1145 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T11:40:05.915456-05:00 early_entry_1140 early_entry_shadow                                         {"contract_symbol": "TXN270129C00280000", "current_drop_pct": 0.6, "early_entry_score": 0.729, "early_reclaim_pct": 66.6, "entry_ask": 24.2, "entry_bid": 21.5, "entry_mode": "early", "entry_option_price": 22.85, "hypothetical_budget": 34584.45, "hypothetical_contracts": 15, "matched_signals": 35, "option_liquidity_status": "ok", "option_open_interest": 282.0, "option_spread_pct": 11.82, "option_volume": 38.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.59, "shadow_only": true, "success_rate": 91.43, "ticker": "TXN", "timing_score": 0.573, "top_candidates": [{"current_drop_pct": 0.6, "early_entry_score": 0.729, "early_reclaim_pct": 66.6, "matched_signals": 35, "recovery_stability_score": 0.59, "success_rate": 91.43, "ticker": "TXN", "timing_score": 0.573, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-28T11:35:06.366656-05:00 early_entry_1135 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T11:30:03.403950-05:00 early_entry_1130 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T11:25:06.435092-05:00 early_entry_1125 early_entry_shadow {"contract_symbol": "ADI270129C00355000", "current_drop_pct": 0.51, "early_entry_score": 0.841, "early_reclaim_pct": 68.3, "entry_ask": 20.7, "entry_bid": 17.6, "entry_mode": "early", "entry_option_price": 19.15, "hypothetical_budget": 34584.45, "hypothetical_contracts": 18, "matched_signals": 38, "option_liquidity_status": "low_open_interest,wide_spread", "option_open_interest": 0.0, "option_spread_pct": 16.19, "option_volume": 24.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.639, "shadow_only": true, "success_rate": 94.74, "ticker": "ADI", "timing_score": 0.564, "top_candidates": [{"current_drop_pct": 0.51, "early_entry_score": 0.841, "early_reclaim_pct": 68.3, "matched_signals": 38, "recovery_stability_score": 0.639, "success_rate": 94.74, "ticker": "ADI", "timing_score": 0.564, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-28T11:20:05.736092-05:00 early_entry_1120 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T11:15:04.423695-05:00 early_entry_1115 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261228121005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261228121005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261228121005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261228121005)

</details>
