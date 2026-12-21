# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-21 09:30:06 EST`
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

- Cash: `$40,438.65`
- Equity: `$73,576.15`
- Realized PnL: `$63,151.15`
- Unrealized PnL: `$425.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode        instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
    MU     option         option MU270129C00800000       2026-12-18                   1      5     32712.5                 33137.5        65.42          66.28      801.24         797.5          bid_ask_mid                      66.28                bid_ask_mid                    True           425.0                    1.3         81.82               11              6.81         59.03           64.12                 125.49                 126.0          349.0               0.05                      ok
```

## Today's Closed Trades (2026-12-21)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
   ADI           94.29               35            0.83              2.12        366.24               102.76         0.742          pass              0.683             20.5                           0.301                7.33              0.773                  ok            True                  False
   TXN           90.32               31            0.83              1.73        299.16                85.65         0.684          pass              0.631             49.3                           0.465                8.43              0.694                  ok            True                  False
  MCHP           80.00               30            1.02              0.46         64.31                86.35         0.679          pass              0.336             45.0                           0.352                5.43              0.730                  ok            True                  False
  NXPI           91.89               37            0.61              1.17        273.09                79.05         0.654          pass              0.563              0.0                           0.350                5.71              0.603                  ok            True                  False
  AMGN          100.00               20            0.74              2.48        474.48                29.81         0.578          pass              0.627             34.3                           0.342               -1.92             -0.222                  ok            True                  False
  CTAS           88.89               18            1.00              1.57        223.82                23.00         0.530          pass              0.343              0.0                           0.250                0.96              0.055                  ok            True                  False
  SOXL           66.67               36            1.43              0.45         45.11               284.77         0.941          pass              0.453             61.8                           0.819               33.84              3.318                  ok           False                  False
  MPWR           75.00               40            0.25              2.72       1536.50               117.48         0.732          pass              0.513             79.8                           0.544               17.33              1.753                  ok           False                  False
  DRAM           66.67               39            0.13              0.04         41.93               119.20         0.730          pass              0.266              0.0                           0.365                5.89              0.634                  ok           False                  False
    MU           68.57               35            1.10              6.21        803.71               127.80         0.704          pass              0.237              0.0                           0.389               17.60              2.055                  ok           False                  False
  MRVL           78.57               42            0.11              0.14        175.14               108.35         0.685          pass              0.545             92.1                           0.765               19.28              1.991                  ok           False                  False
   STX           72.09               43            0.46              1.96        612.73               114.18         0.669          pass              0.460             64.3                           0.400               19.85              2.119                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et           slot    event_type                                      detail
2026-12-21T03:00:06.114976-05:00   data_refresh  data_refresh                   {'saved': 91, 'empty': 2}
2026-12-19T02:55:06.459049-05:00 share_ext_0255 market_closed {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:50:06.882605-05:00 share_ext_0250 market_closed {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:45:05.958116-05:00 share_ext_0245 market_closed {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:40:01.720956-05:00 share_ext_0240 market_closed {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:35:06.859276-05:00 share_ext_0235 market_closed {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:30:06.211118-05:00 share_ext_0230 market_closed {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:25:06.464340-05:00 share_ext_0225 market_closed {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:20:06.654049-05:00 share_ext_0220 market_closed {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:15:06.134075-05:00 share_ext_0215 market_closed {"holiday_name": null, "reason": "weekend"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261221093006)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261221093006)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261221093006)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261221093006)

</details>
