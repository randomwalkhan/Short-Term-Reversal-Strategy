# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-16 09:40:05 EST`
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
   PEP     option         option PEP270115C00140000       2026-12-15                   1    129     38442.0                 37539.0         2.98           2.91       137.9         135.1     last_price_stale                        NaN                unavailable                   False          -903.0                  -2.35         90.91               11              0.66         25.15            3.13                  22.93                8290.0          487.0               0.11                      ok
```

## Today's Closed Trades (2026-12-16)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
  DXCM           81.48               27            1.31              0.70         76.46                72.06         0.639          pass              0.352             45.2                           0.447              -10.97             -0.079                                 ok            True                  False
  CHTR           95.12               41            0.52              0.64        173.20                66.50         0.576          pass              0.845             62.6                           0.474               13.30              1.632                                 ok            True                  False
 CMCSA           91.67               12            1.88              0.34         25.64                38.99         0.553          pass              0.451             23.6                           0.253                0.06              0.359                                 ok            True                  False
  CPRT           89.74               39            0.52              0.12         32.68                46.97         0.522          pass              0.739             77.9                           0.700                9.78              1.681                                 ok            True                   True
  CTAS           87.50               16            1.08              1.63        215.83                19.79         0.518          pass              0.329             12.4                           0.113               -4.23             -0.232                                 ok            True                  False
  INSM           86.96               46            0.02              0.02        170.19                82.18         0.707          pass              0.711             85.0                           0.665               -0.25             -0.025                                 ok           False                  False
   KHC           90.00               10            0.95              0.16         23.58                34.31         0.601          pass              0.488             53.6                           0.454               -6.85             -0.751 downtrend_blocked_slope_and_streak           False                  False
  TTWO          100.00               16            2.18              3.17        206.32                62.85         0.596          pass              0.547             15.8                           0.188              -15.46             -1.441            downtrend_blocked_slope           False                  False
  MSTR           62.96               27            3.08              1.23         56.23               105.27         0.580          pass              0.236             21.5                           0.251              -34.49             -3.115 downtrend_blocked_slope_and_streak           False                  False
  GILD          100.00                4            1.94              2.10        153.53                29.67         0.573          pass              0.473              5.4                           0.078              -12.63             -1.321 downtrend_blocked_slope_and_streak           False                  False
   ADP          100.00                5            1.83              3.85        299.06                21.95         0.567          pass              0.488             10.4                           0.206               -6.36             -0.590 downtrend_blocked_slope_and_streak           False                  False
   EXC           75.00                8            0.56              0.17         42.73                14.45         0.564          pass              0.197             47.0                           0.490               -6.87             -0.853 downtrend_blocked_slope_and_streak           False                  False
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

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261216094005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261216094005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261216094005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261216094005)

</details>
