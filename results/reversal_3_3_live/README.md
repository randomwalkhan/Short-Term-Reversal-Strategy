# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-15 11:20:01 EST`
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
  AMGN          100.00               14            1.20              4.00        473.12                31.64         0.601          pass              0.587             33.5                           0.460                0.53             -0.114                                 ok            True                  False
  CTAS           89.47               19            0.99              1.53        219.91                19.02         0.515          pass              0.400             12.1                           0.177               -2.57             -0.112                                 ok            True                  False
  VRSK           92.86               28            0.82              1.21        210.82                31.83         0.508          pass              0.674             53.6                           0.359                3.97              0.589                                 ok            True                  False
  REGN           96.43               28            0.81              5.86       1031.96                27.85         0.506          pass              0.668             32.6                           0.370                4.94              0.498                                 ok            True                  False
  ABNB           88.46               26            1.23              1.60        185.09                35.48         0.503          pass              0.467             28.0                           0.412               -0.57              0.174                                 ok            True                  False
  VRTX           92.50               40            0.53              1.96        528.66                41.25         0.501          pass              0.754             56.8                           0.581                1.34             -0.154                                 ok            True                  False
  NVDA           64.29               28            1.68              1.46        123.00               126.11         0.770          pass              0.335             46.1                           0.643              -22.30             -2.513 downtrend_blocked_slope_and_streak           False                  False
  INSM           86.36               44            0.05              0.06        170.44                81.91         0.726          pass              0.592             50.0                           0.444               -0.30             -0.025                                 ok           False                  False
  AMAT           67.65               34            0.94              1.95        296.44                93.43         0.630          pass              0.409             62.0                           0.580              -14.78             -1.511            downtrend_blocked_slope           False                  False
  DXCM           87.18               39            0.68              0.37         77.38                72.30         0.615          pass              0.637             63.4                           0.706               -9.21             -0.447            downtrend_blocked_slope           False                  False
  COST          100.00                1            1.36              9.84       1032.34                16.82         0.612          pass              0.490              9.7                           0.211               -5.07             -0.616 downtrend_blocked_slope_and_streak           False                  False
  UPRO           75.76               33            0.83              0.62        106.17                81.67         0.596          pass              0.370             52.4                           0.491              -17.42             -2.118            downtrend_blocked_slope           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-15T11:20:01.246572-05:00 early_entry_1120 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T11:15:06.293862-05:00 early_entry_1115 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T11:10:04.537149-05:00 early_entry_1110 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T11:05:04.535677-05:00 early_entry_1105 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T11:00:05.394805-05:00 early_entry_1100 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T10:55:05.379783-05:00 early_entry_1055 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T10:50:04.644321-05:00 early_entry_1050 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T10:45:04.509092-05:00 early_entry_1045 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T10:40:05.643886-05:00 early_entry_1040 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T10:35:05.516249-05:00 early_entry_1035 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261215112001)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261215112001)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261215112001)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261215112001)

</details>
