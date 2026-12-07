# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-07 13:05:06 EST`
Last processed slot: `manage_1300`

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

- Cash: `$94,654.30`
- Equity: `$94,654.30`
- Realized PnL: `$84,654.30`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-07)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  AMGN          100.00               12            1.13              3.84        483.70                30.47         0.605          pass              0.593             39.8                           0.432               10.15              0.779                  ok            True                  False
  FAST           90.00               10            1.40              0.53         54.10                25.77         0.573          pass              0.373             16.5                           0.413                5.85              0.495                  ok            True                  False
  TTWO           91.67               36            0.61              0.99        231.96                60.20         0.566          pass              0.697             52.0                           0.320                9.99              1.060                  ok            True                  False
  NXPI           83.33               12            3.62              6.81        265.68                70.15         0.536          pass              0.192             12.2                           0.192               10.09              1.311                  ok            True                  False
  VRTX           93.10               29            1.04              3.98        545.64                39.47         0.534          pass              0.625             31.9                           0.288                5.17              0.028                  ok            True                  False
   CSX           95.45               22            0.68              0.25         52.25                25.33         0.531          pass              0.622             29.7                           0.269                6.21              0.676                  ok            True                  False
  CDNS           82.35               34            0.91              1.85        291.83                55.19         0.531          pass              0.463             62.5                           0.633                2.98              0.178                  ok            True                  False
   HON           90.91               22            1.04              1.69        232.01                30.83         0.527          pass              0.495             23.7                           0.243                8.31              0.792                  ok            True                  False
  PCAR           84.62               13            1.95              1.55        113.02                31.86         0.524          pass              0.208              4.3                           0.186                9.07              0.891                  ok            True                  False
   KDP           87.50               32            0.58              0.14         35.10                38.34         0.521          pass              0.557             52.9                           0.610                0.33             -0.129                  ok            True                  False
  GILD           93.75               16            1.53              1.88        174.12                23.59         0.516          pass              0.461              0.8                           0.116                3.49              0.106                  ok            True                  False
  PANW           86.36               22            3.18             10.37        462.16                75.37         0.516          pass              0.391             29.9                           0.426               31.59              3.297                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-07T12:00:06.030210-05:00 early_entry_1200 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T11:55:03.914709-05:00 early_entry_1155 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T11:50:05.876578-05:00 early_entry_1150 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T11:45:06.129783-05:00 early_entry_1145 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T11:40:07.106718-05:00 early_entry_1140 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T11:35:04.913796-05:00 early_entry_1135 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T11:30:04.697611-05:00 early_entry_1130 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T11:25:06.512879-05:00 early_entry_1125 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T11:20:05.134404-05:00 early_entry_1120 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T11:15:05.850407-05:00 early_entry_1115 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261207130506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261207130506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261207130506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261207130506)

</details>
