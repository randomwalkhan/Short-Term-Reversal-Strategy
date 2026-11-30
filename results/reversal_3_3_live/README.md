# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-11-30 10:35:05 EST`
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

- Cash: `$103,969.80`
- Equity: `$103,969.80`
- Realized PnL: `$93,969.80`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-11-30)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  IDXX           95.00               20            1.60              8.06        715.77                78.75         0.707          pass              0.537              0.0                           0.181                0.49              0.224                  ok            True                  False
   HON           92.31               13            1.51              2.41        227.45                37.97         0.584          pass              0.416              3.1                           0.163                1.16              0.334                  ok            True                  False
  AMGN           85.71               14            1.12              3.71        472.49                33.46         0.584          pass              0.294             18.7                           0.240                1.25              0.407                  ok            True                  False
   MAR          100.00               16            0.89              2.61        419.89                25.65         0.582          pass              0.594             31.9                           0.183               -1.22             -0.166                  ok            True                  False
   AEP           91.67               12            0.77              0.69        127.38                16.00         0.575          pass              0.397              4.9                           0.210               -1.93             -0.073                  ok            True                  False
  ROST           86.36               22            1.31              2.06        223.33                44.03         0.568          pass              0.351             14.8                           0.185               -4.49             -0.178                  ok            True                  False
  MDLZ          100.00               10            1.50              0.71         67.47                23.81         0.565          pass              0.492             11.7                           0.256               -1.16              0.022                  ok            True                  False
  AAPL          100.00               22            0.85              2.12        357.63                28.22         0.560          pass              0.559              7.8                           0.178               -0.21              0.085                  ok            True                  False
  PCAR           82.35               17            1.63              1.25        109.43                30.33         0.523          pass              0.200             12.9                           0.229                1.43              0.337                  ok            True                  False
  GEHC           80.00               25            1.19              0.71         84.32                33.91         0.519          pass              0.232             26.5                           0.377                0.71              0.122                  ok            True                  False
  PYPL           93.10               29            1.15              0.48         58.94                38.22         0.517          pass              0.624             32.0                           0.262               -1.38             -0.132                  ok            True                  False
  REGN           80.00               25            1.31              9.13        988.23                56.74         0.513          pass              0.173              7.3                           0.146                2.58              0.438                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-11-30T10:35:05.671707-05:00 early_entry_1035 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-11-30T10:30:04.556523-05:00 early_entry_1030 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-11-30T10:25:06.617498-05:00 early_entry_1025 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-11-30T10:20:05.965020-05:00 early_entry_1020 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-11-30T10:15:04.699062-05:00 early_entry_1015 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-11-30T10:10:04.553958-05:00 early_entry_1010 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-11-30T10:05:06.635246-05:00 early_entry_1005 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-11-30T10:00:04.632985-05:00 early_entry_1000 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-11-30T09:20:05.805510-05:00     data_refresh       data_refresh                                             {'saved': 91, 'empty': 2}
2026-11-27T15:10:05.760522-05:00       entry_1500       slot_skipped                                       {"reason": "already_processed"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261130103505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261130103505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261130103505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261130103505)

</details>
