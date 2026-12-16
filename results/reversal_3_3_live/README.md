# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-16 09:30:05 EST`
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
   PEP     option         option PEP270115C00140000       2026-12-15                   1    129     38442.0                 37539.0         2.98           2.91       137.9        134.85     last_price_stale                        NaN                unavailable                   False          -903.0                  -2.35         90.91               11              0.66         25.15            3.13                  22.93                8290.0          487.0               0.11                      ok
```

## Today's Closed Trades (2026-12-16)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
  DXCM           86.11               36            0.92              0.50         76.55                72.06         0.621          pass              0.398              0.0                           0.350              -10.62             -0.062                                 ok            True                  False
  CHTR           94.12               34            1.37              1.67        172.76                66.50         0.569          pass              0.597              1.2                           0.270               12.34              1.593                                 ok            True                  False
 CMCSA           93.75               16            1.59              0.29         25.67                38.99         0.551          pass              0.511             16.3                           0.244                0.36              0.373                                 ok            True                  False
  CPRT           89.19               37            0.72              0.16         32.66                46.97         0.522          pass              0.686             69.5                           0.463                9.56              1.672                                 ok            True                  False
  CTAS           89.47               19            0.90              1.36        215.95                19.79         0.514          pass              0.364              0.0                           0.250               -4.05             -0.223                                 ok            True                  False
   KHC          100.00                3            1.86              0.31         23.52                34.31         0.608          pass              0.461              0.0                           0.197               -7.71             -0.792 downtrend_blocked_slope_and_streak           False                  False
  AMGN          100.00               19            0.76              2.46        463.03                32.67         0.596          pass              0.520              0.0                           0.188               -4.53             -0.426            downtrend_blocked_slope           False                  False
  SHOP           88.37               43            0.17              0.20        168.43                70.33         0.579          pass              0.718             79.0                           0.514               18.01              1.946                                 ok           False                  False
   ADP          100.00                8            1.38              2.91        299.46                21.95         0.577          pass              0.458              0.0                           0.207               -5.93             -0.570 downtrend_blocked_slope_and_streak           False                  False
  TTWO           91.30               23            1.63              2.37        206.66                62.85         0.576          pass              0.466              6.9                           0.177              -14.98             -1.416            downtrend_blocked_slope           False                  False
  MSTR           65.62               32            2.78              1.11         56.29               105.27         0.576          pass              0.238             11.2                           0.227              -34.29             -3.101 downtrend_blocked_slope_and_streak           False                  False
   LIN           92.31               13            0.77              2.63        486.75                21.38         0.568          pass              0.414              3.0                           0.178               -7.18             -0.856 downtrend_blocked_slope_and_streak           False                  False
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

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261216093005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261216093005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261216093005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261216093005)

</details>
