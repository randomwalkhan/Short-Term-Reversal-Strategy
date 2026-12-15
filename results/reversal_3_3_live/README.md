# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-15 13:20:06 EST`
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
  CHTR           92.50               40            0.61              0.75        174.23                66.25         0.567          pass              0.719             42.9                           0.501               18.13              2.057                                 ok            True                  False
  REGN          100.00               15            1.54             11.14       1029.70                27.85         0.549          pass              0.524             12.0                           0.284                4.17              0.464                                 ok            True                  False
 CMCSA           95.83               24            1.13              0.21         26.02                39.13         0.524          pass              0.635             29.8                           0.543                1.83              0.556                                 ok            True                  False
  INTU           81.58               38            1.10              2.13        275.15                59.15         0.504          pass              0.469             63.1                           0.405               -0.26              0.084                                 ok            True                  False
  VRTX           92.50               40            0.53              1.96        528.66                41.25         0.501          pass              0.754             56.8                           0.666                1.34             -0.154                                 ok            True                  False
  NVDA           56.52               23            2.26              1.96        122.78               126.11         0.759          pass              0.245             27.6                           0.378              -22.76             -2.540 downtrend_blocked_slope_and_streak           False                  False
  DRAM           62.16               37            0.23              0.06         39.36               114.99         0.742          pass              0.494             80.0                           0.571               -8.35             -0.957            downtrend_blocked_slope           False                  False
  INSM           85.37               41            0.07              0.09        170.43                81.91         0.739          pass              0.496             26.5                           0.210               -0.32             -0.026                                 ok           False                  False
  LRCX           71.79               39            0.38              0.46        174.29                91.98         0.627          pass              0.486             76.7                           0.544              -15.95             -1.845            downtrend_blocked_slope           False                  False
  AMAT           67.74               31            1.38              2.88        296.04                93.43         0.623          pass              0.334             43.8                           0.443              -15.17             -1.532            downtrend_blocked_slope           False                  False
  DXCM           88.10               42            0.30              0.16         77.47                72.30         0.620          pass              0.730             84.1                           0.829               -8.85             -0.430            downtrend_blocked_slope           False                  False
  AMGN          100.00                7            1.93              6.41        472.08                31.64         0.601          pass              0.499             12.8                           0.403               -0.21             -0.147                                 ok           False                  False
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

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261215132006)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261215132006)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261215132006)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261215132006)

</details>
