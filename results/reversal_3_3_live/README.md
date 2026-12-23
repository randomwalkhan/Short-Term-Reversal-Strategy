# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-23 11:10:04 EST`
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

- Cash: `$34,008.90`
- Equity: `$67,048.90`
- Realized PnL: `$56,648.90`
- Unrealized PnL: `$400.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  QCOM     option         option QCOM270219C00150000       2026-12-22                   1     16     32640.0                 33040.0         20.4          20.65      162.15        162.05          bid_ask_mid                      20.65                bid_ask_mid                    True           400.0                   1.23         80.77               26              1.82          53.8           55.53                  70.59                1040.0           21.0               0.04                      ok
```

## Today's Closed Trades (2026-12-23)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day     trend_health_status  call_candidate  early_entry_candidate
   TXN           90.91               33            0.77              1.58        291.18                73.33         0.653          pass              0.647             45.7                           0.606                1.79              0.895                      ok            True                  False
  DXCM           88.89               36            0.80              0.45         80.15                70.72         0.627          pass              0.478              1.5                           0.265                2.36              0.475                      ok            True                  False
  AMZN           88.89               27            0.84              1.61        272.14                30.50         0.530          pass              0.449             15.3                           0.212                5.04              0.818                      ok            True                  False
  MSFT           85.71               35            0.64              2.06        458.03                38.01         0.518          pass              0.466             31.8                           0.387               -0.42              0.355                      ok            True                  False
  META           83.87               31            1.03              5.30        729.77                38.79         0.517          pass              0.310              5.1                           0.175               11.34              1.262                      ok            True                  False
  SOXL           67.57               37            1.17              0.31         38.02               226.38         0.908          pass              0.506             78.3                           0.721                4.59              2.676                      ok           False                  False
  DRAM           67.57               37            0.30              0.08         40.21                89.97         0.670          pass              0.482             78.2                           0.659               -4.63              0.171                      ok           False                  False
  MCHP           75.00               24            1.44              0.67         65.85                74.89         0.652          pass              0.222             21.3                           0.320                7.02              1.363                      ok           False                  False
    MU           68.57               35            1.43              7.74        770.60                98.83         0.631          pass              0.349             39.8                           0.467                3.22              0.847                      ok           False                  False
  NXPI           90.70               43            0.22              0.41        264.86                70.32         0.605          pass              0.810             88.1                           0.822                0.91              0.741                      ok           False                  False
  MRVL           76.92               39            0.98              1.11        161.05                87.20         0.603          pass              0.445             63.9                           0.597                3.94              1.390                      ok           False                  False
  CDNS           85.00               40            0.52              1.02        277.27                72.18         0.583          pass              0.618             75.5                           0.663              -11.42             -0.491 downtrend_blocked_slope           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         detail
2026-12-23T11:10:04.683525-05:00 early_entry_1110 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-23T11:05:05.768722-05:00 early_entry_1105 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-23T11:00:05.617854-05:00 early_entry_1100 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-23T10:55:05.748809-05:00 early_entry_1055 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-23T10:50:05.711538-05:00 early_entry_1050 early_entry_shadow                                                                                                                                                                                                                                      {"contract_symbol": "NXPI270219C00270000", "current_drop_pct": 0.69, "early_entry_score": 0.735, "early_reclaim_pct": 63.0, "entry_ask": 19.1, "entry_bid": 17.0, "entry_mode": "early", "entry_option_price": 18.05, "hypothetical_budget": 17004.45, "hypothetical_contracts": 9, "matched_signals": 36, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 7.0, "option_spread_pct": 11.63, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.642, "shadow_only": true, "success_rate": 91.67, "ticker": "NXPI", "timing_score": 0.622, "top_candidates": [{"current_drop_pct": 0.69, "early_entry_score": 0.735, "early_reclaim_pct": 63.0, "matched_signals": 36, "recovery_stability_score": 0.642, "success_rate": 91.67, "ticker": "NXPI", "timing_score": 0.622, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-23T10:45:05.881307-05:00 early_entry_1045 early_entry_shadow                                                                                                                                                                                                                                      {"contract_symbol": "NXPI270219C00270000", "current_drop_pct": 0.59, "early_entry_score": 0.764, "early_reclaim_pct": 68.1, "entry_ask": 19.1, "entry_bid": 17.0, "entry_mode": "early", "entry_option_price": 18.05, "hypothetical_budget": 17004.45, "hypothetical_contracts": 9, "matched_signals": 37, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 7.0, "option_spread_pct": 11.63, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.637, "shadow_only": true, "success_rate": 91.89, "ticker": "NXPI", "timing_score": 0.622, "top_candidates": [{"current_drop_pct": 0.59, "early_entry_score": 0.764, "early_reclaim_pct": 68.1, "matched_signals": 37, "recovery_stability_score": 0.637, "success_rate": 91.89, "ticker": "NXPI", "timing_score": 0.622, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-23T10:40:04.591152-05:00 early_entry_1040 early_entry_shadow {"contract_symbol": "ADI270219C00350000", "current_drop_pct": 0.66, "early_entry_score": 0.843, "early_reclaim_pct": 64.0, "entry_ask": 28.0, "entry_bid": 25.5, "entry_mode": "early", "entry_option_price": 26.75, "hypothetical_budget": 17004.45, "hypothetical_contracts": 6, "matched_signals": 38, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 1.0, "option_spread_pct": 9.35, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.629, "shadow_only": true, "success_rate": 94.74, "ticker": "ADI", "timing_score": 0.711, "top_candidates": [{"current_drop_pct": 0.66, "early_entry_score": 0.843, "early_reclaim_pct": 64.0, "matched_signals": 38, "recovery_stability_score": 0.629, "success_rate": 94.74, "ticker": "ADI", "timing_score": 0.711, "trend_health_status": "ok"}, {"current_drop_pct": 0.52, "early_entry_score": 0.755, "early_reclaim_pct": 70.5, "matched_signals": 44, "recovery_stability_score": 0.651, "success_rate": 90.91, "ticker": "APP", "timing_score": 0.529, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-23T10:35:05.823961-05:00 early_entry_1035 early_entry_shadow  {"contract_symbol": "ADI270219C00350000", "current_drop_pct": 0.55, "early_entry_score": 0.872, "early_reclaim_pct": 70.3, "entry_ask": 27.9, "entry_bid": 25.9, "entry_mode": "early", "entry_option_price": 26.9, "hypothetical_budget": 17004.45, "hypothetical_contracts": 6, "matched_signals": 39, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 1.0, "option_spread_pct": 7.43, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.641, "shadow_only": true, "success_rate": 94.87, "ticker": "ADI", "timing_score": 0.712, "top_candidates": [{"current_drop_pct": 0.55, "early_entry_score": 0.872, "early_reclaim_pct": 70.3, "matched_signals": 39, "recovery_stability_score": 0.641, "success_rate": 94.87, "ticker": "ADI", "timing_score": 0.712, "trend_health_status": "ok"}, {"current_drop_pct": 0.64, "early_entry_score": 0.725, "early_reclaim_pct": 64.0, "matched_signals": 42, "recovery_stability_score": 0.565, "success_rate": 90.48, "ticker": "APP", "timing_score": 0.534, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-23T10:30:06.193078-05:00 early_entry_1030 early_entry_shadow                                                                                                                                                                                                                         {"contract_symbol": "NXPI270219C00270000", "current_drop_pct": 0.64, "early_entry_score": 0.756, "early_reclaim_pct": 65.7, "entry_ask": 19.1, "entry_bid": 16.2, "entry_mode": "early", "entry_option_price": 17.65, "hypothetical_budget": 17004.45, "hypothetical_contracts": 9, "matched_signals": 37, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 7.0, "option_spread_pct": 16.43, "option_volume": 12.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.596, "shadow_only": true, "success_rate": 91.89, "ticker": "NXPI", "timing_score": 0.619, "top_candidates": [{"current_drop_pct": 0.64, "early_entry_score": 0.756, "early_reclaim_pct": 65.7, "matched_signals": 37, "recovery_stability_score": 0.596, "success_rate": 91.89, "ticker": "NXPI", "timing_score": 0.619, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-23T10:25:06.796930-05:00 early_entry_1025 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261223111004)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261223111004)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261223111004)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261223111004)

</details>
