# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-21 10:15:05 EST`
Last processed slot: `early_entry_1015`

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

- Cash: `$69,879.90`
- Equity: `$69,879.90`
- Realized PnL: `$59,879.90`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-21)

```text
ticker asset_type execution_mode        instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price      pnl  return_pct           exit_reason
    MU     option         option MU270129C00800000      5          2026-12-18         2026-12-21       65.425     58.8825 -3271.25       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
   ADI           90.91               22            1.50              3.85        365.50               102.76         0.763          pass              0.542             31.4                           0.283                6.60              0.742                  ok            True                  False
   TXN           85.71               21            1.92              4.03        298.17                85.65         0.672          pass              0.358             21.8                           0.248                7.23              0.644                  ok            True                  False
  NXPI           81.25               16            2.46              4.71        271.57                79.05         0.644          pass              0.207             23.0                           0.200                3.74              0.517                  ok            True                  False
   WDC           80.95               42            0.75              1.93        364.27               109.36         0.632          pass              0.483             64.9                           0.430               21.25              2.435                  ok            True                  False
  AMGN          100.00               24            0.64              2.12        474.63                29.81         0.560          pass              0.681             43.8                           0.394               -1.82             -0.217                  ok            True                  False
  CHTR           96.97               33            1.44              1.86        183.11                65.47         0.549          pass              0.691             27.5                           0.271               13.27              0.505                  ok            True                  False
  PANW           81.08               37            0.82              2.80        486.25                69.75         0.544          pass              0.392             42.8                           0.283                6.22              0.523                  ok            True                  False
  VRSK           91.30               23            0.96              1.40        206.31                28.33         0.508          pass              0.516             25.6                           0.311                1.44             -0.086                  ok            True                  False
  SOXL           60.71               28            7.07              2.24         44.31               284.77         0.803          pass              0.266             22.0                           0.205               26.11              3.047                  ok           False                  False
  DRAM           66.67               33            1.11              0.33         41.82               119.20         0.703          pass              0.335             37.2                           0.285                4.89              0.591                  ok           False                  False
  MPWR           64.00               25            2.36             25.39       1526.79               117.48         0.685          pass              0.235             22.3                           0.204               14.85              1.656                  ok           False                  False
  MCHP           72.73               22            1.91              0.86         64.14                86.35         0.662          pass              0.246             33.2                           0.276                4.49              0.690                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                           detail
2026-12-21T10:15:05.300494-05:00 early_entry_1015 early_entry_shadow                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T10:10:05.220089-05:00 early_entry_1010 early_entry_shadow                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T10:05:06.402429-05:00 early_entry_1005 early_entry_shadow                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T10:00:05.420634-05:00 early_entry_1000 early_entry_shadow                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T09:50:05.567289-05:00      manage_1000               exit {"asset_type": "option", "contract_symbol": "MU270129C00800000", "fill_price": 58.8825, "pnl": -3271.25, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "MU"}
2026-12-21T03:00:06.114976-05:00     data_refresh       data_refresh                                                                                                                                                        {'saved': 91, 'empty': 2}
2026-12-19T02:55:06.459049-05:00   share_ext_0255      market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:50:06.882605-05:00   share_ext_0250      market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:45:05.958116-05:00   share_ext_0245      market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:40:01.720956-05:00   share_ext_0240      market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261221101505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261221101505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261221101505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261221101505)

</details>
