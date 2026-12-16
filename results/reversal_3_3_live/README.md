# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-16 09:45:04 EST`
Last processed slot: `manual`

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
- Equity: `$60,870.35`
- Realized PnL: `$66,995.35`
- Unrealized PnL: `$-16,125.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode         instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
   PEP     option         option PEP270115C00140000       2026-12-15                   1    129     38442.0                 22317.0         2.98           1.73       137.9        135.46          bid_ask_mid                       1.73                bid_ask_mid                    True        -16125.0                 -41.95         90.91               11              0.66         25.15           23.85                  22.93                8290.0          487.0               0.11                      ok
```

## Today's Closed Trades (2026-12-16)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
  DXCM           83.33               30            1.18              0.63         76.49                72.06         0.631          pass              0.437             50.7                           0.492              -10.85             -0.073                                 ok            True                  False
 CMCSA           90.91               11            1.95              0.35         25.64                38.99         0.554          pass              0.415             20.7                           0.192               -0.01              0.356                                 ok            True                  False
  CTAS           91.30               23            0.57              0.87        216.16                19.79         0.509          pass              0.599             53.4                           0.554               -3.74             -0.208                                 ok            True                  False
  REGN           96.30               27            0.89              6.27       1007.77                29.44         0.507          pass              0.626             20.7                           0.300                0.29              0.076                                 ok            True                  False
  INSM           86.67               45            0.03              0.04        170.18                82.18         0.711          pass              0.674             75.0                           0.599               -0.26             -0.025                                 ok           False                  False
   KHC           91.67               12            0.66              0.11         23.60                34.31         0.608          pass              0.589             68.0                           0.563               -6.57             -0.737 downtrend_blocked_slope_and_streak           False                  False
  SHOP           88.37               43            0.01              0.01        168.52                70.33         0.588          pass              0.779             98.9                           0.599               18.20              1.953                                 ok           False                  False
  TTWO           91.30               23            1.53              2.23        206.73                62.85         0.576          pass              0.568             40.9                           0.387              -14.89             -1.411            downtrend_blocked_slope           False                  False
  GILD          100.00                6            1.67              1.80        153.66                29.67         0.576          pass              0.526             22.8                           0.233              -12.38             -1.308 downtrend_blocked_slope_and_streak           False                  False
  CHTR           95.56               45            0.13              0.16        173.40                66.50         0.575          pass              0.930             90.7                           0.634               13.75              1.650                                 ok           False                  False
  AMGN          100.00               24            0.58              1.88        463.27                32.67         0.574          pass              0.677             42.0                           0.259               -4.36             -0.418            downtrend_blocked_slope           False                  False
  MSTR           64.00               25            3.48              1.38         56.17               105.27         0.571          pass              0.191             11.4                           0.166              -34.76             -3.133 downtrend_blocked_slope_and_streak           False                  False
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

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261216094504)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261216094504)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261216094504)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261216094504)

</details>
