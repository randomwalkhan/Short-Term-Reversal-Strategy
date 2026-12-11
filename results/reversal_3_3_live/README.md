# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-11 11:05:05 EST`
Last processed slot: `manage_1100`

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
   TRI           89.66               29            0.59              0.44        106.20                41.28         0.538            pass              0.560             40.6                           0.453               -5.33             -0.095                                 ok            True                  False
  NVDA           67.57               37            0.37              0.33        125.43               125.96         0.784            pass              0.508             83.2                           0.549              -16.74             -2.391 downtrend_blocked_slope_and_streak           False                  False
   STX           71.79               39            0.71              2.50        503.50               102.59         0.648            pass              0.457             66.2                           0.321               -1.70             -1.081            downtrend_blocked_slope           False                  False
  COST          100.00                1            0.85              6.35       1063.60                16.15         0.633            pass              0.571             36.0                           0.417               -3.70             -0.212           downtrend_blocked_streak           False                  False
  NXPI           95.45               44            0.01              0.01        251.25                72.09         0.604            pass              0.952             97.1                           0.375               -0.37             -0.323                                 ok           False                  False
  SNPS           83.78               37            0.34              1.06        441.92                64.24         0.570            pass              0.601             87.6                           0.773                4.95              0.386                                 ok           False                  False
   EXC           94.12               17            0.11              0.04         44.42                14.05         0.567            pass              0.710             76.6                           0.396               -3.99             -0.295 downtrend_blocked_slope_and_streak           False                  False
   AEP           94.12               17            0.47              0.41        123.90                19.41         0.549            pass              0.571             31.0                           0.224               -3.27             -0.315            downtrend_blocked_slope           False                  False
 GOOGL           75.00               16            1.85              3.51        270.47                47.13         0.542            pass              0.242             49.3                           0.718               -2.83             -0.642 downtrend_blocked_slope_and_streak           False                  False
  INTU           80.00               40            0.43              0.83        278.95                59.37         0.536            pass              0.486             77.5                           0.510                2.27              0.369                                 ok           False                  False
  GOOG           71.43               14            1.96              3.69        266.76                44.72         0.536            pass              0.210             43.1                           0.698               -3.36             -0.690 downtrend_blocked_slope_and_streak           False                  False
  PAYX           81.48               27            0.47              0.37        112.52                25.26         0.500 below_threshold              0.342             46.5                           0.500               -5.06             -0.292 downtrend_blocked_slope_and_streak           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-11T11:05:05.122418-05:00 early_entry_1105 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:00:04.339897-05:00 early_entry_1100 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:55:04.283698-05:00 early_entry_1055 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:50:06.291439-05:00 early_entry_1050 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:45:05.777673-05:00 early_entry_1045 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:40:06.223523-05:00 early_entry_1040 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:35:05.702279-05:00 early_entry_1035 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:30:05.264700-05:00 early_entry_1030 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:25:04.276112-05:00 early_entry_1025 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:20:04.323022-05:00 early_entry_1020 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261211110505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261211110505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261211110505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261211110505)

</details>
