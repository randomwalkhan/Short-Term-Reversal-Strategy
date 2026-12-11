# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-11 15:05:06 EST`
Last processed slot: `entry_1500`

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
- Equity: `$85,095.80`
- Realized PnL: `$75,210.80`
- Unrealized PnL: `$-115.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  CRWD     option         option CRWD270115C00232500       2026-12-11                   0     23     41687.5                 41572.5        18.12          18.08      232.04        230.92          bid_ask_mid                      18.08                bid_ask_mid                    True          -115.0                  -0.28         84.21               38              1.08         63.41            65.2                   87.9                 524.0          236.0               0.06                      ok
```

## Today's Closed Trades (2026-12-11)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
   KHC           92.31               13            0.58              0.10         24.96                33.06         0.603          pass              0.419              3.3                           0.228               -4.67             -0.151                                 ok            True                  False
  CRWD           83.87               31            1.55              2.54        233.48                87.90         0.603          pass              0.375             23.8                           0.212                6.32              0.461                                 ok            True                  False
   TRI           95.65               23            1.04              0.78        106.06                41.28         0.554          pass              0.644             34.1                           0.526               -5.76             -0.116                                 ok            True                  False
  SNPS           81.25               32            1.09              3.39        440.92                64.24         0.554          pass              0.417             60.4                           0.404                4.16              0.351                                 ok            True                  False
  INTU           80.00               40            0.73              1.43        278.70                59.37         0.518          pass              0.436             61.4                           0.372                1.96              0.355                                 ok            True                  False
  INSM           86.67               45            0.00              0.00        170.40                82.77         0.716          pass              0.749            100.0                           0.578               -0.02             -0.012                                 ok           False                  False
  COST          100.00                2            0.65              4.82       1064.25                16.15         0.638          pass              0.618             51.4                           0.484               -3.50             -0.203           downtrend_blocked_streak           False                  False
    ZS           75.86               29            1.80              3.30        260.91                97.90         0.636          pass              0.267             25.5                           0.225                7.57              0.590                                 ok           False                  False
   EXC           83.33                6            1.11              0.35         44.29                14.05         0.558          pass              0.164              6.6                           0.254               -4.96             -0.341 downtrend_blocked_slope_and_streak           False                  False
   AEP           87.50                8            1.16              1.01        123.64                19.41         0.551          pass              0.279              7.8                           0.216               -3.95             -0.347            downtrend_blocked_slope           False                  False
 GOOGL           76.47               17            1.73              3.30        270.57                47.13         0.544          pass              0.258             52.5                           0.494               -2.72             -0.636 downtrend_blocked_slope_and_streak           False                  False
   XEL          100.00                1            2.39              1.30         77.34                13.93         0.531          pass              0.453              0.0                           0.198               -6.67             -0.575 downtrend_blocked_slope_and_streak           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                  detail
2026-12-11T15:05:06.170551-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                         {"reason": "already_processed"}
2026-12-11T15:00:05.684187-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                         {"reason": "already_processed"}
2026-12-11T14:55:04.311648-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                         {"reason": "already_processed"}
2026-12-11T14:50:05.308017-05:00       entry_1500              entry {"allocated_cash": 41687.5, "asset_type": "option", "contract_symbol": "CRWD270115C00232500", "contracts": 23, "early_entry_score": 0.499, "entry_mode": "regular", "entry_option_price": 18.125, "execution_mode": "option", "matched_signals": 38, "option_liquidity_status": "ok", "option_open_interest": 524.0, "option_spread_pct": 5.79, "option_volume": 236.0, "success_rate": 84.21, "ticker": "CRWD", "timing_score": 0.587}
2026-12-11T14:50:05.308017-05:00       entry_1500     timing_overlay                                                                                                                                                                                                                                                                                                                            {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-11", "training_samples": 6120, "window": 5}
2026-12-11T12:00:05.129133-05:00 early_entry_1200 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:55:05.324073-05:00 early_entry_1155 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:50:05.225432-05:00 early_entry_1150 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:45:04.375186-05:00 early_entry_1145 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:40:06.202352-05:00 early_entry_1140 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261211150506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261211150506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261211150506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261211150506)

</details>
