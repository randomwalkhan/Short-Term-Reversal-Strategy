# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-11-30 11:00:02 EST`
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

- Cash: `$103,969.80`
- Equity: `$103,969.80`
- Realized PnL: `$93,969.80`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-11-30)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score   timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  IDXX           95.00               20            1.67              8.39        715.64                78.75         0.702            pass              0.563              8.7                           0.181                0.43              0.221                  ok            True                  False
  ROST           87.50               16            1.62              2.54        223.12                44.03         0.588            pass              0.299              0.0                           0.272               -4.79             -0.192                  ok            True                  False
  AMGN           83.33               12            1.26              4.16        472.30                33.46         0.586            pass              0.187              8.7                           0.218                1.11              0.400                  ok            True                  False
  QCOM           80.00               30            1.32              1.66        178.56                85.22         0.585            pass              0.321             43.2                           0.505                2.57              0.449                  ok            True                  False
   MAR          100.00               16            0.89              2.63        419.88                25.65         0.582            pass              0.592             31.4                           0.292               -1.23             -0.166                  ok            True                  False
   AEP           91.67               12            0.75              0.67        127.38                16.00         0.576            pass              0.404              7.3                           0.201               -1.91             -0.073                  ok            True                  False
  REGN           90.00               10            2.07             14.36        985.99                56.74         0.569            pass              0.324              0.0                           0.150                1.79              0.403                  ok            True                  False
  AAPL          100.00               20            0.94              2.36        357.53                28.22         0.566            pass              0.525              0.6                           0.152               -0.31              0.081                  ok            True                  False
  DASH           82.22               45            0.85              1.00        167.47                65.61         0.514            pass              0.506             65.1                           0.791               -2.94             -0.202                  ok            True                  False
  PYPL           93.75               32            0.93              0.38         58.98                38.22         0.512            pass              0.700             45.0                           0.511               -1.16             -0.121                  ok            True                  False
   ROP           83.33               24            1.08              3.66        482.88                31.22         0.508            pass              0.347             38.1                           0.452               -0.16              0.074                  ok            True                  False
   XEL           85.00               20            0.92              0.52         81.25                13.98         0.500 below_threshold              0.260              3.2                           0.093               -1.09             -0.009                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-11-30T11:00:02.763643-05:00 early_entry_1100 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-11-30T10:55:06.553857-05:00 early_entry_1055 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-11-30T10:50:04.693311-05:00 early_entry_1050 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-11-30T10:45:05.523038-05:00 early_entry_1045 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-11-30T10:40:06.644748-05:00 early_entry_1040 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-11-30T10:35:05.671707-05:00 early_entry_1035 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-11-30T10:30:04.556523-05:00 early_entry_1030 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-11-30T10:25:06.617498-05:00 early_entry_1025 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-11-30T10:20:05.965020-05:00 early_entry_1020 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-11-30T10:15:04.699062-05:00 early_entry_1015 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261130110002)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261130110002)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261130110002)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261130110002)

</details>
