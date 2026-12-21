# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-21 10:40:06 EST`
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
   ADI           94.29               35            0.83              2.12        366.24               102.76         0.734          pass              0.808             62.3                           0.780                7.33              0.773                  ok            True                   True
   TXN           86.96               23            1.54              3.23        298.51                85.65         0.681          pass              0.452             37.1                           0.470                7.64              0.661                  ok            True                  False
  NXPI           83.33               18            2.09              4.01        271.87                79.05         0.655          pass              0.311             34.4                           0.469                4.13              0.534                  ok            True                  False
  AMGN          100.00               25            0.61              2.03        474.67                29.81         0.555          pass              0.694             46.2                           0.302               -1.79             -0.216                  ok            True                  False
  PANW           81.08               37            0.65              2.21        486.50                69.75         0.552          pass              0.448             61.4                           0.495                6.41              0.531                  ok            True                  False
 CMCSA           93.33               30            0.66              0.12         26.57                40.94         0.548          pass              0.594             16.7                           0.166                5.11             -0.104                  ok            True                  False
  CHTR           96.67               30            1.96              2.52        182.83                65.47         0.532          pass              0.662             25.0                           0.262               12.68              0.481                  ok            True                  False
  VRSK           91.30               23            1.03              1.50        206.27                28.33         0.503          pass              0.519             27.0                           0.318                1.37             -0.089                  ok            True                  False
  SOXL           60.71               28            5.79              1.83         44.48               284.77         0.847          pass              0.313             36.1                           0.566               27.85              3.109                  ok           False                  False
  DRAM           66.67               33            1.10              0.32         41.82               119.20         0.704          pass              0.337             37.8                           0.408                4.90              0.592                  ok           False                  False
  MPWR           70.00               30            1.68             18.09       1529.92               117.48         0.698          pass              0.337             44.6                           0.529               15.65              1.688                  ok           False                  False
  MCHP           78.57               28            1.15              0.52         64.29                86.35         0.674          pass              0.366             59.5                           0.692                5.29              0.724                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            detail
2026-12-21T10:40:06.279379-05:00 early_entry_1040 early_entry_shadow {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.83, "early_entry_score": 0.808, "early_reclaim_pct": 62.3, "entry_ask": 18.6, "entry_bid": 15.6, "entry_mode": "early", "entry_option_price": 17.1, "hypothetical_budget": 34939.95, "hypothetical_contracts": 20, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 18.0, "option_spread_pct": 17.54, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.78, "shadow_only": true, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.734, "top_candidates": [{"current_drop_pct": 0.83, "early_entry_score": 0.808, "early_reclaim_pct": 62.3, "matched_signals": 35, "recovery_stability_score": 0.78, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.734, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T10:35:06.717720-05:00 early_entry_1035 early_entry_shadow             {"contract_symbol": "ADI270122C00365000", "current_drop_pct": 0.82, "early_entry_score": 0.808, "early_reclaim_pct": 62.5, "entry_ask": 17.5, "entry_bid": 15.5, "entry_mode": "early", "entry_option_price": 16.5, "hypothetical_budget": 34939.95, "hypothetical_contracts": 21, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 18.0, "option_spread_pct": 12.12, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.76, "shadow_only": true, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.735, "top_candidates": [{"current_drop_pct": 0.82, "early_entry_score": 0.808, "early_reclaim_pct": 62.5, "matched_signals": 35, "recovery_stability_score": 0.76, "success_rate": 94.29, "ticker": "ADI", "timing_score": 0.735, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-21T10:30:04.255204-05:00 early_entry_1030 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T10:25:05.650871-05:00 early_entry_1025 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T10:20:06.058821-05:00 early_entry_1020 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T10:15:05.300494-05:00 early_entry_1015 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T10:10:05.220089-05:00 early_entry_1010 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T10:05:06.402429-05:00 early_entry_1005 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T10:00:05.420634-05:00 early_entry_1000 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T09:50:05.567289-05:00      manage_1000               exit                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"asset_type": "option", "contract_symbol": "MU270129C00800000", "fill_price": 58.8825, "pnl": -3271.25, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "MU"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261221104006)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261221104006)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261221104006)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261221104006)

</details>
