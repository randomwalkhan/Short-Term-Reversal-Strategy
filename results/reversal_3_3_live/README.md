# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-11 15:35:06 EST`
Last processed slot: `manage_1530`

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
- Equity: `$84,348.30`
- Realized PnL: `$75,210.80`
- Unrealized PnL: `$-862.50`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  CRWD     option         option CRWD270115C00232500       2026-12-11                   0     23     41687.5                 40825.0        18.12          17.75      232.04        231.37          bid_ask_mid                      17.75                bid_ask_mid                    True          -862.5                  -2.07         84.21               38              1.08         63.41           62.98                   87.9                 524.0          236.0               0.06                      ok
```

## Today's Closed Trades (2026-12-11)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
  CRWD           83.87               31            1.57              2.58        233.46                87.90         0.602          pass              0.371             22.6                           0.264                6.30              0.460                                 ok            True                  False
   TRI           95.00               20            1.22              0.91        106.00                41.28         0.562          pass              0.591             22.8                           0.388               -5.93             -0.124                                 ok            True                  False
   MAR          100.00               21            0.73              2.16        420.36                19.29         0.521          pass              0.575             16.6                           0.209               -0.67             -0.011                                 ok            True                  False
  INSM           86.67               45            0.02              0.02        170.39                82.77         0.715          pass              0.618             56.3                           0.450               -0.04             -0.013                                 ok           False                  False
    ZS           77.42               31            1.58              2.91        261.08                97.90         0.638          pass              0.307             34.5                           0.352                7.80              0.600                                 ok           False                  False
  COST          100.00                1            1.00              7.49       1063.11                16.15         0.625          pass              0.536             24.5                           0.170               -3.84             -0.219           downtrend_blocked_streak           False                  False
   KHC           88.89                9            0.90              0.16         24.93                33.06         0.602          pass              0.327             10.0                           0.169               -4.98             -0.165                                 ok           False                  False
  SNPS           72.73               22            1.84              5.70        439.93                64.24         0.561          pass              0.236             33.4                           0.215                3.37              0.317                                 ok           False                  False
   EXC           75.00                4            1.20              0.37         44.28                14.05         0.552          pass              0.076              7.0                           0.156               -5.04             -0.345 downtrend_blocked_slope_and_streak           False                  False
  INTU           80.49               41            0.16              0.31        279.18                59.37         0.547          pass              0.542             91.6                           0.791                2.55              0.381                                 ok           False                  False
  SBUX           93.75               16            1.18              0.86        103.82                28.27         0.542          pass              0.477              5.4                           0.119               -5.37             -0.484 downtrend_blocked_slope_and_streak           False                  False
 GOOGL           70.00               20            1.29              2.46        270.92                47.13         0.541          pass              0.314             64.5                           0.725               -2.29             -0.616 downtrend_blocked_slope_and_streak           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                  detail
2026-12-11T15:10:04.293045-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                         {"reason": "already_processed"}
2026-12-11T15:05:06.170551-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                         {"reason": "already_processed"}
2026-12-11T15:00:05.684187-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                         {"reason": "already_processed"}
2026-12-11T14:55:04.311648-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                         {"reason": "already_processed"}
2026-12-11T14:50:05.308017-05:00       entry_1500              entry {"allocated_cash": 41687.5, "asset_type": "option", "contract_symbol": "CRWD270115C00232500", "contracts": 23, "early_entry_score": 0.499, "entry_mode": "regular", "entry_option_price": 18.125, "execution_mode": "option", "matched_signals": 38, "option_liquidity_status": "ok", "option_open_interest": 524.0, "option_spread_pct": 5.79, "option_volume": 236.0, "success_rate": 84.21, "ticker": "CRWD", "timing_score": 0.587}
2026-12-11T14:50:05.308017-05:00       entry_1500     timing_overlay                                                                                                                                                                                                                                                                                                                            {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-11", "training_samples": 6120, "window": 5}
2026-12-11T12:00:05.129133-05:00 early_entry_1200 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:55:05.324073-05:00 early_entry_1155 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:50:05.225432-05:00 early_entry_1150 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:45:04.375186-05:00 early_entry_1145 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261211153506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261211153506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261211153506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261211153506)

</details>
