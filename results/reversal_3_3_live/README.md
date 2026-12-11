# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-11 13:00:05 EST`
Last processed slot: `manage_1300`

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
    ZS           82.50               40            0.59              1.08        261.87                97.90         0.646            pass              0.558             75.6                           0.376                8.89              0.646                                 ok            True                  False
   TRI           95.00               20            1.19              0.89        106.01                41.28         0.566            pass              0.553             10.0                           0.250               -5.90             -0.123                                 ok            True                  False
  COST          100.00                4            0.22              1.65       1065.61                16.15         0.650            pass              0.715             83.4                           0.772               -3.08             -0.183           downtrend_blocked_streak           False                  False
  CRWD           87.23               47            0.12              0.19        234.49                87.90         0.592            pass              0.735             94.2                           0.421                7.87              0.526                                 ok           False                  False
   EXC           83.33                6            0.72              0.22         44.34                14.05         0.582            pass              0.198             16.9                           0.266               -4.58             -0.323 downtrend_blocked_slope_and_streak           False                  False
  INTU           80.49               41            0.10              0.19        279.23                59.37         0.551            pass              0.553             94.9                           0.721                2.61              0.384                                 ok           False                  False
   AEP           92.86               14            0.76              0.66        123.79                19.41         0.547            pass              0.470             15.4                           0.264               -3.56             -0.328            downtrend_blocked_slope           False                  False
 GOOGL           68.42               19            1.40              2.67        270.83                47.13         0.538            pass              0.298             61.5                           0.610               -2.40             -0.621 downtrend_blocked_slope_and_streak           False                  False
  GOOG           70.00               20            1.49              2.80        267.14                44.72         0.523            pass              0.289             56.7                           0.585               -2.90             -0.668 downtrend_blocked_slope_and_streak           False                  False
  MSTR           59.09               22            4.18              1.88         63.52               106.66         0.504            pass              0.220             29.9                           0.445              -24.48             -3.148            downtrend_blocked_slope           False                  False
  PAYX           73.68               19            1.01              0.80        112.34                25.26         0.504            pass              0.191             26.9                           0.438               -5.58             -0.317 downtrend_blocked_slope_and_streak           False                  False
   XEL           71.43                7            1.68              0.91         77.51                13.93         0.492 below_threshold              0.074              8.4                           0.197               -5.98             -0.542 downtrend_blocked_slope_and_streak           False                  False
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

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261211130005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261211130005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261211130005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261211130005)

</details>
