# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-02 11:25:06 EST`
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

- Cash: `$93,945.80`
- Equity: `$93,945.80`
- Realized PnL: `$83,945.80`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-02)

```text
ticker asset_type execution_mode          instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct           exit_reason
  PANW     option         option PANW270115C00400000     16          2026-12-01         2026-12-02       30.525     27.4725 -4884.0       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
   APP           88.89               36            1.41              4.22        426.01               118.00         0.738          pass              0.610             41.8                           0.458                5.73              1.048                  ok            True                  False
  NXPI           83.33               18            2.20              4.16        268.49                65.51         0.603          pass              0.304             33.9                           0.433                4.68              0.607                  ok            True                  False
  CDNS           80.00               15            2.71              5.91        309.60                56.99         0.567          pass              0.143             17.7                           0.380               -1.07              0.154                  ok            True                  False
  PANW           84.21               38            0.93              2.59        396.46                74.71         0.565          pass              0.555             66.7                           0.477               27.35              2.097                  ok            True                  False
  TTWO           91.89               37            0.62              1.05        240.33                61.08         0.551          pass              0.744             63.8                           0.504               17.33              1.708                  ok            True                  False
   MAR          100.00               23            0.54              1.60        426.95                21.77         0.544          pass              0.714             57.5                           0.334                0.79              0.165                  ok            True                  False
  SOXL           57.14               21            8.66              2.77         44.48               318.02         0.923          pass              0.245             26.4                           0.363              -14.99             -1.345                  ok           False                  False
  DRAM           53.85               26            2.01              0.60         42.62               137.77         0.797          pass              0.332             48.4                           0.388                7.93              0.950                  ok           False                  False
    MU           69.23               39            0.68              3.46        730.10               141.08         0.786          pass              0.521             82.9                           0.497                2.00              0.229                  ok           False                  False
  NVDA           73.33               15            3.27              3.58        154.89               128.46         0.786          pass              0.199             29.0                           0.589               -2.67              0.371                  ok           False                  False
   ADI           72.73               11            2.77              7.16        366.12               106.65         0.759          pass              0.162             26.3                           0.395               -6.44             -0.742                  ok           False                  False
  UPRO           80.56               36            0.43              0.39        127.65                95.76         0.734          pass              0.471             69.8                           0.503                0.58              0.491                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              detail
2026-12-02T11:25:06.226804-05:00 early_entry_1125 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T11:20:05.331290-05:00 early_entry_1120 early_entry_shadow                  {"contract_symbol": "TTWO270115C00240000", "current_drop_pct": 0.51, "early_entry_score": 0.797, "early_reclaim_pct": 70.0, "entry_ask": 14.8, "entry_bid": 13.8, "entry_mode": "early", "entry_option_price": 14.3, "hypothetical_budget": 46972.9, "hypothetical_contracts": 32, "matched_signals": 40, "option_liquidity_status": "ok", "option_open_interest": 2058.0, "option_spread_pct": 6.99, "option_volume": 71.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.57, "shadow_only": true, "success_rate": 92.5, "ticker": "TTWO", "timing_score": 0.539, "top_candidates": [{"current_drop_pct": 0.51, "early_entry_score": 0.797, "early_reclaim_pct": 70.0, "matched_signals": 40, "recovery_stability_score": 0.57, "success_rate": 92.5, "ticker": "TTWO", "timing_score": 0.539, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-02T11:15:04.425992-05:00 early_entry_1115 early_entry_shadow {"contract_symbol": "NXPI270115C00270000", "current_drop_pct": 1.3, "early_entry_score": 0.67, "early_reclaim_pct": 60.9, "entry_ask": 14.7, "entry_bid": 13.3, "entry_mode": "early", "entry_option_price": 14.0, "hypothetical_budget": 46972.9, "hypothetical_contracts": 33, "matched_signals": 32, "option_liquidity_status": "low_volume", "option_open_interest": 483.0, "option_spread_pct": 10.0, "option_volume": 9.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.799, "shadow_only": true, "success_rate": 90.62, "ticker": "NXPI", "timing_score": 0.575, "top_candidates": [{"current_drop_pct": 1.3, "early_entry_score": 0.67, "early_reclaim_pct": 60.9, "matched_signals": 32, "recovery_stability_score": 0.799, "success_rate": 90.62, "ticker": "NXPI", "timing_score": 0.575, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-02T11:10:02.428230-05:00 early_entry_1110 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T11:05:05.630553-05:00 early_entry_1105 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T11:00:04.428677-05:00 early_entry_1100 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T10:55:05.488738-05:00 early_entry_1055 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T10:50:05.339982-05:00 early_entry_1050 early_entry_shadow                {"contract_symbol": "TTWO270115C00240000", "current_drop_pct": 0.51, "early_entry_score": 0.797, "early_reclaim_pct": 70.0, "entry_ask": 14.8, "entry_bid": 14.0, "entry_mode": "early", "entry_option_price": 14.4, "hypothetical_budget": 46972.9, "hypothetical_contracts": 32, "matched_signals": 40, "option_liquidity_status": "ok", "option_open_interest": 2058.0, "option_spread_pct": 5.56, "option_volume": 68.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.622, "shadow_only": true, "success_rate": 92.5, "ticker": "TTWO", "timing_score": 0.539, "top_candidates": [{"current_drop_pct": 0.51, "early_entry_score": 0.797, "early_reclaim_pct": 70.0, "matched_signals": 40, "recovery_stability_score": 0.622, "success_rate": 92.5, "ticker": "TTWO", "timing_score": 0.539, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-02T10:45:05.505298-05:00 early_entry_1045 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T10:40:04.396125-05:00 early_entry_1040 early_entry_shadow                 {"contract_symbol": "TTWO270115C00240000", "current_drop_pct": 0.54, "early_entry_score": 0.794, "early_reclaim_pct": 68.8, "entry_ask": 13.7, "entry_bid": 12.8, "entry_mode": "early", "entry_option_price": 13.25, "hypothetical_budget": 46972.9, "hypothetical_contracts": 35, "matched_signals": 40, "option_liquidity_status": "ok", "option_open_interest": 2058.0, "option_spread_pct": 6.79, "option_volume": 67.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.65, "shadow_only": true, "success_rate": 92.5, "ticker": "TTWO", "timing_score": 0.538, "top_candidates": [{"current_drop_pct": 0.54, "early_entry_score": 0.794, "early_reclaim_pct": 68.8, "matched_signals": 40, "recovery_stability_score": 0.65, "success_rate": 92.5, "ticker": "TTWO", "timing_score": 0.538, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261202112506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261202112506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261202112506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261202112506)

</details>
