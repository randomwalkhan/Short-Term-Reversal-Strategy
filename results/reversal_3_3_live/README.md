# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-21 09:35:06 EST`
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
    MU     option         option MU270129C00800000       2026-12-18                   1      5     32712.5                 33137.5        65.42          66.28      801.24        795.37          bid_ask_mid                      66.28                bid_ask_mid                    True           425.0                    1.3         81.82               11              6.81         59.03           65.74                 125.49                 126.0          349.0               0.05                      ok
```

## Today's Closed Trades (2026-12-21)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
   ADI           94.74               38            0.63              1.61        366.46               102.76         0.736          pass              0.785             44.1                           0.365                7.54              0.782                                 ok            True                  False
   TXN           88.89               27            1.14              2.39        298.87                85.65         0.688          pass              0.509             29.9                           0.297                8.08              0.679                                 ok            True                  False
  NXPI           90.91               33            1.08              2.07        272.70                79.05         0.646          pass              0.554             15.2                           0.131                5.21              0.581                                 ok            True                  False
   PEP           93.75               16            0.56              0.55        139.14                20.81         0.572          pass              0.504             13.3                           0.280                0.68              0.140                                 ok            True                  False
  SOXL           62.50               32            3.11              0.99         44.88               284.77         0.920          pass              0.290             17.1                           0.385               31.56              3.240                                 ok           False                  False
  MPWR           72.22               36            0.54              5.86       1535.16               117.48         0.736          pass              0.416             56.5                           0.481               16.98              1.740                                 ok           False                  False
  DRAM           66.67               36            0.49              0.14         41.88               119.20         0.723          pass              0.397             50.5                           0.445                5.51              0.618                                 ok           False                  False
    MU           68.57               35            1.36              7.66        803.09               127.80         0.683          pass              0.350             38.4                           0.415               17.30              2.043                                 ok           False                  False
  MCHP           78.57               28            1.15              0.52         64.29                86.35         0.680          pass              0.326             46.0                           0.268                5.30              0.725                                 ok           False                  False
  MRVL           76.32               38            1.40              1.71        174.47               108.35         0.635          pass              0.301             16.9                           0.387               17.75              1.932                                 ok           False                  False
  MSTR           68.09               47            0.61              0.25         59.04               112.28         0.629          pass              0.471             69.2                           0.712               -9.65             -1.634 downtrend_blocked_slope_and_streak           False                  False
  AMAT           62.96               27            2.12              4.87        326.17                97.27         0.625          pass              0.250             24.7                           0.365                2.96              0.260                                 ok           False                  False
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

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261221093506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261221093506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261221093506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261221093506)

</details>
