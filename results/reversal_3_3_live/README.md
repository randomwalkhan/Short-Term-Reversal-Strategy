# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-04 10:45:06 EST`
Last processed slot: `early_entry_1045`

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
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day     trend_health_status  call_candidate  early_entry_candidate
  QCOM           82.35               17            2.35              2.78        167.84                73.82         0.580          pass              0.316             49.4                           0.655                2.45              0.659                      ok            True                  False
  CRWD           84.62               39            1.16              2.20        270.68                87.35         0.553          pass              0.579             69.0                           0.532               10.28              1.715                      ok            True                  False
  AMZN           80.00               15            2.09              3.78        257.16                40.37         0.529          pass              0.135             16.3                           0.252               -1.55              0.299                      ok            True                  False
  NXPI           81.82               11            4.04              8.11        283.34                72.35         0.503          pass              0.160             18.2                           0.386                9.32              1.480                      ok            True                  False
   ADI           75.00               12            2.99              7.66        362.61               108.26         0.712          pass              0.193             36.2                           0.592               -5.96              0.071                      ok           False                  False
    ZS           76.67               30            1.68              3.57        301.22                96.13         0.620          pass              0.335             46.4                           0.496               44.69              3.982                      ok           False                  False
   TXN           77.78                9            3.70              7.63        291.36                88.12         0.609          pass              0.119             19.3                           0.264               -0.71              0.598                      ok           False                  False
  UPRO           66.67               12            3.57              3.19        126.33                93.65         0.609          pass              0.119             14.8                           0.275                4.46              1.273                      ok           False                  False
  DRAM           75.00               12            5.92              1.85         43.78               138.07         0.605          pass              0.147             24.4                           0.562                9.11              2.078                      ok           False                  False
  DXCM           89.19               37            0.70              0.35         71.39                73.35         0.601          pass              0.685             66.7                           0.641              -11.41             -0.861 downtrend_blocked_slope           False                  False
    MU           73.33               15            5.94             31.67        747.53               140.27         0.584          pass              0.147             18.4                           0.494                3.68              1.506                      ok           False                  False
  MCHP           83.33                6            5.05              2.36         65.82                99.08         0.563          pass              0.178             10.8                           0.330                9.43              1.455                      ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 detail
2026-12-04T10:45:06.075798-05:00 early_entry_1045 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T10:40:03.182971-05:00 early_entry_1040 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T10:35:06.131877-05:00 early_entry_1035 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T10:30:05.203187-05:00 early_entry_1030 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T10:25:06.970518-05:00 early_entry_1025 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T10:20:04.202040-05:00 early_entry_1020 early_entry_shadow {"contract_symbol": "ODFL270115C00185000", "current_drop_pct": 0.5, "early_entry_score": 0.802, "early_reclaim_pct": 72.9, "entry_ask": 9.5, "entry_bid": 7.0, "entry_mode": "early", "entry_option_price": 8.25, "hypothetical_budget": 49802.15, "hypothetical_contracts": 60, "matched_signals": 34, "option_liquidity_status": "wide_spread", "option_open_interest": 455.0, "option_spread_pct": 30.3, "option_volume": 21.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.595, "shadow_only": true, "success_rate": 94.12, "ticker": "ODFL", "timing_score": 0.468, "top_candidates": [{"current_drop_pct": 0.5, "early_entry_score": 0.802, "early_reclaim_pct": 72.9, "matched_signals": 34, "recovery_stability_score": 0.595, "success_rate": 94.12, "ticker": "ODFL", "timing_score": 0.468, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-04T10:15:06.242091-05:00 early_entry_1015 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T10:10:04.904351-05:00 early_entry_1010 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T10:05:06.049751-05:00 early_entry_1005 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T10:00:04.918854-05:00 early_entry_1000 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261204104506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261204104506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261204104506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261204104506)

</details>
