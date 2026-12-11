# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-11 11:30:05 EST`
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

- Cash: `$85,210.80`
- Equity: `$85,210.80`
- Realized PnL: `$75,210.80`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-11)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score   timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
   TRI           90.32               31            0.53              0.39        106.22                41.28         0.531            pass              0.610             47.2                           0.396               -5.27             -0.092                                 ok            True                  False
  COST          100.00                3            0.52              3.90       1064.65                16.15         0.639            pass              0.646             60.7                           0.742               -3.38             -0.197           downtrend_blocked_streak           False                  False
   EXC           92.86               14            0.28              0.09         44.40                14.05         0.574            pass              0.552             41.9                           0.285               -4.16             -0.303 downtrend_blocked_slope_and_streak           False                  False
   AEP           93.33               15            0.50              0.43        123.88                19.41         0.558            pass              0.523             26.2                           0.255               -3.31             -0.316            downtrend_blocked_slope           False                  False
  MSTR           60.87               23            3.70              1.67         63.62               106.66         0.529            pass              0.254             38.0                           0.582              -24.10             -3.125            downtrend_blocked_slope           False                  False
 GOOGL           70.83               24            1.17              2.22        271.03                47.13         0.524            pass              0.350             68.0                           0.753               -2.16             -0.610 downtrend_blocked_slope_and_streak           False                  False
  GOOG           66.67               21            1.31              2.46        267.29                44.72         0.523            pass              0.312             62.0                           0.731               -2.72             -0.659 downtrend_blocked_slope_and_streak           False                  False
  PAYX           79.17               24            0.60              0.48        112.48                25.26         0.508            pass              0.238             31.3                           0.328               -5.19             -0.298 downtrend_blocked_slope_and_streak           False                  False
  CTSH           82.35               17            1.98              0.87         62.30                36.89         0.492 below_threshold              0.206             15.6                           0.225               -3.14             -0.148                                 ok           False                  False
   XEL           88.24               17            1.10              0.60         77.64                13.93         0.489 below_threshold              0.360             14.9                           0.200               -5.43             -0.515 downtrend_blocked_slope_and_streak           False                  False
   BKR           85.19               27            0.83              0.27         46.60                33.40         0.487 below_threshold              0.532             77.2                           0.797               -2.40             -0.316            downtrend_blocked_slope           False                  False
   CEG           89.74               39            0.70              1.14        232.67                54.44         0.476 below_threshold              0.729             76.1                           0.849               -2.76             -0.575            downtrend_blocked_slope           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-11T11:30:05.104695-05:00 early_entry_1130 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:25:04.293252-05:00 early_entry_1125 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:20:06.193276-05:00 early_entry_1120 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:15:06.182430-05:00 early_entry_1115 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:10:05.931652-05:00 early_entry_1110 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:05:05.122418-05:00 early_entry_1105 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:00:04.339897-05:00 early_entry_1100 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:55:04.283698-05:00 early_entry_1055 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:50:06.291439-05:00 early_entry_1050 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:45:05.777673-05:00 early_entry_1045 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261211113005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261211113005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261211113005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261211113005)

</details>
