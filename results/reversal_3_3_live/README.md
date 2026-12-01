# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-01 11:35:06 EST`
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
  QCOM           81.82               33            1.12              1.34        170.16                75.72         0.582          pass              0.397             45.6                           0.540                0.18              0.569                      ok            True                  False
  ROST           87.50               16            1.77              2.69        215.36                45.27         0.574          pass              0.326              9.6                           0.258               -4.63             -0.242                      ok            True                  False
  PANW           82.35               34            1.33              3.76        402.35                76.09         0.548          pass              0.486             69.3                           0.546               26.10              2.229                      ok            True                  False
   LIN           81.82               11            1.36              5.06        528.17                20.67         0.544          pass              0.207             32.6                           0.654               -0.07              0.285                      ok            True                  False
  AAPL          100.00               23            0.87              2.16        353.08                28.25         0.542          pass              0.674             44.5                           0.504               -0.53              0.107                      ok            True                  False
  TMUS           83.33               24            0.52              0.62        168.84                29.22         0.541          pass              0.454             72.6                           0.658               -0.36              0.218                      ok            True                  False
  AMZN           84.38               32            0.75              1.36        258.16                46.16         0.526          pass              0.539             74.3                           0.576               -0.37             -0.221                      ok            True                  False
  ORLY          100.00               16            1.28              0.85         94.24                20.56         0.520          pass              0.550             19.3                           0.307                0.74              0.297                      ok            True                  False
   TRI           75.00               12            2.17              1.63        107.08                59.09         0.613          pass              0.145             23.4                           0.404               -2.01              0.454                      ok           False                  False
    ZS           85.11               47            0.15              0.27        260.35                88.36         0.597          pass              0.683             95.6                           0.535               36.28              3.536                      ok           False                  False
  TEAM           80.85               47            0.05              0.05        144.96                73.13         0.570          pass              0.572             97.6                           0.574               -3.35              0.348                      ok           False                  False
  MSFT           88.89                9            2.20              7.50        483.99                38.42         0.568          pass              0.312              6.0                           0.236               -7.84             -0.591 downtrend_blocked_slope           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-01T11:35:06.940209-05:00 early_entry_1135 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T11:30:05.958756-05:00 early_entry_1130 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T11:25:04.072954-05:00 early_entry_1125 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T11:20:01.170651-05:00 early_entry_1120 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T11:15:05.586525-05:00 early_entry_1115 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T11:10:06.162602-05:00 early_entry_1110 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T11:05:06.882729-05:00 early_entry_1105 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T11:00:04.863316-05:00 early_entry_1100 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:55:03.905031-05:00 early_entry_1055 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:50:06.679101-05:00 early_entry_1050 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261201113506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261201113506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261201113506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261201113506)

</details>
