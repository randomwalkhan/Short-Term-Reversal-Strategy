# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-18 11:35:05 EST`
Last processed slot: `manage_1130`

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
  DRAM           80.00               10            6.62              2.06         43.52               117.38         0.568          pass              0.131             24.8                           0.649               -1.82              0.275                                 ok            True                  False
  SOXL           64.52               31            3.91              1.24         44.57               286.31         0.944          pass              0.422             62.6                           0.742               13.44              1.612                                 ok           False                  False
  MPWR           70.97               31            1.63             17.57       1532.44               117.65         0.729          pass              0.389             58.6                           0.535               13.07              1.216                                 ok           False                  False
  KLAC           73.68               38            0.30              0.32        151.16                96.62         0.703          pass              0.529             90.5                           0.799                3.56              0.310                                 ok           False                  False
  MRVL           74.29               35            1.83              2.26        175.71               110.35         0.659          pass              0.398             55.2                           0.571               14.18              1.457                                 ok           False                  False
  NXPI           91.11               45            0.06              0.12        272.71                79.09         0.641          pass              0.850             96.6                           0.774                1.89              0.096                                 ok           False                  False
  AMAT           64.29               28            2.37              5.42        324.25                98.03         0.632          pass              0.335             50.7                           0.638               -0.86             -0.186                                 ok           False                  False
  INTC           64.71               34            1.91              0.79         58.25               100.12         0.611          pass              0.400             59.8                           0.722               -1.78             -0.212                                 ok           False                  False
  LRCX           69.23               26            3.23              4.51        197.72                99.21         0.604          pass              0.281             38.0                           0.442               -1.67             -0.187                                 ok           False                  False
  MSTR           65.62               32            2.65              1.09         58.33               112.33         0.602          pass              0.388             60.2                           0.633              -11.12             -1.865 downtrend_blocked_slope_and_streak           False                  False
   STX           70.83               24            4.62             20.42        622.03               113.39         0.586          pass              0.229             25.7                           0.390               10.77              1.455                                 ok           False                  False
  INSM           86.67               45            0.01              0.02        170.29                81.18         0.583          pass              0.674             79.2                           0.391               -0.13             -0.025                                 ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    detail
2026-12-18T11:35:05.935560-05:00 early_entry_1135 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:30:05.550866-05:00 early_entry_1130 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:25:05.609678-05:00 early_entry_1125 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:20:06.836337-05:00 early_entry_1120 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:15:06.018691-05:00 early_entry_1115 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:10:05.855631-05:00 early_entry_1110 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:05:04.725856-05:00 early_entry_1105 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:00:06.606555-05:00 early_entry_1100 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T10:55:06.222424-05:00 early_entry_1055 early_entry_shadow {"current_drop_pct": 0.63, "early_entry_score": 0.771, "early_reclaim_pct": 65.5, "entry_mode": "early", "error": "NXPI: no call expiries found in the 21-40 trading-day window.", "matched_signals": 38, "reason": "shadow_option_unavailable", "recovery_stability_score": 0.764, "shadow_only": true, "success_rate": 92.11, "ticker": "NXPI", "timing_score": 0.652, "top_candidates": [{"current_drop_pct": 0.63, "early_entry_score": 0.771, "early_reclaim_pct": 65.5, "matched_signals": 38, "recovery_stability_score": 0.764, "success_rate": 92.11, "ticker": "NXPI", "timing_score": 0.652, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-18T10:50:05.552955-05:00 early_entry_1050 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261218113505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261218113505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261218113505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261218113505)

</details>
