# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-01 11:05:06 EST`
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
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day      trend_health_status  call_candidate  early_entry_candidate
  ROST           88.24               17            1.66              2.51        215.43                45.27         0.576          pass              0.371             15.6                           0.310               -4.51             -0.237                       ok            True                  False
  PANW           84.62               39            0.68              1.93        403.13                76.09         0.559          pass              0.625             84.2                           0.795               26.93              2.259                       ok            True                  False
  AAPL          100.00               21            0.92              2.28        353.02                28.25         0.551          pass              0.652             41.3                           0.450               -0.58              0.105                       ok            True                  False
  TMUS           82.61               23            0.62              0.73        168.79                29.22         0.541          pass              0.413             67.6                           0.749               -0.45              0.214                       ok            True                  False
  AMZN           84.38               32            0.68              1.23        258.21                46.16         0.530          pass              0.547             76.9                           0.717               -0.29             -0.218                       ok            True                  False
  ORLY          100.00               14            1.34              0.89         94.22                20.56         0.529          pass              0.526             15.3                           0.194                0.68              0.294                       ok            True                  False
  ASML           74.29               35            0.24              2.19       1315.19                70.07         0.632          pass              0.491             86.9                           0.869               -6.67             -0.657  downtrend_blocked_slope           False                  False
   TRI           75.00               12            2.03              1.53        107.12                59.09         0.621          pass              0.160             28.2                           0.576               -1.88              0.461                       ok           False                  False
  QCOM           78.57               28            1.69              2.02        169.86                75.72         0.576          pass              0.221             14.4                           0.210               -0.40              0.543                       ok           False                  False
  MSFT           93.33               15            1.82              6.19        484.55                38.42         0.559          pass              0.484             13.2                           0.285               -7.47             -0.574  downtrend_blocked_slope           False                  False
  ISRG           84.85               33            0.73              2.19        427.89                48.88         0.558          pass              0.513             58.2                           0.554               -2.75              0.082 downtrend_blocked_streak           False                  False
   LIN           80.00                5            1.81              6.73        527.45                20.67         0.554          pass              0.086             10.3                           0.300               -0.52              0.264                       ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                            detail
2026-12-01T11:05:06.882729-05:00 early_entry_1105 early_entry_shadow                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T11:00:04.863316-05:00 early_entry_1100 early_entry_shadow                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:55:03.905031-05:00 early_entry_1055 early_entry_shadow                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:50:06.679101-05:00 early_entry_1050 early_entry_shadow                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:45:04.069624-05:00 early_entry_1045 early_entry_shadow                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:40:06.135636-05:00 early_entry_1040 early_entry_shadow                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:35:06.117960-05:00 early_entry_1035 early_entry_shadow                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:35:06.117960-05:00      manage_1030               exit {"asset_type": "option", "contract_symbol": "AMGN270115C00460000", "fill_price": 23.13, "pnl": -5140.0, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "AMGN"}
2026-12-01T10:30:06.077427-05:00 early_entry_1030 early_entry_shadow                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:25:05.976208-05:00 early_entry_1025 early_entry_shadow                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261201110506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261201110506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261201110506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261201110506)

</details>
