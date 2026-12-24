# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-24 10:15:04 EST`
Last processed slot: `early_entry_1015`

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
- Equity: `$69,008.90`
- Realized PnL: `$56,648.90`
- Unrealized PnL: `$2,360.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  QCOM     option         option QCOM270219C00150000       2026-12-22                   2     16     32640.0                 35000.0         20.4          21.88      162.15        165.79          bid_ask_mid                      21.88                bid_ask_mid                    True          2360.0                   7.23         80.77               26              1.82          53.8           55.59                  70.59                1040.0           21.0               0.04                      ok
```

## Today's Closed Trades (2026-12-24)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score     timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day      trend_health_status  call_candidate  early_entry_candidate
   STX           72.73               44            0.01              0.05        606.09                93.80         0.667              pass              0.563             98.9                           0.552               12.66              2.070                       ok           False                  False
   WDC           80.95               42            0.14              0.36        362.46                88.25         0.647              pass              0.537             82.3                           0.453               14.91              2.230                       ok           False                  False
  LRCX           73.17               41            0.11              0.14        181.22                81.58         0.635              pass              0.534             90.1                           0.686               -5.55              0.189                       ok           False                  False
  KLAC           72.22               36            0.41              0.41        140.40                78.88         0.622              pass              0.417             60.5                           0.403               -2.51              0.291                       ok           False                  False
  AMAT           66.67               39            0.17              0.36        301.97                78.13         0.620              pass              0.513             85.9                           0.713               -7.48             -0.042                       ok           False                  False
  INTC           68.18               44            0.01              0.00         58.00                81.10         0.614              pass              0.560             99.5                           0.796                0.77              0.751                       ok           False                  False
  MRVL           77.50               40            0.91              1.05        164.13                87.20         0.597              pass              0.405             48.5                           0.541                5.98              1.478                       ok           False                  False
   CEG           85.37               41            0.16              0.32        281.52                53.86         0.577              pass              0.583             60.8                           0.353               16.05              2.286                       ok           False                  False
  ASML           74.36               39            0.24              2.26       1364.04                51.34         0.545              pass              0.440             64.2                           0.664                4.01              0.931                       ok           False                  False
  ROST           84.21               38            0.47              0.65        195.88                31.10         0.436   below_threshold              0.419             25.6                           0.209                0.12              0.273                       ok           False                  False
  AAPL             NaN                0            0.00              0.00        344.75                21.49           NaN no_signal_history                NaN              NaN                           0.568               -2.14             -0.029 downtrend_blocked_streak           False                  False
  ABNB             NaN                0            0.00              0.00        184.89                31.10           NaN no_signal_history                NaN              NaN                           0.322               -2.47             -0.168                       ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                   detail
2026-12-24T10:15:04.908616-05:00 early_entry_1015      early_entry_shadow                                                                                                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-24T10:10:06.240791-05:00 early_entry_1010      early_entry_shadow                                                                                                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-24T10:05:06.054869-05:00 early_entry_1005      early_entry_shadow                                                                                                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-24T10:00:05.265034-05:00 early_entry_1000      early_entry_shadow                                                                                                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-23T15:10:05.658869-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                          {"reason": "already_processed"}
2026-12-23T15:05:05.091543-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                          {"reason": "already_processed"}
2026-12-23T15:00:05.647730-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                          {"reason": "already_processed"}
2026-12-23T14:55:04.774136-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                          {"reason": "already_processed"}
2026-12-23T14:50:06.561370-05:00       entry_1500           entry_skipped                                                                                                                                                                                                                   {"reason": "no_trade_after_option_and_timing_filters"}
2026-12-23T14:50:06.561370-05:00       entry_1500 entry_candidate_skipped {"early_entry_score": 0.532, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 15.0, "option_spread_pct": 20.69, "option_volume": 10.0, "reason": "no_trade_low_option_liquidity", "ticker": "ABNB", "timing_score": 0.504}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261224101504)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261224101504)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261224101504)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261224101504)

</details>
