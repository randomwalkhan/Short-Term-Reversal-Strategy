# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-24 10:05:06 EST`
Last processed slot: `manage_1000`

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

- Cash: `$34,008.90`
- Equity: `$68,648.90`
- Realized PnL: `$56,648.90`
- Unrealized PnL: `$2,000.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  QCOM     option         option QCOM270219C00150000       2026-12-22                   2     16     32640.0                 34640.0         20.4          21.65      162.15         165.7          bid_ask_mid                      21.65                bid_ask_mid                    True          2000.0                   6.13         80.77               26              1.82          53.8           53.83                  70.59                1040.0           21.0               0.04                      ok
```

## Today's Closed Trades (2026-12-24)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score     timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day      trend_health_status  call_candidate  early_entry_candidate
   STX           72.73               44            0.10              0.44        605.92                93.80         0.661              pass              0.535             89.7                           0.588               12.56              2.065                       ok           False                  False
   WDC           80.95               42            0.16              0.39        362.45                88.25         0.646              pass              0.532             80.7                           0.518               14.89              2.229                       ok           False                  False
  LRCX           73.17               41            0.13              0.16        181.21                81.58         0.634              pass              0.529             88.7                           0.705               -5.57              0.188                       ok           False                  False
  KLAC           72.22               36            0.37              0.36        140.41                78.88         0.624              pass              0.430             64.6                           0.528               -2.47              0.293                       ok           False                  False
  AMAT           66.67               39            0.26              0.56        301.88                78.13         0.614              pass              0.489             78.0                           0.704               -7.56             -0.046                       ok           False                  False
  MRVL           77.50               40            0.72              0.83        164.23                87.20         0.609              pass              0.439             59.4                           0.582                6.19              1.487                       ok           False                  False
   CEG           85.37               41            0.08              0.16        281.59                53.86         0.582              pass              0.642             80.2                           0.463               16.14              2.290                       ok           False                  False
  TTWO           90.48               42            0.08              0.12        211.25                57.07         0.567              pass              0.644             35.9                           0.210              -12.22             -1.088  downtrend_blocked_slope           False                  False
   EXC           75.00               20            0.14              0.04         43.67                14.33         0.548              pass              0.232             36.8                           0.275               -3.39             -0.205 downtrend_blocked_streak           False                  False
  ASML           74.36               39            0.29              2.78       1363.82                51.34         0.541              pass              0.415             55.9                           0.607                3.96              0.929                       ok           False                  False
  ROST           83.33               36            0.49              0.67        195.87                31.10         0.448   below_threshold              0.307              0.0                           0.150                0.11              0.273                       ok           False                  False
  AAPL             NaN                0            0.00              0.00        344.76                21.49           NaN no_signal_history                NaN              NaN                           0.538               -2.13             -0.029 downtrend_blocked_streak           False                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                   detail
2026-12-24T10:05:06.054869-05:00 early_entry_1005      early_entry_shadow                                                                                                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-24T10:00:05.265034-05:00 early_entry_1000      early_entry_shadow                                                                                                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-23T15:10:05.658869-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                          {"reason": "already_processed"}
2026-12-23T15:05:05.091543-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                          {"reason": "already_processed"}
2026-12-23T15:00:05.647730-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                          {"reason": "already_processed"}
2026-12-23T14:55:04.774136-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                          {"reason": "already_processed"}
2026-12-23T14:50:06.561370-05:00       entry_1500           entry_skipped                                                                                                                                                                                                                   {"reason": "no_trade_after_option_and_timing_filters"}
2026-12-23T14:50:06.561370-05:00       entry_1500 entry_candidate_skipped {"early_entry_score": 0.532, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 15.0, "option_spread_pct": 20.69, "option_volume": 10.0, "reason": "no_trade_low_option_liquidity", "ticker": "ABNB", "timing_score": 0.504}
2026-12-23T14:50:06.561370-05:00       entry_1500 entry_candidate_skipped  {"early_entry_score": 0.512, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 1.0, "option_spread_pct": 24.94, "option_volume": 12.0, "reason": "no_trade_low_option_liquidity", "ticker": "SNPS", "timing_score": 0.583}
2026-12-23T14:50:06.561370-05:00       entry_1500          timing_overlay                                                                                                                                                             {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-23", "training_samples": 6081, "window": 5}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261224100506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261224100506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261224100506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261224100506)

</details>
