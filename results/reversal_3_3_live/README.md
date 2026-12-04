# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-04 10:55:06 EST`
Last processed slot: `manage_1100`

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
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score   timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  QCOM           84.21               19            2.21              2.62        167.91                73.82         0.577            pass              0.387             52.4                           0.654                2.59              0.665                  ok            True                  False
  CRWD           84.85               33            1.46              2.77        270.43                87.35         0.574            pass              0.523             60.9                           0.486                9.94              1.701                  ok            True                  False
  AMZN           80.00               15            2.06              3.72        257.18                40.37         0.531            pass              0.139             17.5                           0.323               -1.52              0.301                  ok            True                  False
   BKR           80.77               26            1.15              0.40         49.24                43.55         0.503            pass              0.320             47.5                           0.720                4.65              0.911                  ok            True                  False
  NXPI           81.82               11            4.10              8.22        283.30                72.35         0.500 below_threshold              0.156             17.1                           0.396                9.26              1.478                  ok            True                  False
   ADI           75.00               12            3.20              8.19        362.38               108.26         0.701            pass              0.179             31.8                           0.485               -6.16              0.061                  ok           False                  False
  UPRO           66.67               12            3.19              2.85        126.48                93.65         0.631            pass              0.148             23.9                           0.408                4.87              1.291                  ok           False                  False
    ZS           76.67               30            1.75              3.71        301.16                96.13         0.617            pass              0.328             44.3                           0.461               44.60              3.979                  ok           False                  False
   TXN           77.78                9            3.64              7.50        291.41                88.12         0.612            pass              0.123             20.7                           0.294               -0.64              0.601                  ok           False                  False
    MU           73.33               15            5.78             30.77        747.91               140.27         0.594            pass              0.155             20.7                           0.599                3.87              1.514                  ok           False                  False
  DRAM           66.67               15            5.72              1.78         43.81               138.07         0.590            pass              0.173             26.9                           0.590                9.34              2.088                  ok           False                  False
 GOOGL           73.68               19            1.46              2.98        290.43                46.03         0.557            pass              0.255             46.5                           0.385                5.42              0.878                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   detail
2026-12-04T10:55:06.057388-05:00 early_entry_1055 early_entry_shadow {"contract_symbol": "ODFL270115C00185000", "current_drop_pct": 0.58, "early_entry_score": 0.778, "early_reclaim_pct": 68.7, "entry_ask": 9.5, "entry_bid": 7.0, "entry_mode": "early", "entry_option_price": 8.25, "hypothetical_budget": 49802.15, "hypothetical_contracts": 60, "matched_signals": 33, "option_liquidity_status": "wide_spread", "option_open_interest": 455.0, "option_spread_pct": 30.3, "option_volume": 21.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.705, "shadow_only": true, "success_rate": 93.94, "ticker": "ODFL", "timing_score": 0.469, "top_candidates": [{"current_drop_pct": 0.58, "early_entry_score": 0.778, "early_reclaim_pct": 68.7, "matched_signals": 33, "recovery_stability_score": 0.705, "success_rate": 93.94, "ticker": "ODFL", "timing_score": 0.469, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-04T10:50:07.018626-05:00 early_entry_1050 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T10:45:06.075798-05:00 early_entry_1045 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T10:40:03.182971-05:00 early_entry_1040 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T10:35:06.131877-05:00 early_entry_1035 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T10:30:05.203187-05:00 early_entry_1030 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T10:25:06.970518-05:00 early_entry_1025 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T10:20:04.202040-05:00 early_entry_1020 early_entry_shadow   {"contract_symbol": "ODFL270115C00185000", "current_drop_pct": 0.5, "early_entry_score": 0.802, "early_reclaim_pct": 72.9, "entry_ask": 9.5, "entry_bid": 7.0, "entry_mode": "early", "entry_option_price": 8.25, "hypothetical_budget": 49802.15, "hypothetical_contracts": 60, "matched_signals": 34, "option_liquidity_status": "wide_spread", "option_open_interest": 455.0, "option_spread_pct": 30.3, "option_volume": 21.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.595, "shadow_only": true, "success_rate": 94.12, "ticker": "ODFL", "timing_score": 0.468, "top_candidates": [{"current_drop_pct": 0.5, "early_entry_score": 0.802, "early_reclaim_pct": 72.9, "matched_signals": 34, "recovery_stability_score": 0.595, "success_rate": 94.12, "ticker": "ODFL", "timing_score": 0.468, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-04T10:15:06.242091-05:00 early_entry_1015 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T10:10:04.904351-05:00 early_entry_1010 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261204105506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261204105506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261204105506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261204105506)

</details>
