# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-01 11:00:04 EST`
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
  ROST           88.24               17            1.61              2.44        215.46                45.27         0.578          pass              0.378             18.0                           0.345               -4.47             -0.234                       ok            True                  False
  PANW           84.62               39            0.86              2.44        402.92                76.09         0.548          pass              0.612             80.1                           0.797               26.70              2.251                       ok            True                  False
  AAPL          100.00               23            0.88              2.17        353.07                28.25         0.541          pass              0.673             44.1                           0.602               -0.53              0.107                       ok            True                  False
  MDLZ          100.00               24            0.52              0.24         66.86                20.81         0.532          pass              0.708             53.9                           0.487               -1.38              0.065                       ok            True                  False
  ORLY          100.00               16            1.29              0.85         94.23                20.56         0.519          pass              0.548             18.7                           0.247                0.73              0.296                       ok            True                  False
  ASML           74.29               35            0.27              2.47       1315.07                70.07         0.630          pass              0.485             85.2                           0.858               -6.70             -0.659  downtrend_blocked_slope           False                  False
   TRI           76.92               13            1.97              1.48        107.14                59.09         0.620          pass              0.174             30.5                           0.622               -1.81              0.464                       ok           False                  False
  QCOM           78.57               28            1.59              1.90        169.92                75.72         0.582          pass              0.237             19.4                           0.281               -0.30              0.547                       ok           False                  False
  MSFT           92.86               14            1.85              6.31        484.50                38.42         0.563          pass              0.460             11.5                           0.268               -7.51             -0.575  downtrend_blocked_slope           False                  False
  ISRG           84.85               33            0.73              2.18        427.89                48.88         0.558          pass              0.513             58.3                           0.600               -2.75              0.082 downtrend_blocked_streak           False                  False
   LIN           80.00                5            1.79              6.66        527.49                20.67         0.556          pass              0.090             11.4                           0.307               -0.50              0.265                       ok           False                  False
  TMUS           83.33               24            0.49              0.58        168.85                29.22         0.543          pass              0.459             74.1                           0.822               -0.33              0.220                       ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                            detail
2026-12-01T11:00:04.863316-05:00 early_entry_1100 early_entry_shadow                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:55:03.905031-05:00 early_entry_1055 early_entry_shadow                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:50:06.679101-05:00 early_entry_1050 early_entry_shadow                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:45:04.069624-05:00 early_entry_1045 early_entry_shadow                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:40:06.135636-05:00 early_entry_1040 early_entry_shadow                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:35:06.117960-05:00 early_entry_1035 early_entry_shadow                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:35:06.117960-05:00      manage_1030               exit {"asset_type": "option", "contract_symbol": "AMGN270115C00460000", "fill_price": 23.13, "pnl": -5140.0, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "AMGN"}
2026-12-01T10:30:06.077427-05:00 early_entry_1030 early_entry_shadow                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:25:05.976208-05:00 early_entry_1025 early_entry_shadow                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:20:01.117957-05:00 early_entry_1020 early_entry_shadow                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261201110004)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261201110004)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261201110004)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261201110004)

</details>
