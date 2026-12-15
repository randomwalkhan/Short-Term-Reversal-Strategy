# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-15 13:25:04 EST`
Last processed slot: `manage_1330`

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

- Cash: `$76,995.35`
- Equity: `$76,995.35`
- Realized PnL: `$66,995.35`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-15)

```text
ticker asset_type execution_mode         instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct           exit_reason
   KHC     option         option KHC270115C00025000    658          2026-12-14         2026-12-15        0.615      0.5535 -4046.7       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
  CHTR           92.86               42            0.56              0.68        174.26                66.25         0.558          pass              0.743             48.3                           0.534               18.19              2.060                                 ok            True                  False
  REGN          100.00               19            1.41             10.20       1030.10                27.85         0.531          pass              0.571             19.4                           0.348                4.30              0.470                                 ok            True                  False
 CMCSA           96.43               28            0.86              0.16         26.04                39.13         0.514          pass              0.711             46.4                           0.606                2.11              0.568                                 ok            True                  False
  INTU           81.58               38            1.01              1.95        275.23                59.15         0.510          pass              0.479             66.4                           0.399               -0.16              0.088                                 ok            True                  False
  NVDA           58.33               24            2.21              1.91        122.80               126.11         0.759          pass              0.257             29.3                           0.330              -22.71             -2.538 downtrend_blocked_slope_and_streak           False                  False
  DRAM           63.16               38            0.05              0.01         39.38               114.99         0.747          pass              0.548             95.6                           0.584               -8.19             -0.949            downtrend_blocked_slope           False                  False
  INSM           85.37               41            0.07              0.09        170.43                81.91         0.739          pass              0.496             26.5                           0.216               -0.32             -0.026                                 ok           False                  False
  LRCX           71.05               38            0.44              0.54        174.26                91.98         0.628          pass              0.467             72.6                           0.464              -16.00             -1.848            downtrend_blocked_slope           False                  False
  AMAT           67.74               31            1.40              2.91        296.02                93.43         0.622          pass              0.332             43.3                           0.380              -15.18             -1.533            downtrend_blocked_slope           False                  False
  DXCM           88.10               42            0.30              0.16         77.47                72.30         0.620          pass              0.730             84.1                           0.810               -8.85             -0.430            downtrend_blocked_slope           False                  False
  AMGN          100.00                8            1.81              6.03        472.25                31.64         0.601          pass              0.514             18.1                           0.453               -0.09             -0.142                                 ok           False                  False
  MSTR           67.65               34            1.95              0.80         58.71               106.74         0.601          pass              0.380             53.3                           0.684              -32.19             -3.431 downtrend_blocked_slope_and_streak           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-15T12:00:05.726867-05:00 early_entry_1200 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T11:55:05.606514-05:00 early_entry_1155 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T11:50:05.497321-05:00 early_entry_1150 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T11:45:01.406551-05:00 early_entry_1145 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T11:40:05.647330-05:00 early_entry_1140 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T11:35:06.278590-05:00 early_entry_1135 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T11:30:04.482217-05:00 early_entry_1130 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T11:25:05.437832-05:00 early_entry_1125 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T11:20:01.246572-05:00 early_entry_1120 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T11:15:06.293862-05:00 early_entry_1115 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261215132504)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261215132504)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261215132504)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261215132504)

</details>
