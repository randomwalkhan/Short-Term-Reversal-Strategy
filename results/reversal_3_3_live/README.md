# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-21 10:20:06 EST`
Last processed slot: `manage_1030`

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
   ADI           92.00               25            1.42              3.65        365.58               102.76         0.754          pass              0.600             35.0                           0.334                6.68              0.746                  ok            True                  False
   TXN           85.00               20            2.09              4.38        298.02                85.65         0.668          pass              0.311             14.8                           0.173                7.05              0.636                  ok            True                  False
  NXPI           80.00               15            2.92              5.59        271.19                79.05         0.624          pass              0.121              8.6                           0.107                3.25              0.496                  ok            True                  False
   WDC           80.49               41            1.11              2.85        363.88               109.36         0.618          pass              0.419             48.2                           0.350               20.81              2.418                  ok            True                  False
  AMGN          100.00               20            0.79              2.63        474.41                29.81         0.576          pass              0.615             30.2                           0.288               -1.97             -0.224                  ok            True                  False
  CHTR           96.67               30            1.81              2.33        182.91                65.47         0.546          pass              0.615              9.0                           0.115               12.85              0.488                  ok            True                  False
  SOXL           60.71               28            7.20              2.28         44.29               284.77         0.798          pass              0.261             20.5                           0.215               25.93              3.041                  ok           False                  False
  DRAM           66.67               33            1.32              0.39         41.79               119.20         0.693          pass              0.298             25.0                           0.232                4.66              0.581                  ok           False                  False
  MPWR           62.50               24            2.59             27.88       1525.72               117.48         0.677          pass              0.205             14.7                           0.160               14.58              1.646                  ok           False                  False
  MCHP           71.43               21            2.11              0.95         64.10                86.35         0.656          pass              0.217             26.1                           0.235                4.28              0.680                  ok           False                  False
    MU           70.00               30            2.41             13.58        800.55               127.80         0.651          pass              0.263             21.5                           0.196               16.05              1.995                  ok           False                  False
    ZS           73.53               34            1.32              2.63        283.32                96.09         0.622          pass              0.300             26.0                           0.195                2.50              0.014                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                           detail
2026-12-21T10:20:06.058821-05:00 early_entry_1020 early_entry_shadow                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T10:15:05.300494-05:00 early_entry_1015 early_entry_shadow                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T10:10:05.220089-05:00 early_entry_1010 early_entry_shadow                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T10:05:06.402429-05:00 early_entry_1005 early_entry_shadow                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T10:00:05.420634-05:00 early_entry_1000 early_entry_shadow                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T09:50:05.567289-05:00      manage_1000               exit {"asset_type": "option", "contract_symbol": "MU270129C00800000", "fill_price": 58.8825, "pnl": -3271.25, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "MU"}
2026-12-21T03:00:06.114976-05:00     data_refresh       data_refresh                                                                                                                                                        {'saved': 91, 'empty': 2}
2026-12-19T02:55:06.459049-05:00   share_ext_0255      market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:50:06.882605-05:00   share_ext_0250      market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:45:05.958116-05:00   share_ext_0245      market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261221102006)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261221102006)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261221102006)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261221102006)

</details>
