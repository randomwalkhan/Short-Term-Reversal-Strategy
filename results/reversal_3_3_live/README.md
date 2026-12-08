# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-08 11:15:06 EST`
Last processed slot: `early_entry_1115`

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

- Cash: `$47,379.30`
- Equity: `$95,816.80`
- Realized PnL: `$84,654.30`
- Unrealized PnL: `$1,162.50`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  AMGN     option         option AMGN270115C00490000       2026-12-07                   1     31     47275.0                 48437.5        15.25          15.62      480.35        482.93          bid_ask_mid                      15.62                bid_ask_mid                    True          1162.5                   2.46         100.0               13              1.03         31.83           31.68                  30.47                1596.0           46.0               0.09                      ok
```

## Today's Closed Trades (2026-12-08)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
  MCHP           81.82               22            1.83              0.78         60.23                78.44         0.632          pass              0.200              2.6                           0.069               -2.89              0.531                                 ok            True                  False
   KHC           90.91               11            0.60              0.11         25.63                30.64         0.623          pass              0.582             74.2                           0.677                3.32              0.097                                 ok            True                  False
   WDC           81.48               27            3.22              6.74        295.94               105.75         0.589          pass              0.217              1.8                           0.189               -2.66              0.823                                 ok            True                  False
   LIN          100.00               11            0.92              3.35        520.72                18.38         0.583          pass              0.514             16.5                           0.289                0.38              0.074                                 ok            True                  False
  NXPI           91.89               37            0.92              1.66        257.55                71.71         0.566          pass              0.591             12.4                           0.144               -0.06              0.794                                 ok            True                  False
  SBUX           94.12               17            1.12              0.85        108.87                28.39         0.547          pass              0.548             23.3                           0.154                1.56              0.224                                 ok            True                  False
  FAST           94.74               19            1.03              0.38         52.88                27.30         0.535          pass              0.543             12.1                           0.190                0.84              0.176                                 ok            True                  False
  VRTX           91.67               36            0.69              2.65        544.91                39.36         0.508          pass              0.748             71.0                           0.758                0.69             -0.136                                 ok            True                   True
  SOXL           64.29               28            4.54              1.06         32.91               279.10         0.909          pass              0.215              1.5                           0.079              -26.30             -0.286            downtrend_blocked_slope           False                  False
  NVDA           72.41               29            1.29              1.18        130.36               126.55         0.795          pass              0.221              4.8                           0.108              -21.60             -1.919 downtrend_blocked_slope_and_streak           False                  False
  DRAM           66.67               33            0.96              0.27         39.45               119.78         0.756          pass              0.247              6.2                           0.162               -0.99              1.165                                 ok           False                  False
   ADI           95.35               43            0.06              0.14        339.20               101.36         0.735          pass              0.901             75.7                           0.412              -10.20              0.056                                 ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                detail
2026-12-08T11:15:06.249282-05:00 early_entry_1115 early_entry_shadow                 {"contract_symbol": "VRTX270115C00540000", "current_drop_pct": 0.69, "early_entry_score": 0.748, "early_reclaim_pct": 71.0, "entry_ask": 26.2, "entry_bid": 20.4, "entry_mode": "early", "entry_option_price": 23.3, "hypothetical_budget": 23689.65, "hypothetical_contracts": 10, "matched_signals": 36, "option_liquidity_status": "low_volume,wide_spread", "option_open_interest": 513.0, "option_spread_pct": 24.89, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.758, "shadow_only": true, "success_rate": 91.67, "ticker": "VRTX", "timing_score": 0.508, "top_candidates": [{"current_drop_pct": 0.69, "early_entry_score": 0.748, "early_reclaim_pct": 71.0, "matched_signals": 36, "recovery_stability_score": 0.758, "success_rate": 91.67, "ticker": "VRTX", "timing_score": 0.508, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-08T11:10:06.630945-05:00 early_entry_1110 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-08T11:05:05.646705-05:00 early_entry_1105 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-08T11:00:06.177545-05:00 early_entry_1100 early_entry_shadow   {"contract_symbol": "VRTX270108C00540000", "current_drop_pct": 0.71, "early_entry_score": 0.746, "early_reclaim_pct": 70.4, "entry_ask": 22.7, "entry_bid": 18.3, "entry_mode": "early", "entry_option_price": 20.5, "hypothetical_budget": 23689.65, "hypothetical_contracts": 11, "matched_signals": 36, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 5.0, "option_spread_pct": 21.46, "option_volume": 2.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.64, "shadow_only": true, "success_rate": 91.67, "ticker": "VRTX", "timing_score": 0.507, "top_candidates": [{"current_drop_pct": 0.71, "early_entry_score": 0.746, "early_reclaim_pct": 70.4, "matched_signals": 36, "recovery_stability_score": 0.64, "success_rate": 91.67, "ticker": "VRTX", "timing_score": 0.507, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-08T10:55:04.208466-05:00 early_entry_1055 early_entry_shadow {"contract_symbol": "VRTX270108C00540000", "current_drop_pct": 0.87, "early_entry_score": 0.746, "early_reclaim_pct": 63.7, "entry_ask": 22.7, "entry_bid": 18.3, "entry_mode": "early", "entry_option_price": 20.5, "hypothetical_budget": 23689.65, "hypothetical_contracts": 11, "matched_signals": 31, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 5.0, "option_spread_pct": 21.46, "option_volume": 2.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.556, "shadow_only": true, "success_rate": 93.55, "ticker": "VRTX", "timing_score": 0.532, "top_candidates": [{"current_drop_pct": 0.87, "early_entry_score": 0.746, "early_reclaim_pct": 63.7, "matched_signals": 31, "recovery_stability_score": 0.556, "success_rate": 93.55, "ticker": "VRTX", "timing_score": 0.532, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-08T10:50:05.332452-05:00 early_entry_1050 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-08T10:45:05.199492-05:00 early_entry_1045 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-08T10:40:06.542984-05:00 early_entry_1040 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-08T10:35:05.750222-05:00 early_entry_1035 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-08T10:30:05.298606-05:00 early_entry_1030 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261208111506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261208111506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261208111506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261208111506)

</details>
