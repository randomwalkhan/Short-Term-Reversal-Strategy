# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-11 10:55:04 EST`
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
   STX           73.17               41            0.18              0.64        504.30               102.59         0.667            pass              0.541             91.4                           0.465               -1.18             -1.057                                 ok           False                  False
  COST          100.00                1            1.01              7.57       1063.08                16.15         0.625            pass              0.534             23.8                           0.279               -3.85             -0.220           downtrend_blocked_streak           False                  False
  SNPS           83.33               36            0.39              1.20        441.85                64.24         0.573            pass              0.577             85.9                           0.740                4.90              0.384                                 ok           False                  False
   EXC           94.44               18            0.03              0.01         44.44                14.05         0.566            pass              0.774             93.0                           0.528               -3.92             -0.292 downtrend_blocked_slope_and_streak           False                  False
  MSTR           57.69               26            3.04              1.37         63.74               106.66         0.545            pass              0.308             49.1                           0.695              -23.58             -3.094            downtrend_blocked_slope           False                  False
 GOOGL           75.00               16            1.79              3.40        270.52                47.13         0.545            pass              0.247             51.0                           0.726               -2.78             -0.639 downtrend_blocked_slope_and_streak           False                  False
  INTU           80.00               40            0.41              0.80        278.97                59.37         0.537            pass              0.489             78.4                           0.584                2.29              0.370                                 ok           False                  False
  GOOG           75.00               16            1.92              3.60        266.80                44.72         0.531            pass              0.226             44.4                           0.702               -3.32             -0.688 downtrend_blocked_slope_and_streak           False                  False
   AEP           95.45               22            0.35              0.31        123.94                19.41         0.526            pass              0.675             47.6                           0.365               -3.16             -0.310            downtrend_blocked_slope           False                  False
   TRI           92.31               39            0.20              0.15        106.33                41.28         0.502            pass              0.812             80.2                           0.760               -4.96             -0.077                                 ok           False                  False
   XEL           88.89               18            0.92              0.50         77.69                13.93         0.494 below_threshold              0.426             28.9                           0.288               -5.26             -0.507 downtrend_blocked_slope_and_streak           False                  False
  PAYX           78.57               28            0.40              0.31        112.55                25.26         0.493 below_threshold              0.333             54.5                           0.528               -4.99             -0.289 downtrend_blocked_slope_and_streak           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-11T10:55:04.283698-05:00 early_entry_1055 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:50:06.291439-05:00 early_entry_1050 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:45:05.777673-05:00 early_entry_1045 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:40:06.223523-05:00 early_entry_1040 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:35:05.702279-05:00 early_entry_1035 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:30:05.264700-05:00 early_entry_1030 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:25:04.276112-05:00 early_entry_1025 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:20:04.323022-05:00 early_entry_1020 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:15:05.260479-05:00 early_entry_1015 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:10:04.248497-05:00 early_entry_1010 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261211105504)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261211105504)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261211105504)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261211105504)

</details>
