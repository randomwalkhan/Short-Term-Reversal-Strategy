# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-11 13:45:06 EST`
Last processed slot: `manual`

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
    ZS           80.56               36            1.02              1.87        261.53                97.90         0.643            pass              0.426             57.9                           0.290                8.42              0.626                                 ok            True                  False
  CRWD           84.21               38            0.81              1.33        234.00                87.90         0.603            pass              0.540             60.2                           0.318                7.12              0.495                                 ok            True                  False
   TRI           95.00               20            1.29              0.96        105.98                41.28         0.559            pass              0.550              9.3                           0.239               -6.00             -0.127                                 ok            True                  False
  COST          100.00                4            0.18              1.34       1065.74                16.15         0.652            pass              0.725             86.5                           0.750               -3.04             -0.182           downtrend_blocked_streak           False                  False
   EXC           83.33                6            0.70              0.22         44.35                14.05         0.583            pass              0.206             19.5                           0.311               -4.56             -0.322 downtrend_blocked_slope_and_streak           False                  False
  SNPS           85.37               41            0.10              0.30        442.24                64.24         0.562            pass              0.689             96.5                           0.591                5.21              0.397                                 ok           False                  False
   AEP           93.33               15            0.55              0.48        123.87                19.41         0.554            pass              0.560             38.7                           0.481               -3.35             -0.319            downtrend_blocked_slope           False                  False
 GOOGL           68.42               19            1.42              2.69        270.83                47.13         0.538            pass              0.297             61.2                           0.575               -2.41             -0.622 downtrend_blocked_slope_and_streak           False                  False
  GOOG           73.68               19            1.56              2.93        267.09                44.72         0.531            pass              0.278             54.9                           0.528               -2.96             -0.671 downtrend_blocked_slope_and_streak           False                  False
  PAYX           70.59               17            1.26              0.99        112.25                25.26         0.498 below_threshold              0.123              9.0                           0.201               -5.82             -0.328 downtrend_blocked_slope_and_streak           False                  False
  CTSH           80.95               21            1.45              0.64         62.40                36.89         0.495 below_threshold              0.263             38.1                           0.325               -2.62             -0.123                                 ok           False                  False
  SBUX           93.75               32            0.40              0.29        104.06                28.27         0.492 below_threshold              0.576              4.5                           0.085               -4.62             -0.448 downtrend_blocked_slope_and_streak           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-11T12:00:05.129133-05:00 early_entry_1200 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:55:05.324073-05:00 early_entry_1155 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:50:05.225432-05:00 early_entry_1150 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:45:04.375186-05:00 early_entry_1145 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:40:06.202352-05:00 early_entry_1140 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:35:05.187365-05:00 early_entry_1135 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:30:05.104695-05:00 early_entry_1130 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:25:04.293252-05:00 early_entry_1125 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:20:06.193276-05:00 early_entry_1120 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:15:06.182430-05:00 early_entry_1115 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261211134506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261211134506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261211134506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261211134506)

</details>
