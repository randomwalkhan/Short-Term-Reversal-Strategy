# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-16 10:20:05 EST`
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

- Cash: `$73,151.15`
- Equity: `$73,151.15`
- Realized PnL: `$63,151.15`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-16)

```text
ticker asset_type execution_mode         instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct           exit_reason
   PEP     option         option PEP270115C00140000    129          2026-12-15         2026-12-16         2.98       2.682 -3844.2       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
  DXCM           86.49               37            0.83              0.44         76.57                72.06         0.613          pass              0.610             65.4                           0.710              -10.54             -0.057                                 ok            True                  False
  CHTR           94.59               37            1.18              1.43        172.86                66.50         0.561          pass              0.673             16.0                           0.196               12.56              1.602                                 ok            True                  False
   KHC          100.00                3            1.76              0.29         23.51                34.31         0.613          pass              0.498             12.3                           0.136               -7.66             -0.790 downtrend_blocked_slope_and_streak           False                  False
   ADP          100.00                9            1.24              2.60        299.59                21.95         0.574          pass              0.577             40.0                           0.642               -5.79             -0.563 downtrend_blocked_slope_and_streak           False                  False
  TTWO          100.00               16            2.59              3.77        206.07                62.85         0.571          pass              0.521              8.1                           0.165              -15.81             -1.460            downtrend_blocked_slope           False                  False
   HON          100.00                9            1.97              3.00        216.00                32.21         0.571          pass              0.457              0.0                           0.157               -9.85             -0.932            downtrend_blocked_slope           False                  False
  SHOP           88.10               42            0.22              0.26        168.41                70.33         0.569          pass              0.743             90.2                           0.838               17.95              1.944                                 ok           False                  False
  COST           50.00                4            0.59              4.16       1010.03                18.23         0.561          pass              0.235             59.7                           0.629               -7.74             -0.927 downtrend_blocked_slope_and_streak           False                  False
   EXC           72.73               11            0.43              0.13         42.74                14.45         0.549          pass              0.239             59.2                           0.624               -6.75             -0.847 downtrend_blocked_slope_and_streak           False                  False
  SBUX           87.50                8            1.82              1.31        102.34                27.29         0.548          pass              0.312             19.0                           0.234               -8.16             -0.884 downtrend_blocked_slope_and_streak           False                  False
  FAST           88.24               17            1.14              0.41         51.14                28.04         0.545          pass              0.427             35.4                           0.443               -4.75             -0.551            downtrend_blocked_slope           False                  False
   TRI           90.00               10            2.46              1.71         99.01                44.03         0.540          pass              0.355             11.6                           0.184              -11.51             -1.109 downtrend_blocked_slope_and_streak           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    detail
2026-12-16T10:20:05.044880-05:00 early_entry_1020 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T10:15:06.630071-05:00 early_entry_1015 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T10:10:06.767117-05:00 early_entry_1010 early_entry_shadow {"current_drop_pct": 0.55, "early_entry_score": 0.722, "early_reclaim_pct": 76.6, "entry_mode": "early", "error": "CPRT: no call expiries found in the 21-40 trading-day window.", "matched_signals": 38, "reason": "shadow_option_unavailable", "recovery_stability_score": 0.731, "shadow_only": true, "success_rate": 89.47, "ticker": "CPRT", "timing_score": 0.526, "top_candidates": [{"current_drop_pct": 0.55, "early_entry_score": 0.722, "early_reclaim_pct": 76.6, "matched_signals": 38, "recovery_stability_score": 0.731, "success_rate": 89.47, "ticker": "CPRT", "timing_score": 0.526, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-16T10:05:05.027733-05:00 early_entry_1005 early_entry_shadow   {"current_drop_pct": 0.57, "early_entry_score": 0.72, "early_reclaim_pct": 76.0, "entry_mode": "early", "error": "CPRT: no call expiries found in the 21-40 trading-day window.", "matched_signals": 38, "reason": "shadow_option_unavailable", "recovery_stability_score": 0.745, "shadow_only": true, "success_rate": 89.47, "ticker": "CPRT", "timing_score": 0.525, "top_candidates": [{"current_drop_pct": 0.57, "early_entry_score": 0.72, "early_reclaim_pct": 76.0, "matched_signals": 38, "recovery_stability_score": 0.745, "success_rate": 89.47, "ticker": "CPRT", "timing_score": 0.525, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-16T10:00:04.886401-05:00 early_entry_1000 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T09:50:05.083037-05:00      manage_1000               exit                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           {"asset_type": "option", "contract_symbol": "PEP270115C00140000", "fill_price": 2.682, "pnl": -3844.2, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "PEP"}
2026-12-16T08:25:06.016804-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 {'saved': 91, 'empty': 2}
2026-12-16T08:20:06.113240-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 {'saved': 91, 'empty': 2}
2026-12-16T08:15:04.957035-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 {'saved': 91, 'empty': 2}
2026-12-16T08:10:05.930076-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 {'saved': 91, 'empty': 2}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261216102005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261216102005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261216102005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261216102005)

</details>
