# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-11 11:25:04 EST`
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
  COST          100.00                3            0.56              4.21       1064.52                16.15         0.637            pass              0.637             57.6                           0.739               -3.42             -0.199           downtrend_blocked_streak           False                  False
  SNPS           85.00               40            0.17              0.51        442.15                64.24         0.563            pass              0.672             94.0                           0.742                5.13              0.394                                 ok           False                  False
   EXC           94.12               17            0.20              0.06         44.41                14.05         0.561            pass              0.654             58.1                           0.361               -4.08             -0.299 downtrend_blocked_slope_and_streak           False                  False
   AEP           94.12               17            0.46              0.40        123.90                19.41         0.549            pass              0.574             32.1                           0.294               -3.27             -0.315            downtrend_blocked_slope           False                  False
 GOOGL           68.42               19            1.37              2.61        270.86                47.13         0.540            pass              0.301             62.4                           0.702               -2.37             -0.620 downtrend_blocked_slope_and_streak           False                  False
  MSTR           60.87               23            3.53              1.59         63.65               106.66         0.540            pass              0.263             40.9                           0.544              -23.96             -3.117            downtrend_blocked_slope           False                  False
  GOOG           70.00               20            1.53              2.87        267.11                44.72         0.521            pass              0.286             55.7                           0.681               -2.93             -0.669 downtrend_blocked_slope_and_streak           False                  False
   TRI           91.89               37            0.27              0.20        106.30                41.28         0.510            pass              0.766             72.6                           0.619               -5.03             -0.081                                 ok           False                  False
  PAYX           80.00               25            0.48              0.38        112.52                25.26         0.510            pass              0.286             44.9                           0.438               -5.07             -0.293 downtrend_blocked_slope_and_streak           False                  False
   XEL           87.50               16            1.14              0.62         77.63                13.93         0.492 below_threshold              0.325             11.9                           0.188               -5.47             -0.517 downtrend_blocked_slope_and_streak           False                  False
  CTSH           82.35               17            1.98              0.87         62.30                36.89         0.492 below_threshold              0.206             15.6                           0.223               -3.14             -0.148                                 ok           False                  False
   BKR           82.61               23            1.13              0.37         46.56                33.40         0.491 below_threshold              0.412             69.0                           0.738               -2.70             -0.330            downtrend_blocked_slope           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-11T11:25:04.293252-05:00 early_entry_1125 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:20:06.193276-05:00 early_entry_1120 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:15:06.182430-05:00 early_entry_1115 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:10:05.931652-05:00 early_entry_1110 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:05:05.122418-05:00 early_entry_1105 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:00:04.339897-05:00 early_entry_1100 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:55:04.283698-05:00 early_entry_1055 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:50:06.291439-05:00 early_entry_1050 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:45:05.777673-05:00 early_entry_1045 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:40:06.223523-05:00 early_entry_1040 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261211112504)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261211112504)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261211112504)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261211112504)

</details>
