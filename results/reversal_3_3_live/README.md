# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-16 09:50:05 EST`
Last processed slot: `manage_1000`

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
  DXCM           86.11               36            0.92              0.50         76.55                72.06         0.613          pass              0.581             61.3                           0.595              -10.62             -0.062                                 ok            True                  False
  SHOP           88.10               42            0.53              0.62        168.25                70.33         0.563          pass              0.576             34.6                           0.239               17.59              1.930                                 ok            True                  False
 CMCSA           90.91               11            1.94              0.35         25.64                38.99         0.554          pass              0.437             28.1                           0.344                0.00              0.357                                 ok            True                  False
  CTAS           90.48               21            0.76              1.15        216.04                19.79         0.509          pass              0.518             38.2                           0.477               -3.92             -0.217                                 ok            True                  False
  INSM           86.96               46            0.02              0.02        170.19                82.18         0.707          pass              0.711             85.0                           0.649               -0.25             -0.025                                 ok           False                  False
   KHC           87.50                8            1.04              0.17         23.57                34.31         0.605          pass              0.406             48.4                           0.471               -6.97             -0.756 downtrend_blocked_slope_and_streak           False                  False
  TTWO          100.00               16            2.13              3.09        206.35                62.85         0.599          pass              0.553             17.8                           0.154              -15.41             -1.439            downtrend_blocked_slope           False                  False
  CHTR           95.56               45            0.10              0.12        173.42                66.50         0.577          pass              0.937             93.0                           0.652               13.79              1.651                                 ok           False                  False
  GILD          100.00                9            1.59              1.72        153.69                29.67         0.561          pass              0.536             26.5                           0.351              -12.31             -1.304 downtrend_blocked_slope_and_streak           False                  False
   ADP          100.00                5            1.93              4.06        298.97                21.95         0.561          pass              0.474              5.8                           0.077               -6.45             -0.595 downtrend_blocked_slope_and_streak           False                  False
   TRI           92.31               13            1.85              1.30         99.18                44.03         0.559          pass              0.496             30.5                           0.418              -10.96             -1.082 downtrend_blocked_slope_and_streak           False                  False
   LIN           88.89                9            1.22              4.17        486.09                21.38         0.559          pass              0.308              5.0                           0.061               -7.60             -0.876 downtrend_blocked_slope_and_streak           False                  False
```

## Recent Events

```text
                    timestamp_et         slot   event_type                                                                                                                                                                          detail
2026-12-16T09:50:05.083037-05:00  manage_1000         exit {"asset_type": "option", "contract_symbol": "PEP270115C00140000", "fill_price": 2.682, "pnl": -3844.2, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "PEP"}
2026-12-16T08:25:06.016804-05:00 data_refresh data_refresh                                                                                                                                                       {'saved': 91, 'empty': 2}
2026-12-16T08:20:06.113240-05:00 data_refresh data_refresh                                                                                                                                                       {'saved': 91, 'empty': 2}
2026-12-16T08:15:04.957035-05:00 data_refresh data_refresh                                                                                                                                                       {'saved': 91, 'empty': 2}
2026-12-16T08:10:05.930076-05:00 data_refresh data_refresh                                                                                                                                                       {'saved': 91, 'empty': 2}
2026-12-16T08:05:06.398636-05:00 data_refresh data_refresh                                                                                                                                                       {'saved': 91, 'empty': 2}
2026-12-16T08:00:05.060510-05:00 data_refresh data_refresh                                                                                                                                                       {'saved': 91, 'empty': 2}
2026-12-16T07:55:05.973753-05:00 data_refresh data_refresh                                                                                                                                                       {'saved': 91, 'empty': 2}
2026-12-16T07:50:06.535597-05:00 data_refresh data_refresh                                                                                                                                                       {'saved': 91, 'empty': 2}
2026-12-16T07:45:05.962889-05:00 data_refresh data_refresh                                                                                                                                                       {'saved': 91, 'empty': 2}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261216095005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261216095005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261216095005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261216095005)

</details>
