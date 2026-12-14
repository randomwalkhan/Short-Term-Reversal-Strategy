# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-14 10:36:06 EST`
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

- Cash: `$43,523.30`
- Equity: `$87,798.30`
- Realized PnL: `$75,210.80`
- Unrealized PnL: `$2,587.50`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  CRWD     option         option CRWD270115C00232500       2026-12-11                   1     23     41687.5                 44275.0        18.12          19.25      232.04         237.2          bid_ask_mid                      19.25                bid_ask_mid                    True          2587.5                   6.21         84.21               38              1.08         63.41           64.61                   87.9                 524.0          236.0               0.06                      ok
```

## Today's Closed Trades (2026-12-14)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
   APP           90.48               21            2.68              8.41        444.93                71.04         0.548          pass              0.460             17.3                           0.210                6.75              0.829                                 ok            True                  False
  META           82.86               35            0.77              3.71        685.23                50.01         0.524          pass              0.406             37.0                           0.217                7.59              0.676                                 ok            True                  False
   HON           93.55               31            0.61              0.98        227.34                30.46         0.506          pass              0.677             41.7                           0.323               -0.80             -0.255                                 ok            True                  False
  IDXX          100.00               19            1.60              7.95        707.17                22.56         0.506          pass              0.573             20.9                           0.299               -1.41             -0.091                                 ok            True                  False
  MPWR           73.68               38            0.23              2.18       1360.28               109.09         0.743          pass              0.516             84.9                           0.486                3.21             -0.351                                 ok           False                  False
   ADI           92.86               42            0.08              0.20        338.53                97.65         0.742          pass              0.897             93.3                           0.739               -3.27             -0.764            downtrend_blocked_slope           False                  False
  KLAC           72.22               36            0.29              0.28        141.98                91.14         0.682          pass              0.502             86.8                           0.557               -2.93             -0.771            downtrend_blocked_slope           False                  False
   TXN           90.00               30            1.05              2.03        274.98                78.66         0.678          pass              0.584             38.7                           0.356               -4.04             -0.663            downtrend_blocked_slope           False                  False
  MCHP           83.87               31            0.74              0.31         59.37                81.86         0.673          pass              0.505             64.8                           0.409               -4.65             -0.945            downtrend_blocked_slope           False                  False
  LRCX           71.05               38            0.12              0.15        182.08                91.65         0.672          pass              0.534             93.5                           0.594               -8.01             -1.358            downtrend_blocked_slope           False                  False
  INTC           64.29               42            0.42              0.16         54.58                95.42         0.647          pass              0.473             69.3                           0.395               -8.07             -1.436            downtrend_blocked_slope           False                  False
  COST          100.00                1            0.86              6.30       1046.18                17.14         0.642          pass              0.613             49.7                           0.594               -3.69             -0.367 downtrend_blocked_slope_and_streak           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-14T10:36:06.534824-05:00 early_entry_1035 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-14T03:00:43.048893-05:00     data_refresh       data_refresh                                             {'saved': 91, 'empty': 2}
2026-12-12T02:55:06.120373-05:00   share_ext_0255      market_closed                           {"holiday_name": null, "reason": "weekend"}
2026-12-12T02:50:05.673983-05:00   share_ext_0250      market_closed                           {"holiday_name": null, "reason": "weekend"}
2026-12-12T02:45:03.550859-05:00   share_ext_0245      market_closed                           {"holiday_name": null, "reason": "weekend"}
2026-12-12T02:40:04.827450-05:00   share_ext_0240      market_closed                           {"holiday_name": null, "reason": "weekend"}
2026-12-12T02:35:06.739562-05:00   share_ext_0235      market_closed                           {"holiday_name": null, "reason": "weekend"}
2026-12-12T02:30:05.579195-05:00   share_ext_0230      market_closed                           {"holiday_name": null, "reason": "weekend"}
2026-12-12T02:25:04.348542-05:00   share_ext_0225      market_closed                           {"holiday_name": null, "reason": "weekend"}
2026-12-12T02:20:05.603462-05:00   share_ext_0220      market_closed                           {"holiday_name": null, "reason": "weekend"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261214103606)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261214103606)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261214103606)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261214103606)

</details>
