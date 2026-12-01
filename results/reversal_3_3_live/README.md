# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-01 11:30:05 EST`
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

- Cash: `$98,829.80`
- Equity: `$98,829.80`
- Realized PnL: `$88,829.80`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-01)

```text
ticker asset_type execution_mode          instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct           exit_reason
  AMGN     option         option AMGN270115C00460000     20          2026-11-30         2026-12-01         25.7       23.13 -5140.0       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day     trend_health_status  call_candidate  early_entry_candidate
  ROST           88.24               17            1.61              2.44        215.46                45.27         0.578          pass              0.378             17.9                           0.338               -4.47             -0.235                      ok            True                  False
  AAPL          100.00               22            0.88              2.19        353.06                28.25         0.547          pass              0.666             43.6                           0.472               -0.54              0.106                      ok            True                  False
  PANW           84.62               39            0.88              2.50        402.89                76.09         0.545          pass              0.610             79.6                           0.651               26.67              2.250                      ok            True                  False
  TMUS           82.61               23            0.63              0.75        168.78                29.22         0.540          pass              0.410             66.7                           0.601               -0.47              0.213                      ok            True                  False
  AMZN           83.87               31            0.86              1.56        258.07                46.16         0.525          pass              0.508             70.6                           0.517               -0.48             -0.226                      ok            True                  False
  VRSK           82.86               35            0.54              0.76        202.93                36.86         0.500          pass              0.458             54.9                           0.420               -4.98             -0.203                      ok            True                  False
  ASML           74.29               35            0.19              1.80       1315.36                70.07         0.634          pass              0.498             89.3                           0.714               -6.63             -0.655 downtrend_blocked_slope           False                  False
   TRI           72.73               11            2.30              1.74        107.04                59.09         0.609          pass              0.124             18.7                           0.240               -2.15              0.448                      ok           False                  False
    ZS           85.11               47            0.02              0.03        260.45                88.36         0.605          pass              0.695             99.5                           0.687               36.46              3.541                      ok           False                  False
  QCOM           78.57               28            1.41              1.69        170.01                75.72         0.592          pass              0.273             31.2                           0.331               -0.12              0.555                      ok           False                  False
  TEAM           80.85               47            0.07              0.07        144.95                73.13         0.569          pass              0.569             96.5                           0.576               -3.37              0.347                      ok           False                  False
  MSFT           91.67               12            1.95              6.64        484.35                38.42         0.568          pass              0.412             10.1                           0.205               -7.60             -0.580 downtrend_blocked_slope           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-01T11:30:05.958756-05:00 early_entry_1130 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T11:25:04.072954-05:00 early_entry_1125 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T11:20:01.170651-05:00 early_entry_1120 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T11:15:05.586525-05:00 early_entry_1115 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T11:10:06.162602-05:00 early_entry_1110 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T11:05:06.882729-05:00 early_entry_1105 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T11:00:04.863316-05:00 early_entry_1100 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:55:03.905031-05:00 early_entry_1055 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:50:06.679101-05:00 early_entry_1050 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:45:04.069624-05:00 early_entry_1045 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261201113005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261201113005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261201113005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261201113005)

</details>
