# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-23 13:00:04 EST`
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

- Cash: `$34,008.90`
- Equity: `$67,328.90`
- Realized PnL: `$56,648.90`
- Unrealized PnL: `$680.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  QCOM     option         option QCOM270219C00150000       2026-12-22                   1     16     32640.0                 33320.0         20.4          20.82      162.15        162.72          bid_ask_mid                      20.82                bid_ask_mid                    True           680.0                   2.08         80.77               26              1.82          53.8           53.98                  70.59                1040.0           21.0               0.04                      ok
```

## Today's Closed Trades (2026-12-23)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day      trend_health_status  call_candidate  early_entry_candidate
  SNPS           83.78               37            0.85              2.52        421.02                68.83         0.583          pass              0.424             28.3                           0.413               -8.49             -0.198                       ok            True                  False
    MU           68.57               35            0.97              5.28        771.65                98.83         0.655          pass              0.409             58.9                           0.694                3.69              0.868                       ok           False                  False
  MCHP           83.33               36            0.36              0.17         66.07                74.89         0.653          pass              0.568             80.2                           0.749                8.19              1.412                       ok           False                  False
   TXN           92.68               41            0.19              0.38        291.70                73.33         0.641          pass              0.863             87.0                           0.772                2.39              0.921                       ok           False                  False
  DXCM           90.24               41            0.29              0.16         80.27                70.72         0.628          pass              0.741             68.5                           0.389                2.89              0.498                       ok           False                  False
  MRVL           78.05               41            0.32              0.36        161.38                87.20         0.627          pass              0.528             88.4                           0.822                4.64              1.421                       ok           False                  False
  MSTR           68.42               38            1.54              0.66         61.23               102.30         0.624          pass              0.456             69.0                           0.751              -13.61             -1.076 downtrend_blocked_streak           False                  False
  KLAC           72.22               36            0.42              0.40        138.22                78.88         0.605          pass              0.481             82.4                           0.790               -4.03              0.220                       ok           False                  False
  INTC           66.67               39            0.80              0.32         56.73                81.10         0.579          pass              0.461             69.9                           0.699               -1.97              0.625                       ok           False                  False
  LRCX           74.29               35            1.43              1.80        179.31                81.58         0.575          pass              0.363             46.2                           0.650               -7.41              0.099                       ok           False                  False
  AMAT           67.74               31            1.39              2.91        298.70                78.13         0.572          pass              0.364             55.5                           0.728               -9.26             -0.131                       ok           False                  False
  CDNS           84.62               39            0.91              1.77        276.95                72.18         0.571          pass              0.546             57.4                           0.465              -11.76             -0.508  downtrend_blocked_slope           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              detail
2026-12-23T12:00:05.937067-05:00 early_entry_1200 early_entry_shadow       {"contract_symbol": "TXN270219C00285000", "current_drop_pct": 0.52, "early_entry_score": 0.74, "early_reclaim_pct": 63.5, "entry_ask": 24.0, "entry_bid": 22.0, "entry_mode": "early", "entry_option_price": 23.0, "hypothetical_budget": 17004.45, "hypothetical_contracts": 7, "matched_signals": 36, "option_liquidity_status": "ok", "option_open_interest": 270.0, "option_spread_pct": 8.7, "option_volume": 28.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.618, "shadow_only": true, "success_rate": 91.67, "ticker": "TXN", "timing_score": 0.65, "top_candidates": [{"current_drop_pct": 0.52, "early_entry_score": 0.74, "early_reclaim_pct": 63.5, "matched_signals": 36, "recovery_stability_score": 0.618, "success_rate": 91.67, "ticker": "TXN", "timing_score": 0.65, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-23T11:55:05.857050-05:00 early_entry_1155 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-23T11:50:06.155455-05:00 early_entry_1150 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-23T11:45:05.559828-05:00 early_entry_1145 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-23T11:40:05.900619-05:00 early_entry_1140 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-23T11:35:04.529680-05:00 early_entry_1135 early_entry_shadow {"contract_symbol": "TXN270219C00285000", "current_drop_pct": 0.52, "early_entry_score": 0.739, "early_reclaim_pct": 63.2, "entry_ask": 23.7, "entry_bid": 21.85, "entry_mode": "early", "entry_option_price": 22.775, "hypothetical_budget": 17004.45, "hypothetical_contracts": 7, "matched_signals": 36, "option_liquidity_status": "ok", "option_open_interest": 270.0, "option_spread_pct": 8.12, "option_volume": 28.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.715, "shadow_only": true, "success_rate": 91.67, "ticker": "TXN", "timing_score": 0.65, "top_candidates": [{"current_drop_pct": 0.52, "early_entry_score": 0.739, "early_reclaim_pct": 63.2, "matched_signals": 36, "recovery_stability_score": 0.715, "success_rate": 91.67, "ticker": "TXN", "timing_score": 0.65, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-23T11:30:06.092293-05:00 early_entry_1130 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-23T11:25:04.778700-05:00 early_entry_1125 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-23T11:20:06.582382-05:00 early_entry_1120 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-23T11:15:03.591007-05:00 early_entry_1115 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261223130004)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261223130004)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261223130004)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261223130004)

</details>
