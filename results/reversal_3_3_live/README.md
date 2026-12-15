# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-15 12:50:04 EST`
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
  CHTR           92.11               38            0.95              1.16        174.05                66.25         0.560          pass              0.601             12.0                           0.241               17.73              2.042                                 ok            True                  False
  VRTX           93.55               31            0.85              3.14        528.15                41.25         0.542          pass              0.648             30.7                           0.355                1.02             -0.169                                 ok            True                  False
  REGN          100.00               17            1.43             10.38       1030.02                27.85         0.542          pass              0.555             18.0                           0.278                4.28              0.469                                 ok            True                  False
 CMCSA           94.44               18            1.46              0.27         26.00                39.13         0.541          pass              0.521              9.5                           0.183                1.50              0.541                                 ok            True                  False
  INTU           81.58               38            0.89              1.73        275.32                59.15         0.517          pass              0.491             70.2                           0.440               -0.05              0.093                                 ok            True                  False
  NVDA           58.33               24            2.20              1.90        122.80               126.11         0.759          pass              0.258             29.5                           0.230              -22.71             -2.537 downtrend_blocked_slope_and_streak           False                  False
  DRAM           63.89               36            0.30              0.08         39.35               114.99         0.745          pass              0.468             73.3                           0.427               -8.42             -0.961            downtrend_blocked_slope           False                  False
  INSM           86.36               44            0.05              0.06        170.44                81.91         0.726          pass              0.583             47.1                           0.463               -0.30             -0.025                                 ok           False                  False
  KLAC           73.68               38            0.04              0.04        135.28                92.00         0.665          pass              0.540             95.6                           0.519              -11.40             -1.175            downtrend_blocked_slope           False                  False
  LRCX           71.79               39            0.30              0.37        174.33                91.98         0.631          pass              0.500             81.3                           0.455              -15.88             -1.841            downtrend_blocked_slope           False                  False
  AMAT           67.74               31            1.39              2.90        296.03                93.43         0.622          pass              0.332             43.4                           0.268              -15.17             -1.533            downtrend_blocked_slope           False                  False
  DXCM           86.49               37            0.85              0.46         77.34                72.30         0.617          pass              0.578             54.5                           0.588               -9.36             -0.455            downtrend_blocked_slope           False                  False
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

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261215125004)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261215125004)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261215125004)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261215125004)

</details>
