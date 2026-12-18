# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-18 13:55:06 EST`
Last processed slot: `manage_1400`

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
   WDC           80.00               25            3.89             10.36        375.59               107.88         0.601          pass              0.297             45.7                           0.744               15.71              1.998                                 ok            True                  False
  MPWR           75.00               40            0.23              2.46       1538.92               117.65         0.753          pass              0.558             94.2                           0.703               14.68              1.280                                 ok           False                  False
  AMAT           66.67               39            0.31              0.70        326.27                98.03         0.684          pass              0.543             93.6                           0.794                1.23             -0.091                                 ok           False                  False
  MRVL           76.32               38            1.23              1.52        176.03               110.35         0.676          pass              0.464             69.9                           0.593               14.88              1.485                                 ok           False                  False
  LRCX           74.29               35            1.43              1.99        198.80                99.21         0.657          pass              0.450             72.5                           0.749                0.15             -0.103                                 ok           False                  False
  MSTR           72.09               43            0.77              0.32         58.66               112.33         0.652          pass              0.530             88.4                           0.776               -9.40             -1.778 downtrend_blocked_slope_and_streak           False                  False
  INTC           65.12               43            0.48              0.20         58.51               100.12         0.639          pass              0.534             90.0                           0.750               -0.34             -0.146                                 ok           False                  False
   STX           68.97               29            3.18             14.02        624.77               113.39         0.633          pass              0.337             49.0                           0.653               12.45              1.523                                 ok           False                  False
  DXCM           90.48               42            0.34              0.19         79.42                72.69         0.616          pass              0.760             73.0                           0.452                9.25              0.540                                 ok           False                  False
  INSM           86.67               45            0.02              0.02        170.29                81.18         0.582          pass              0.648             70.8                           0.500               -0.14             -0.025                                 ok           False                  False
   KHC           91.67               24            0.04              0.01         23.50                34.28         0.577          pass              0.737             91.7                           0.411               -8.03             -1.027 downtrend_blocked_slope_and_streak           False                  False
    MU           75.00               16            5.78             34.76        844.91               125.49         0.563          pass              0.240             48.0                           0.635               11.43              1.912                                 ok           False                  False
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

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261218135506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261218135506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261218135506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261218135506)

</details>
