# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-23 14:50:06 EST`
Last processed slot: `entry_1500`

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
- Equity: `$67,168.90`
- Realized PnL: `$56,648.90`
- Unrealized PnL: `$520.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  QCOM     option         option QCOM270219C00150000       2026-12-22                   1     16     32640.0                 33160.0         20.4          20.72      162.15        162.52          bid_ask_mid                      20.72                bid_ask_mid                    True           520.0                   1.59         80.77               26              1.82          53.8           54.22                  70.59                1040.0           21.0               0.04                      ok
```

## Today's Closed Trades (2026-12-23)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day      trend_health_status  call_candidate  early_entry_candidate
  SNPS           84.21               38            0.70              2.06        421.22                68.83         0.583          pass              0.512             51.6                           0.588               -8.35             -0.191                       ok            True                  False
  ABNB           90.32               31            0.73              0.95        184.20                31.10         0.504          pass              0.532             22.0                           0.399               -3.33             -0.208                       ok            True                  False
    MU           69.44               36            0.65              3.53        772.40                98.83         0.667          pass              0.458             72.5                           0.599                4.03              0.883                       ok           False                  False
   TXN           92.68               41            0.05              0.10        291.82                73.33         0.648          pass              0.893             96.6                           0.745                2.53              0.928                       ok           False                  False
  MSTR           68.29               41            0.94              0.41         61.34               102.30         0.643          pass              0.508             81.1                           0.709              -13.08             -1.048 downtrend_blocked_streak           False                  False
  COST           63.64               11            0.08              0.57       1047.46                21.20         0.615          pass              0.243             58.4                           0.351               -3.18             -0.238 downtrend_blocked_streak           False                  False
  LRCX           71.79               39            0.62              0.78        179.75                81.58         0.593          pass              0.483             76.8                           0.693               -6.65              0.136                       ok           False                  False
  AMAT           66.67               36            0.60              1.26        299.40                78.13         0.584          pass              0.474             80.7                           0.772               -8.54             -0.095                       ok           False                  False
  CDNS           85.37               41            0.49              0.96        277.30                72.18         0.579          pass              0.632             76.9                           0.762              -11.39             -0.489  downtrend_blocked_slope           False                  False
  INSM           88.64               44            0.04              0.05        170.05                46.96         0.562          pass              0.609             40.9                           0.362               -0.15             -0.012                       ok           False                  False
  TTWO           87.88               33            0.84              1.25        211.65                57.07         0.559          pass              0.541             40.5                           0.354              -12.52             -1.104  downtrend_blocked_slope           False                  False
   APP           91.11               45            0.30              1.04        497.15                61.70         0.533          pass              0.799             83.1                           0.595               13.53              1.569                       ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              detail
2026-12-23T14:50:06.561370-05:00       entry_1500           entry_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_trade_after_option_and_timing_filters"}
2026-12-23T14:50:06.561370-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"early_entry_score": 0.532, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 15.0, "option_spread_pct": 20.69, "option_volume": 10.0, "reason": "no_trade_low_option_liquidity", "ticker": "ABNB", "timing_score": 0.504}
2026-12-23T14:50:06.561370-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"early_entry_score": 0.512, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 1.0, "option_spread_pct": 24.94, "option_volume": 12.0, "reason": "no_trade_low_option_liquidity", "ticker": "SNPS", "timing_score": 0.583}
2026-12-23T14:50:06.561370-05:00       entry_1500          timing_overlay                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-23", "training_samples": 6081, "window": 5}
2026-12-23T12:00:05.937067-05:00 early_entry_1200      early_entry_shadow       {"contract_symbol": "TXN270219C00285000", "current_drop_pct": 0.52, "early_entry_score": 0.74, "early_reclaim_pct": 63.5, "entry_ask": 24.0, "entry_bid": 22.0, "entry_mode": "early", "entry_option_price": 23.0, "hypothetical_budget": 17004.45, "hypothetical_contracts": 7, "matched_signals": 36, "option_liquidity_status": "ok", "option_open_interest": 270.0, "option_spread_pct": 8.7, "option_volume": 28.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.618, "shadow_only": true, "success_rate": 91.67, "ticker": "TXN", "timing_score": 0.65, "top_candidates": [{"current_drop_pct": 0.52, "early_entry_score": 0.74, "early_reclaim_pct": 63.5, "matched_signals": 36, "recovery_stability_score": 0.618, "success_rate": 91.67, "ticker": "TXN", "timing_score": 0.65, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-23T11:55:05.857050-05:00 early_entry_1155      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-23T11:50:06.155455-05:00 early_entry_1150      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-23T11:45:05.559828-05:00 early_entry_1145      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-23T11:40:05.900619-05:00 early_entry_1140      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-23T11:35:04.529680-05:00 early_entry_1135      early_entry_shadow {"contract_symbol": "TXN270219C00285000", "current_drop_pct": 0.52, "early_entry_score": 0.739, "early_reclaim_pct": 63.2, "entry_ask": 23.7, "entry_bid": 21.85, "entry_mode": "early", "entry_option_price": 22.775, "hypothetical_budget": 17004.45, "hypothetical_contracts": 7, "matched_signals": 36, "option_liquidity_status": "ok", "option_open_interest": 270.0, "option_spread_pct": 8.12, "option_volume": 28.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.715, "shadow_only": true, "success_rate": 91.67, "ticker": "TXN", "timing_score": 0.65, "top_candidates": [{"current_drop_pct": 0.52, "early_entry_score": 0.739, "early_reclaim_pct": 63.2, "matched_signals": 36, "recovery_stability_score": 0.715, "success_rate": 91.67, "ticker": "TXN", "timing_score": 0.65, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261223145006)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261223145006)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261223145006)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261223145006)

</details>
