# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-18 15:00:05 EST`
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

- Cash: `$40,438.65`
- Equity: `$73,913.65`
- Realized PnL: `$63,151.15`
- Unrealized PnL: `$762.50`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode        instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
    MU     option         option MU270129C00800000       2026-12-18                   0      5     32712.5                 33475.0        65.42          66.95      801.24         805.9          bid_ask_mid                      66.95                bid_ask_mid                    True           762.5                   2.33         81.82               11              6.81         59.03           58.36                 125.49                 126.0          349.0               0.05                      ok
```

## Today's Closed Trades (2026-12-18)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score   timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
    MU           83.33               12            6.27             37.73        843.64               125.49         0.572            pass              0.290             43.5                           0.600               10.84              1.888                                 ok            True                  False
  AMAT           66.67               39            0.12              0.27        326.45                98.03         0.694            pass              0.555             97.6                           0.804                1.43             -0.082                                 ok           False                  False
  MRVL           75.68               37            1.57              1.95        175.85               110.35         0.663            pass              0.431             61.5                           0.520               14.48              1.469                                 ok           False                  False
  INTC           65.91               44            0.11              0.05         58.57               100.12         0.654            pass              0.558             97.7                           0.814                0.03             -0.129                                 ok           False                  False
  LRCX           75.00               32            1.82              2.54        198.56                99.21         0.654            pass              0.407             65.0                           0.534               -0.24             -0.121                                 ok           False                  False
  MSTR           70.21               47            0.49              0.20         58.71               112.33         0.639            pass              0.542             92.6                           0.594               -9.15             -1.765 downtrend_blocked_slope_and_streak           False                  False
   STX           69.23               26            3.61             15.96        623.94               113.39         0.627            pass              0.295             42.0                           0.452               11.94              1.503                                 ok           False                  False
  INSM           86.05               43            0.05              0.06        170.27                81.18         0.590            pass              0.585             55.0                           0.430               -0.17             -0.026                                 ok           False                  False
   WDC           77.27               22            4.66             12.40        374.71               107.88         0.572            pass              0.242             35.0                           0.415               14.79              1.962                                 ok           False                  False
  DRAM           63.16               19            5.59              1.74         43.66               117.38         0.546            pass              0.224             36.6                           0.577               -0.73              0.325                                 ok           False                  False
  CPRT           88.37               43            0.12              0.03         32.56                46.47         0.514            pass              0.615             46.7                           0.339               14.62              1.513                                 ok           False                  False
  VRTX           92.86               42            0.41              1.51        527.70                42.49         0.488 below_threshold              0.812             73.4                           0.537               -3.86             -0.482            downtrend_blocked_slope           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                             detail
2026-12-18T15:00:05.676509-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                    {"reason": "already_processed"}
2026-12-18T14:55:04.754111-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                    {"reason": "already_processed"}
2026-12-18T14:50:05.861464-05:00       entry_1500              entry {"allocated_cash": 32712.5, "asset_type": "option", "contract_symbol": "MU270129C00800000", "contracts": 5, "early_entry_score": 0.225, "entry_mode": "regular", "entry_option_price": 65.425, "execution_mode": "option", "matched_signals": 11, "option_liquidity_status": "ok", "option_open_interest": 126.0, "option_spread_pct": 5.12, "option_volume": 349.0, "success_rate": 81.82, "ticker": "MU", "timing_score": 0.545}
2026-12-18T14:50:05.861464-05:00       entry_1500     timing_overlay                                                                                                                                                                                                                                                                                                                       {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-18", "training_samples": 6095, "window": 5}
2026-12-18T12:00:05.578057-05:00 early_entry_1200 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:55:04.573546-05:00 early_entry_1155 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:50:05.529625-05:00 early_entry_1150 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:45:04.428203-05:00 early_entry_1145 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:40:06.414518-05:00 early_entry_1140 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:35:05.935560-05:00 early_entry_1135 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261218150005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261218150005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261218150005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261218150005)

</details>
