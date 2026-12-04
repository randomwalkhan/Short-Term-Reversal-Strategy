# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-04 12:55:06 EST`
Last processed slot: `manage_1300`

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
   ADI           80.00               15            2.45              6.29        363.20               108.26         0.727          pass              0.249             47.6                           0.499               -5.44              0.096                  ok            True                  False
   TXN           80.00               10            2.97              6.13        292.00                88.12         0.647          pass              0.170             35.1                           0.388                0.04              0.632                  ok            True                  False
  QCOM           82.35               17            2.30              2.72        167.86                73.82         0.583          pass              0.319             50.5                           0.392                2.50              0.661                  ok            True                  False
  PANW           84.21               38            0.71              2.29        460.93                86.68         0.573          pass              0.596             79.9                           0.438               26.79              2.857                  ok            True                  False
  GOOG           83.33               18            1.72              3.47        286.25                43.32         0.548          pass              0.296             32.9                           0.206                4.34              0.787                  ok            True                  False
  MPWR           80.00               10            6.83             69.72       1428.21               126.00         0.546          pass              0.138             27.9                           0.427                4.83              1.595                  ok            True                  False
  NXPI           83.33               12            3.62              7.27        283.70                72.35         0.519          pass              0.250             32.0                           0.393                9.80              1.500                  ok            True                  False
  ODFL           95.24               21            1.32              1.71        184.70                37.34         0.504          pass              0.612             29.3                           0.286                5.44              0.949                  ok            True                  False
   BKR           82.14               28            1.01              0.35         49.26                43.55         0.500          pass              0.389             53.9                           0.602                4.80              0.917                  ok            True                  False
    ZS           76.47               17            3.01              6.37        300.02                96.13         0.625          pass              0.131              7.4                           0.191               42.75              3.921                  ok           False                  False
    MU           55.00               20            4.76             25.34        750.24               140.27         0.603          pass              0.231             34.7                           0.289                4.99              1.563                  ok           False                  False
  UPRO           72.73               11            3.98              3.56        126.18                93.65         0.597          pass              0.091              8.1                           0.145                4.01              1.254                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    detail
2026-12-04T12:00:06.182518-05:00 early_entry_1200 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T11:55:06.970204-05:00 early_entry_1155 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T11:50:04.123928-05:00 early_entry_1150 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T11:45:06.089632-05:00 early_entry_1145 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T11:40:05.874547-05:00 early_entry_1140 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T11:35:06.364038-05:00 early_entry_1135 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T11:30:06.079092-05:00 early_entry_1130 early_entry_shadow {"contract_symbol": "ODFL270115C00185000", "current_drop_pct": 0.64, "early_entry_score": 0.757, "early_reclaim_pct": 65.5, "entry_ask": 8.9, "entry_bid": 7.6, "entry_mode": "early", "entry_option_price": 8.25, "hypothetical_budget": 49802.15, "hypothetical_contracts": 60, "matched_signals": 32, "option_liquidity_status": "wide_spread", "option_open_interest": 455.0, "option_spread_pct": 15.76, "option_volume": 21.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.608, "shadow_only": true, "success_rate": 93.75, "ticker": "ODFL", "timing_score": 0.472, "top_candidates": [{"current_drop_pct": 0.64, "early_entry_score": 0.757, "early_reclaim_pct": 65.5, "matched_signals": 32, "recovery_stability_score": 0.608, "success_rate": 93.75, "ticker": "ODFL", "timing_score": 0.472, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-04T11:25:06.453705-05:00 early_entry_1125 early_entry_shadow   {"contract_symbol": "ODFL270115C00185000", "current_drop_pct": 0.68, "early_entry_score": 0.751, "early_reclaim_pct": 63.5, "entry_ask": 8.9, "entry_bid": 7.6, "entry_mode": "early", "entry_option_price": 8.25, "hypothetical_budget": 49802.15, "hypothetical_contracts": 60, "matched_signals": 32, "option_liquidity_status": "wide_spread", "option_open_interest": 455.0, "option_spread_pct": 15.76, "option_volume": 21.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.587, "shadow_only": true, "success_rate": 93.75, "ticker": "ODFL", "timing_score": 0.47, "top_candidates": [{"current_drop_pct": 0.68, "early_entry_score": 0.751, "early_reclaim_pct": 63.5, "matched_signals": 32, "recovery_stability_score": 0.587, "success_rate": 93.75, "ticker": "ODFL", "timing_score": 0.47, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-04T11:20:06.273078-05:00 early_entry_1120 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T11:15:04.055986-05:00 early_entry_1115 early_entry_shadow    {"contract_symbol": "ODFL270115C00185000", "current_drop_pct": 0.65, "early_entry_score": 0.756, "early_reclaim_pct": 65.1, "entry_ask": 9.5, "entry_bid": 7.0, "entry_mode": "early", "entry_option_price": 8.25, "hypothetical_budget": 49802.15, "hypothetical_contracts": 60, "matched_signals": 32, "option_liquidity_status": "wide_spread", "option_open_interest": 455.0, "option_spread_pct": 30.3, "option_volume": 21.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.67, "shadow_only": true, "success_rate": 93.75, "ticker": "ODFL", "timing_score": 0.471, "top_candidates": [{"current_drop_pct": 0.65, "early_entry_score": 0.756, "early_reclaim_pct": 65.1, "matched_signals": 32, "recovery_stability_score": 0.67, "success_rate": 93.75, "ticker": "ODFL", "timing_score": 0.471, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261204125506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261204125506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261204125506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261204125506)

</details>
