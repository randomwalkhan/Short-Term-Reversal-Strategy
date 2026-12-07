# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-07 13:15:04 EST`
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

- Cash: `$94,654.30`
- Equity: `$94,654.30`
- Realized PnL: `$84,654.30`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-07)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
   ADI           80.00               15            2.36              5.76        346.52               100.98         0.748          pass              0.194             28.6                           0.472               -1.49              0.230                  ok            True                  False
  AMGN          100.00               13            1.01              3.44        483.88                30.47         0.605          pass              0.619             46.1                           0.531               10.28              0.784                  ok            True                  False
  FAST           92.31               13            1.22              0.47         54.13                25.77         0.568          pass              0.486             26.9                           0.531                6.04              0.503                  ok            True                  False
   AEP           90.00               10            0.93              0.85        129.32                15.70         0.566          pass              0.412             29.7                           0.420                2.66              0.294                  ok            True                  False
  NXPI           84.62               13            3.18              5.99        266.03                70.15         0.556          pass              0.267             22.9                           0.385               10.59              1.332                  ok            True                  False
  PANW           86.36               22            2.72              8.90        462.80                75.37         0.542          pass              0.424             39.9                           0.517               32.21              3.318                  ok            True                  False
  PCAR           85.71               14            1.82              1.45        113.07                31.86         0.527          pass              0.265             11.0                           0.284                9.22              0.897                  ok            True                  False
   HON           91.67               24            0.94              1.53        232.08                30.83         0.522          pass              0.549             30.9                           0.355                8.42              0.797                  ok            True                  False
   KDP           88.24               34            0.53              0.13         35.10                38.34         0.513          pass              0.603             57.5                           0.621                0.39             -0.126                  ok            True                  False
  VRTX           91.67               36            0.65              2.49        546.27                39.47         0.511          pass              0.707             57.3                           0.603                5.58              0.045                  ok            True                  False
   CSX           96.15               26            0.62              0.23         52.26                25.33         0.510          pass              0.665             35.6                           0.367                6.27              0.678                  ok            True                  False
   WDC           82.35               17            5.62             12.41        310.32               103.61         0.510          pass              0.252             30.6                           0.563               14.16              1.769                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-07T12:00:06.030210-05:00 early_entry_1200 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T11:55:03.914709-05:00 early_entry_1155 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T11:50:05.876578-05:00 early_entry_1150 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T11:45:06.129783-05:00 early_entry_1145 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T11:40:07.106718-05:00 early_entry_1140 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T11:35:04.913796-05:00 early_entry_1135 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T11:30:04.697611-05:00 early_entry_1130 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T11:25:06.512879-05:00 early_entry_1125 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T11:20:05.134404-05:00 early_entry_1120 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T11:15:05.850407-05:00 early_entry_1115 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261207131504)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261207131504)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261207131504)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261207131504)

</details>
