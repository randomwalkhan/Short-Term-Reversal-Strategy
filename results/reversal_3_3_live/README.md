# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-18 12:00:05 EST`
Last processed slot: `manage_1200`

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
  DRAM           80.00               10            6.53              2.03         43.53               117.38         0.573          pass              0.135             25.8                           0.611               -1.73              0.280                                 ok            True                  False
  SOXL           67.57               37            1.24              0.39         44.93               286.31         0.966          pass              0.541             88.2                           0.965               16.60              1.737                                 ok           False                  False
  MPWR           72.97               37            0.52              5.66       1537.55               117.65         0.753          pass              0.515             86.7                           0.876               14.34              1.267                                 ok           False                  False
  MRVL           76.92               39            1.06              1.31        176.13               110.35         0.681          pass              0.484             74.2                           0.840               15.08              1.493                                 ok           False                  False
  AMAT           67.74               31            1.51              3.45        325.09                98.03         0.666          pass              0.412             68.6                           0.838                0.01             -0.146                                 ok           False                  False
  MSTR           71.79               39            1.26              0.52         58.58               112.33         0.648          pass              0.502             81.1                           0.916               -9.84             -1.800 downtrend_blocked_slope_and_streak           False                  False
  INTC           64.86               37            1.14              0.47         58.39               100.12         0.636          pass              0.472             76.0                           0.852               -1.01             -0.176                                 ok           False                  False
  LRCX           73.33               30            2.41              3.37        198.20                99.21         0.631          pass              0.357             53.6                           0.783               -0.85             -0.149                                 ok           False                  False
   STX           70.83               24            4.16             18.35        622.92               113.39         0.612          pass              0.254             33.3                           0.536               11.31              1.477                                 ok           False                  False
  INSM           86.67               45            0.01              0.02        170.29                81.18         0.583          pass              0.674             79.2                           0.500               -0.13             -0.025                                 ok           False                  False
   WDC           76.19               21            4.98             13.24        374.35               107.88         0.559          pass              0.221             30.6                           0.576               14.41              1.946                                 ok           False                  False
  SHOP           88.37               43            0.20              0.24        166.53                67.82         0.520          pass              0.749             91.4                           0.408               17.38              1.750                                 ok           False                  False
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

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261218120005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261218120005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261218120005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261218120005)

</details>
