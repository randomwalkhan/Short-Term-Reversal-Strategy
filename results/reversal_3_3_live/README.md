# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-21 09:40:04 EST`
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
- Equity: `$73,613.65`
- Realized PnL: `$63,151.15`
- Unrealized PnL: `$462.50`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode        instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
    MU     option         option MU270129C00800000       2026-12-18                   1      5     32712.5                 33175.0        65.42          66.35      801.24        798.04     last_price_stale                        NaN                unavailable                   False           462.5                   1.41         81.82               11              6.81         59.03            0.39                 125.49                 126.0          349.0               0.05                      ok
```

## Today's Closed Trades (2026-12-21)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
   ADI           93.55               31            1.03              2.65        366.01               102.76         0.751          pass              0.601              8.1                           0.104                7.11              0.764                                 ok            True                  False
   TXN           87.50               24            1.49              3.14        298.56                85.65         0.684          pass              0.402             13.3                           0.273                7.70              0.663                                 ok            True                  False
  MCHP           80.00               30            1.00              0.45         64.32                86.35         0.678          pass              0.360             52.9                           0.413                5.46              0.731                                 ok            True                  False
  NXPI           89.29               28            1.31              2.51        272.51                79.05         0.658          pass              0.482             16.3                           0.219                4.96              0.571                                 ok            True                  False
   WDC           80.49               41            1.14              2.90        363.86               109.36         0.616          pass              0.416             47.3                           0.393               20.79              2.417                                 ok            True                  False
  SOXL           63.33               30            4.28              1.36         44.72               284.77         0.898          pass              0.270             15.6                           0.332               29.98              3.184                                 ok           False                  False
  DRAM           66.67               36            0.61              0.18         41.87               119.20         0.716          pass              0.380             45.1                           0.393                5.38              0.612                                 ok           False                  False
  MPWR           69.70               33            1.32             14.25       1531.56               117.48         0.708          pass              0.294             23.4                           0.369               16.07              1.704                                 ok           False                  False
    MU           68.57               35            0.91              5.16        804.16               127.80         0.705          pass              0.413             58.6                           0.551               17.83              2.064                                 ok           False                  False
  MSTR           68.89               45            0.74              0.31         59.02               112.28         0.634          pass              0.451             62.4                           0.691               -9.77             -1.640 downtrend_blocked_slope_and_streak           False                  False
  MRVL           74.29               35            1.81              2.22        174.25               108.35         0.622          pass              0.308             26.3                           0.371               17.26              1.913                                 ok           False                  False
  QCOM           76.19               21            2.00              2.36        167.84                75.94         0.613          pass              0.215             26.9                           0.362                6.12              0.662                                 ok           False                  False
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

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261221094004)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261221094004)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261221094004)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261221094004)

</details>
