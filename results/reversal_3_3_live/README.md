# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-04 11:05:06 EST`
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
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
   ADI           81.82               11            3.47              8.88        362.08               108.26         0.698          pass              0.203             26.0                           0.342               -6.42              0.049                  ok            True                  False
  CRWD           83.87               31            1.56              2.96        270.35                87.35         0.579          pass              0.476             58.2                           0.465                9.83              1.696                  ok            True                  False
  AMZN           80.00               15            2.10              3.81        257.15                40.37         0.528          pass              0.133             15.6                           0.344               -1.57              0.299                  ok            True                  False
  INSM           85.11               47            0.01              0.02        170.49                82.90         0.698          pass              0.492             28.6                           0.213               18.01              1.812                  ok           False                  False
    ZS           76.92               26            2.01              4.26        300.93                96.13         0.627          pass              0.278             36.1                           0.392               44.22              3.967                  ok           False                  False
   TXN           85.71                7            4.05              8.35        291.05                88.12         0.609          pass              0.248             11.7                           0.196               -1.07              0.581                  ok           False                  False
  DRAM           75.00               12            5.96              1.86         43.77               138.07         0.603          pass              0.145             23.9                           0.510                9.07              2.077                  ok           False                  False
  UPRO           66.67               12            3.73              3.33        126.27                93.65         0.600          pass              0.106             11.0                           0.270                4.28              1.266                  ok           False                  False
    MU           76.92               13            6.04             32.20        747.30               140.27         0.594          pass              0.131             17.1                           0.349                3.57              1.501                  ok           False                  False
  QCOM           78.57               14            2.63              3.11        167.70                73.82         0.579          pass              0.215             43.4                           0.499                2.15              0.646                  ok           False                  False
  CSCO           80.00               40            0.03              0.02        109.05                63.07         0.567          pass              0.553             98.7                           0.722               15.13              1.621                  ok           False                  False
  ABNB           93.02               43            0.02              0.02        182.17                54.05         0.562          pass              0.900             98.9                           0.784                5.41              0.786                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   detail
2026-12-04T11:05:06.191749-05:00 early_entry_1105 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T11:00:06.092447-05:00 early_entry_1100 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T10:55:06.057388-05:00 early_entry_1055 early_entry_shadow {"contract_symbol": "ODFL270115C00185000", "current_drop_pct": 0.58, "early_entry_score": 0.778, "early_reclaim_pct": 68.7, "entry_ask": 9.5, "entry_bid": 7.0, "entry_mode": "early", "entry_option_price": 8.25, "hypothetical_budget": 49802.15, "hypothetical_contracts": 60, "matched_signals": 33, "option_liquidity_status": "wide_spread", "option_open_interest": 455.0, "option_spread_pct": 30.3, "option_volume": 21.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.705, "shadow_only": true, "success_rate": 93.94, "ticker": "ODFL", "timing_score": 0.469, "top_candidates": [{"current_drop_pct": 0.58, "early_entry_score": 0.778, "early_reclaim_pct": 68.7, "matched_signals": 33, "recovery_stability_score": 0.705, "success_rate": 93.94, "ticker": "ODFL", "timing_score": 0.469, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-04T10:50:07.018626-05:00 early_entry_1050 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T10:45:06.075798-05:00 early_entry_1045 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T10:40:03.182971-05:00 early_entry_1040 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T10:35:06.131877-05:00 early_entry_1035 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T10:30:05.203187-05:00 early_entry_1030 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T10:25:06.970518-05:00 early_entry_1025 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T10:20:04.202040-05:00 early_entry_1020 early_entry_shadow   {"contract_symbol": "ODFL270115C00185000", "current_drop_pct": 0.5, "early_entry_score": 0.802, "early_reclaim_pct": 72.9, "entry_ask": 9.5, "entry_bid": 7.0, "entry_mode": "early", "entry_option_price": 8.25, "hypothetical_budget": 49802.15, "hypothetical_contracts": 60, "matched_signals": 34, "option_liquidity_status": "wide_spread", "option_open_interest": 455.0, "option_spread_pct": 30.3, "option_volume": 21.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.595, "shadow_only": true, "success_rate": 94.12, "ticker": "ODFL", "timing_score": 0.468, "top_candidates": [{"current_drop_pct": 0.5, "early_entry_score": 0.802, "early_reclaim_pct": 72.9, "matched_signals": 34, "recovery_stability_score": 0.595, "success_rate": 94.12, "ticker": "ODFL", "timing_score": 0.468, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261204110506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261204110506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261204110506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261204110506)

</details>
