# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-24 10:25:05 EST`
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

- Cash: `$34,008.90`
- Equity: `$69,568.90`
- Realized PnL: `$56,648.90`
- Unrealized PnL: `$2,920.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  QCOM     option         option QCOM270219C00150000       2026-12-22                   2     16     32640.0                 35560.0         20.4          22.22      162.15        165.68          bid_ask_mid                      22.22                bid_ask_mid                    True          2920.0                   8.95         80.77               26              1.82          53.8           51.67                  70.59                1040.0           21.0               0.04                      ok
```

## Today's Closed Trades (2026-12-24)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score     timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day      trend_health_status  call_candidate  early_entry_candidate
   WDC           80.95               42            0.02              0.05        362.60                88.25         0.654              pass              0.584             97.8                           0.486               15.05              2.235                       ok           False                  False
  AVGO           80.00               35            0.03              0.08        399.61                60.92         0.628              pass              0.519             96.4                           0.768               26.52              2.417                       ok           False                  False
  NXPI           92.50               40            0.36              0.69        269.45                70.32         0.624              pass              0.689             31.0                           0.304                2.56              0.814                       ok           False                  False
  LRCX           73.17               41            0.32              0.41        181.10                81.58         0.622              pass              0.476             71.2                           0.441               -5.75              0.180                       ok           False                  False
  AMAT           67.57               37            0.47              0.99        301.69                78.13         0.614              pass              0.424             60.8                           0.393               -7.76             -0.056                       ok           False                  False
  KLAC           72.22               36            0.53              0.52        140.35                78.88         0.614              pass              0.382             49.0                           0.315               -2.63              0.285                       ok           False                  False
  INTC           67.44               43            0.28              0.11         57.95                81.10         0.602              pass              0.509             82.8                           0.598                0.50              0.739                       ok           False                  False
  MRVL           76.32               38            1.08              1.25        164.05                87.20         0.597              pass              0.363             38.8                           0.327                5.80              1.471                       ok           False                  False
   CEG           85.00               40            0.28              0.55        281.42                53.86         0.576              pass              0.487             31.9                           0.213               15.91              2.280                       ok           False                  False
  ASML           74.36               39            0.40              3.86       1363.35                51.34         0.534              pass              0.363             38.7                           0.356                3.84              0.924                       ok           False                  False
  ROST           80.00               30            0.93              1.27        195.61                31.10         0.451   below_threshold              0.178              0.0                           0.168               -0.33              0.252                       ok           False                  False
  AAPL             NaN                0            0.00              0.00        344.39                21.49           NaN no_signal_history                NaN              NaN                           0.482               -2.24             -0.034 downtrend_blocked_streak           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-24T10:25:05.090741-05:00 early_entry_1025 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-24T10:20:06.563878-05:00 early_entry_1020 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-24T10:15:04.908616-05:00 early_entry_1015 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-24T10:10:06.240791-05:00 early_entry_1010 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-24T10:05:06.054869-05:00 early_entry_1005 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-24T10:00:05.265034-05:00 early_entry_1000 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-23T15:10:05.658869-05:00       entry_1500       slot_skipped                                       {"reason": "already_processed"}
2026-12-23T15:05:05.091543-05:00       entry_1500       slot_skipped                                       {"reason": "already_processed"}
2026-12-23T15:00:05.647730-05:00       entry_1500       slot_skipped                                       {"reason": "already_processed"}
2026-12-23T14:55:04.774136-05:00       entry_1500       slot_skipped                                       {"reason": "already_processed"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261224102505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261224102505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261224102505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261224102505)

</details>
