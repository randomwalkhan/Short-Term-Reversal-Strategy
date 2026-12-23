# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-23 10:20:05 EST`
Last processed slot: `manage_1030`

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
- Equity: `$68,488.90`
- Realized PnL: `$56,648.90`
- Unrealized PnL: `$1,840.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  QCOM     option         option QCOM270219C00150000       2026-12-22                   1     16     32640.0                 34480.0         20.4          21.55      162.15        161.62          bid_ask_mid                      21.55                bid_ask_mid                    True          1840.0                   5.64         80.77               26              1.82          53.8            60.0                  70.59                1040.0           21.0               0.04                      ok
```

## Today's Closed Trades (2026-12-23)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
   ADI           93.75               32            1.02              2.55        355.50                93.30         0.723          pass              0.719             44.5                           0.389                2.15              0.899                  ok            True                  False
   TXN           88.89               27            1.30              2.65        290.73                73.33         0.657          pass              0.444              9.1                           0.311                1.25              0.871                  ok            True                  False
  NXPI           91.18               34            1.05              1.95        264.21                70.32         0.613          pass              0.651             43.7                           0.368                0.08              0.703                  ok            True                  False
  CHTR          100.00               38            0.70              0.86        175.32                66.92         0.569          pass              0.690             15.3                           0.164               -4.18             -0.079                  ok            True                  False
   APP           89.66               29            1.68              5.86        495.09                61.70         0.553          pass              0.455              5.3                           0.098               11.95              1.505                  ok            True                  False
  AMZN           89.29               28            0.73              1.39        272.23                30.50         0.533          pass              0.421              0.0                           0.190                5.16              0.823                  ok            True                  False
  MSFT           83.33               30            0.88              2.83        457.70                38.01         0.533          pass              0.276              0.0                           0.217               -0.66              0.344                  ok            True                  False
  META           85.71               35            0.62              3.18        730.68                38.79         0.523          pass              0.376              1.6                           0.085               11.81              1.281                  ok            True                  False
  SHOP           86.84               38            0.56              0.69        175.71                53.05         0.517          pass              0.612             63.6                           0.484               13.59              1.422                  ok            True                  False
  SOXL           62.50               32            2.65              0.71         37.85               226.38         0.886          pass              0.387             50.7                           0.395                3.02              2.607                  ok           False                  False
  MPWR           71.43               35            1.05             10.41       1413.80               100.04         0.676          pass              0.400             55.2                           0.434                3.36              1.226                  ok           False                  False
  DRAM           67.57               37            0.45              0.13         40.20                89.97         0.662          pass              0.448             67.3                           0.461               -4.78              0.165                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  detail
2026-12-23T10:20:05.893247-05:00 early_entry_1020 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-23T10:15:05.611445-05:00 early_entry_1015 early_entry_shadow      {"contract_symbol": "NXPI270219C00270000", "current_drop_pct": 0.52, "early_entry_score": 0.8, "early_reclaim_pct": 72.3, "entry_ask": 19.1, "entry_bid": 16.0, "entry_mode": "early", "entry_option_price": 17.55, "hypothetical_budget": 17004.45, "hypothetical_contracts": 9, "matched_signals": 39, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 7.0, "option_spread_pct": 17.66, "option_volume": 12.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.641, "shadow_only": true, "success_rate": 92.31, "ticker": "NXPI", "timing_score": 0.614, "top_candidates": [{"current_drop_pct": 0.52, "early_entry_score": 0.8, "early_reclaim_pct": 72.3, "matched_signals": 39, "recovery_stability_score": 0.641, "success_rate": 92.31, "ticker": "NXPI", "timing_score": 0.614, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-23T10:10:06.764403-05:00 early_entry_1010 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-23T10:05:06.972184-05:00 early_entry_1005 early_entry_shadow                    {"contract_symbol": "ADI270219C00350000", "current_drop_pct": 0.62, "early_entry_score": 0.86, "early_reclaim_pct": 66.6, "entry_ask": 29.8, "entry_bid": 26.5, "entry_mode": "early", "entry_option_price": 28.15, "hypothetical_budget": 17004.45, "hypothetical_contracts": 6, "matched_signals": 39, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 1.0, "option_spread_pct": 11.72, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.707, "shadow_only": true, "success_rate": 94.87, "ticker": "ADI", "timing_score": 0.708, "top_candidates": [{"current_drop_pct": 0.62, "early_entry_score": 0.86, "early_reclaim_pct": 66.6, "matched_signals": 39, "recovery_stability_score": 0.707, "success_rate": 94.87, "ticker": "ADI", "timing_score": 0.708, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-23T10:00:06.140810-05:00 early_entry_1000 early_entry_shadow {"contract_symbol": "NXPI270219C00270000", "current_drop_pct": 0.59, "early_entry_score": 0.764, "early_reclaim_pct": 68.2, "entry_ask": 18.7, "entry_bid": 15.2, "entry_mode": "early", "entry_option_price": 16.95, "hypothetical_budget": 17004.45, "hypothetical_contracts": 10, "matched_signals": 37, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 7.0, "option_spread_pct": 20.65, "option_volume": 12.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.683, "shadow_only": true, "success_rate": 91.89, "ticker": "NXPI", "timing_score": 0.622, "top_candidates": [{"current_drop_pct": 0.59, "early_entry_score": 0.764, "early_reclaim_pct": 68.2, "matched_signals": 37, "recovery_stability_score": 0.683, "success_rate": 91.89, "ticker": "NXPI", "timing_score": 0.622, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-23T09:35:06.557977-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {'saved': 91, 'empty': 2}
2026-12-23T09:30:05.171534-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {'saved': 91, 'empty': 2}
2026-12-23T09:25:05.542020-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {'saved': 91, 'empty': 2}
2026-12-23T09:20:06.006655-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {'saved': 91, 'empty': 2}
2026-12-23T09:15:06.363018-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {'saved': 91, 'empty': 2}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261223102005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261223102005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261223102005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261223102005)

</details>
