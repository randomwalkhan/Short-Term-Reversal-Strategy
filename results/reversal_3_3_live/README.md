# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-18 13:25:04 EST`
Last processed slot: `manage_1330`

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

- Cash: `$73,151.15`
- Equity: `$73,151.15`
- Realized PnL: `$63,151.15`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-18)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
    MU           84.62               13            6.07             36.54        844.15               125.49         0.578          pass              0.337             45.3                           0.805               11.08              1.898                                 ok            True                  False
  SOXL           65.79               38            0.32              0.10         45.06               286.31         0.971          pass              0.575             96.9                           0.921               17.68              1.779                                 ok           False                  False
  MPWR           75.00               40            0.24              2.62       1538.85               117.65         0.752          pass              0.557             93.8                           0.783               14.67              1.280                                 ok           False                  False
  AMAT           66.67               36            0.68              1.56        325.90                98.03         0.681          pass              0.499             85.8                           0.834                0.85             -0.108                                 ok           False                  False
  MRVL           76.32               38            1.15              1.42        176.08               110.35         0.681          pass              0.470             71.9                           0.706               14.97              1.489                                 ok           False                  False
  LRCX           75.76               33            1.76              2.45        198.60                99.21         0.652          pass              0.417             66.2                           0.750               -0.18             -0.118                                 ok           False                  False
  MSTR           70.73               41            0.97              0.40         58.63               112.33         0.651          pass              0.522             85.5                           0.810               -9.58             -1.787 downtrend_blocked_slope_and_streak           False                  False
   STX           69.23               26            3.41             15.04        624.33               113.39         0.639          pass              0.306             45.3                           0.690               12.18              1.512                                 ok           False                  False
  INTC           64.29               42            0.64              0.26         58.48               100.12         0.634          pass              0.523             86.6                           0.807               -0.50             -0.153                                 ok           False                  False
  DXCM           88.89               45            0.10              0.06         79.48                72.69         0.610          pass              0.774             92.0                           0.504                9.51              0.551                                 ok           False                  False
  INSM           86.67               45            0.00              0.00        170.30                81.18         0.584          pass              0.724             95.8                           0.601               -0.12             -0.024                                 ok           False                  False
   WDC           76.19               21            4.86             12.92        374.49               107.88         0.566          pass              0.227             32.3                           0.529               14.55              1.952                                 ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-18T12:00:05.578057-05:00 early_entry_1200 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:55:04.573546-05:00 early_entry_1155 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:50:05.529625-05:00 early_entry_1150 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:45:04.428203-05:00 early_entry_1145 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:40:06.414518-05:00 early_entry_1140 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:35:05.935560-05:00 early_entry_1135 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:30:05.550866-05:00 early_entry_1130 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:25:05.609678-05:00 early_entry_1125 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:20:06.836337-05:00 early_entry_1120 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:15:06.018691-05:00 early_entry_1115 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261218132504)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261218132504)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261218132504)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261218132504)

</details>
