# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-07 11:05:05 EST`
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
   TXN           80.00               10            3.14              6.20        279.53                79.57         0.656          pass              0.099             11.1                           0.157                3.64              0.543                  ok            True                  False
   LIN          100.00               11            0.89              3.28        527.51                18.26         0.584          pass              0.476              3.8                           0.212                4.58              0.345                  ok            True                  False
  NXPI           85.71               14            2.88              5.41        266.28                70.15         0.579          pass              0.237              0.0                           0.157               10.94              1.346                  ok            True                  False
  TTWO           91.18               34            0.75              1.22        231.86                60.20         0.569          pass              0.636             40.4                           0.287                9.82              1.053                  ok            True                  False
  FAST           93.33               15            1.12              0.43         54.15                25.77         0.567          pass              0.464              6.2                           0.148                6.15              0.508                  ok            True                  False
   CEG           85.19               27            1.99              3.45        246.57                67.89         0.554          pass              0.411             34.5                           0.447                2.41              0.501                  ok            True                  False
  CDNS           82.61               23            1.93              3.95        290.93                55.19         0.540          pass              0.271             20.1                           0.136                1.91              0.131                  ok            True                  False
  VRTX           93.10               29            1.05              4.02        545.62                39.47         0.533          pass              0.623             31.2                           0.303                5.16              0.027                  ok            True                  False
   CSX           95.45               22            0.76              0.28         52.24                25.33         0.526          pass              0.590             19.1                           0.290                6.11              0.672                  ok            True                  False
   HON           92.31               26            0.81              1.32        232.18                30.83         0.518          pass              0.609             40.7                           0.368                8.57              0.803                  ok            True                  False
  PANW           83.33               18            3.58             11.70        461.60                75.37         0.515          pass              0.257             21.0                           0.220               31.04              3.278                  ok            True                  False
  ALNY           82.35               34            1.17              1.45        176.06                58.42         0.513          pass              0.426             50.5                           0.535               21.41              1.541                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    detail
2026-12-07T11:05:05.049867-05:00 early_entry_1105 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T11:00:06.122380-05:00 early_entry_1100 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T10:55:06.376774-05:00 early_entry_1055 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T10:50:06.962733-05:00 early_entry_1050 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T10:45:06.389140-05:00 early_entry_1045 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T10:40:06.290076-05:00 early_entry_1040 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T10:35:06.938547-05:00 early_entry_1035 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T10:30:06.122221-05:00 early_entry_1030 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T10:25:06.532858-05:00 early_entry_1025 early_entry_shadow {"contract_symbol": "NXPI270115C00270000", "current_drop_pct": 1.03, "early_entry_score": 0.712, "early_reclaim_pct": 61.5, "entry_ask": 16.0, "entry_bid": 15.1, "entry_mode": "early", "entry_option_price": 15.55, "hypothetical_budget": 47327.15, "hypothetical_contracts": 30, "matched_signals": 35, "option_liquidity_status": "low_volume", "option_open_interest": 484.0, "option_spread_pct": 5.79, "option_volume": 7.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.629, "shadow_only": true, "success_rate": 91.43, "ticker": "NXPI", "timing_score": 0.564, "top_candidates": [{"current_drop_pct": 1.03, "early_entry_score": 0.712, "early_reclaim_pct": 61.5, "matched_signals": 35, "recovery_stability_score": 0.629, "success_rate": 91.43, "ticker": "NXPI", "timing_score": 0.564, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-07T10:20:04.036267-05:00 early_entry_1020 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261207110505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261207110505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261207110505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261207110505)

</details>
