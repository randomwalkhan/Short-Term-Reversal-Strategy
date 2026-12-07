# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-07 10:45:06 EST`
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

- Cash: `$94,654.30`
- Equity: `$94,654.30`
- Realized PnL: `$84,654.30`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-07)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
   ADI           80.00               15            2.54              6.21        346.33               100.98         0.740          pass              0.177             23.1                           0.353               -1.68              0.221                  ok            True                  False
   TXN           81.82               11            2.80              5.54        279.82                79.57         0.670          pass              0.184             20.6                           0.240                3.99              0.559                  ok            True                  False
  QCOM           83.33               18            2.05              2.32        160.97                66.06         0.603          pass              0.257             18.0                           0.252                6.40              0.241                  ok            True                  False
  NXPI           86.96               23            2.02              3.79        266.97                70.15         0.576          pass              0.404             24.7                           0.187               11.92              1.386                  ok            True                  False
   AEP           92.31               13            0.79              0.71        129.37                15.70         0.563          pass              0.405              0.0                           0.169                2.81              0.300                  ok            True                  False
  FAST           94.12               17            1.03              0.39         54.16                25.77         0.561          pass              0.517             12.5                           0.156                6.24              0.512                  ok            True                  False
   CEG           85.19               27            1.97              3.42        246.58                67.89         0.555          pass              0.412             35.1                           0.504                2.42              0.502                  ok            True                  False
  PANW           83.33               24            2.47              8.06        463.16                75.37         0.555          pass              0.282             14.7                           0.172               32.56              3.330                  ok            True                  False
  CDNS           80.00               25            1.53              3.13        291.28                55.19         0.548          pass              0.265             36.8                           0.261                2.33              0.149                  ok            True                  False
   CSX          100.00               21            0.82              0.30         52.23                25.33         0.535          pass              0.540              4.4                           0.195                6.05              0.669                  ok            True                  False
  VRTX           92.59               27            1.26              4.84        545.27                39.47         0.532          pass              0.554             17.1                           0.132                4.93              0.017                  ok            True                  False
   HON           91.67               24            0.88              1.43        232.13                30.83         0.525          pass              0.563             35.3                           0.272                8.49              0.799                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     detail
2026-12-07T10:45:06.389140-05:00 early_entry_1045 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T10:40:06.290076-05:00 early_entry_1040 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T10:35:06.938547-05:00 early_entry_1035 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T10:30:06.122221-05:00 early_entry_1030 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T10:25:06.532858-05:00 early_entry_1025 early_entry_shadow  {"contract_symbol": "NXPI270115C00270000", "current_drop_pct": 1.03, "early_entry_score": 0.712, "early_reclaim_pct": 61.5, "entry_ask": 16.0, "entry_bid": 15.1, "entry_mode": "early", "entry_option_price": 15.55, "hypothetical_budget": 47327.15, "hypothetical_contracts": 30, "matched_signals": 35, "option_liquidity_status": "low_volume", "option_open_interest": 484.0, "option_spread_pct": 5.79, "option_volume": 7.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.629, "shadow_only": true, "success_rate": 91.43, "ticker": "NXPI", "timing_score": 0.564, "top_candidates": [{"current_drop_pct": 1.03, "early_entry_score": 0.712, "early_reclaim_pct": 61.5, "matched_signals": 35, "recovery_stability_score": 0.629, "success_rate": 91.43, "ticker": "NXPI", "timing_score": 0.564, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-07T10:20:04.036267-05:00 early_entry_1020 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T10:15:06.411920-05:00 early_entry_1015 early_entry_shadow {"contract_symbol": "NXPI270115C00270000", "current_drop_pct": 0.73, "early_entry_score": 0.784, "early_reclaim_pct": 72.7, "entry_ask": 15.7, "entry_bid": 14.2, "entry_mode": "early", "entry_option_price": 14.95, "hypothetical_budget": 47327.15, "hypothetical_contracts": 31, "matched_signals": 38, "option_liquidity_status": "low_volume", "option_open_interest": 484.0, "option_spread_pct": 10.03, "option_volume": 7.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.699, "shadow_only": true, "success_rate": 92.11, "ticker": "NXPI", "timing_score": 0.564, "top_candidates": [{"current_drop_pct": 0.73, "early_entry_score": 0.784, "early_reclaim_pct": 72.7, "matched_signals": 38, "recovery_stability_score": 0.699, "success_rate": 92.11, "ticker": "NXPI", "timing_score": 0.564, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-07T10:10:07.011886-05:00 early_entry_1010 early_entry_shadow {"contract_symbol": "NXPI270115C00270000", "current_drop_pct": 0.93, "early_entry_score": 0.749, "early_reclaim_pct": 65.2, "entry_ask": 16.5, "entry_bid": 14.6, "entry_mode": "early", "entry_option_price": 15.55, "hypothetical_budget": 47327.15, "hypothetical_contracts": 30, "matched_signals": 37, "option_liquidity_status": "low_volume", "option_open_interest": 484.0, "option_spread_pct": 12.22, "option_volume": 7.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.604, "shadow_only": true, "success_rate": 91.89, "ticker": "NXPI", "timing_score": 0.558, "top_candidates": [{"current_drop_pct": 0.93, "early_entry_score": 0.749, "early_reclaim_pct": 65.2, "matched_signals": 37, "recovery_stability_score": 0.604, "success_rate": 91.89, "ticker": "NXPI", "timing_score": 0.558, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-07T10:05:04.992152-05:00 early_entry_1005 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T10:00:06.296066-05:00 early_entry_1000 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261207104506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261207104506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261207104506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261207104506)

</details>
