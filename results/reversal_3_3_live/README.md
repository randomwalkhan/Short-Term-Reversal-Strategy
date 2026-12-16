# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-16 09:35:05 EST`
Last processed slot: `manage_0930`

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

- Cash: `$38,553.35`
- Equity: `$76,092.35`
- Realized PnL: `$66,995.35`
- Unrealized PnL: `$-903.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode         instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
   PEP     option         option PEP270115C00140000       2026-12-15                   1    129     38442.0                 37539.0         2.98           2.91       137.9        135.43     last_price_stale                        NaN                unavailable                   False          -903.0                  -2.35         90.91               11              0.66         25.15            3.13                  22.93                8290.0          487.0               0.11                      ok
```

## Today's Closed Trades (2026-12-16)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
 CMCSA           90.91               11            2.00              0.36         25.64                38.99         0.555          pass              0.353              0.0                           0.037               -0.06              0.354                                 ok            True                  False
  CPRT           88.24               34            0.79              0.18         32.65                46.97         0.535          pass              0.632             66.2                           0.578                9.47              1.669                                 ok            True                  False
  CTAS           90.00               20            0.85              1.28        215.98                19.79         0.510          pass              0.478             31.2                           0.342               -4.00             -0.221                                 ok            True                  False
  VRSK           92.86               28            0.66              0.96        206.90                31.43         0.501          pass              0.716             67.6                           0.750                0.63              0.427                                 ok            True                  False
  INSM           86.36               44            0.04              0.04        170.18                82.18         0.716          pass              0.441              0.0                           0.336               -0.27             -0.026                                 ok           False                  False
  DXCM           66.67               12            2.31              1.24         76.23                72.06         0.653          pass              0.079              0.0                           0.250              -11.87             -0.126                                 ok           False                  False
  AMGN          100.00               17            0.88              2.87        462.85                32.67         0.601          pass              0.507              0.0                           0.179               -4.65             -0.432            downtrend_blocked_slope           False                  False
  TTWO          100.00               16            2.25              3.28        206.28                62.85         0.594          pass              0.499              0.0                           0.150              -15.52             -1.445            downtrend_blocked_slope           False                  False
   KHC           80.00                5            1.40              0.23         23.55                34.31         0.591          pass              0.155             32.0                           0.368               -7.27             -0.771 downtrend_blocked_slope_and_streak           False                  False
  MSTR           64.00               25            3.37              1.34         56.19               105.27         0.582          pass              0.166              2.6                           0.087              -34.68             -3.128 downtrend_blocked_slope_and_streak           False                  False
  GILD          100.00                4            1.92              2.07        153.54                29.67         0.576          pass              0.458              0.0                           0.168              -12.60             -1.320 downtrend_blocked_slope_and_streak           False                  False
  SHOP           88.10               42            0.36              0.42        168.34                70.33         0.574          pass              0.641             55.9                           0.272               17.79              1.937                                 ok           False                  False
```

## Recent Events

```text
                    timestamp_et         slot   event_type                    detail
2026-12-16T08:25:06.016804-05:00 data_refresh data_refresh {'saved': 91, 'empty': 2}
2026-12-16T08:20:06.113240-05:00 data_refresh data_refresh {'saved': 91, 'empty': 2}
2026-12-16T08:15:04.957035-05:00 data_refresh data_refresh {'saved': 91, 'empty': 2}
2026-12-16T08:10:05.930076-05:00 data_refresh data_refresh {'saved': 91, 'empty': 2}
2026-12-16T08:05:06.398636-05:00 data_refresh data_refresh {'saved': 91, 'empty': 2}
2026-12-16T08:00:05.060510-05:00 data_refresh data_refresh {'saved': 91, 'empty': 2}
2026-12-16T07:55:05.973753-05:00 data_refresh data_refresh {'saved': 91, 'empty': 2}
2026-12-16T07:50:06.535597-05:00 data_refresh data_refresh {'saved': 91, 'empty': 2}
2026-12-16T07:45:05.962889-05:00 data_refresh data_refresh {'saved': 91, 'empty': 2}
2026-12-16T07:40:06.684023-05:00 data_refresh data_refresh {'saved': 91, 'empty': 2}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261216093505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261216093505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261216093505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261216093505)

</details>
