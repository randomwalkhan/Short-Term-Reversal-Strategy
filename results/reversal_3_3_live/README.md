# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-22 11:00:05 EST`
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

- Cash: `$66,648.90`
- Equity: `$66,648.90`
- Realized PnL: `$56,648.90`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-22)

```text
ticker asset_type execution_mode         instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct           exit_reason
   TXN     option         option TXN270219C00285000     12          2026-12-21         2026-12-22       26.925     24.2325 -3231.0       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day      trend_health_status  call_candidate  early_entry_candidate
   ADI           81.82               11            3.97             10.23        363.84                97.60         0.655          pass              0.178             19.3                           0.559                4.56              0.902                       ok            True                  False
  MCHP           82.35               34            0.60              0.27         64.81                83.54         0.636          pass              0.545             86.1                           0.760               10.14              1.162                       ok            True                  False
   TXN           80.00               10            4.00              8.38        295.44                79.98         0.569          pass              0.120             21.1                           0.620                3.94              0.780                       ok            True                  False
  NXPI           84.62               13            3.84              7.32        269.21                74.39         0.547          pass              0.284             28.7                           0.677                3.08              0.699                       ok            True                  False
  ODFL           87.88               33            0.54              0.64        169.18                34.20         0.510          pass              0.555             46.8                           0.566               -3.41             -0.352                       ok            True                  False
  FTNT           85.71               42            0.07              0.09        195.09                67.53         0.598          pass              0.695             94.3                           0.511                5.66              1.004                       ok           False                  False
    ZS           77.78               36            1.06              2.13        285.28                92.53         0.594          pass              0.395             54.0                           0.458               -1.47              0.403                       ok           False                  False
  PANW           82.50               40            0.26              0.90        492.88                65.12         0.582          pass              0.585             86.8                           0.642                4.43              0.925                       ok           False                  False
  CRWD           78.95               38            1.11              1.99        255.27                82.90         0.571          pass              0.412             56.1                           0.414               -1.54              0.405 downtrend_blocked_streak           False                  False
  UPRO           70.37               27            1.65              1.42        122.63                77.43         0.568          pass              0.258             29.4                           0.308                1.06              0.513                       ok           False                  False
  CHTR          100.00               43            0.25              0.31        174.79                67.33         0.558          pass              0.836             60.2                           0.318               -2.19             -0.143                       ok           False                  False
   CEG           86.05               43            0.07              0.15        280.67                56.87         0.550          pass              0.705             96.3                           0.725               16.82              2.050                       ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-22T11:00:05.523367-05:00 early_entry_1100 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T10:55:05.336229-05:00 early_entry_1055 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T10:50:05.922520-05:00 early_entry_1050 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T10:45:05.283369-05:00 early_entry_1045 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T10:40:05.413832-05:00 early_entry_1040 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T10:35:05.570625-05:00 early_entry_1035 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T10:30:05.292686-05:00 early_entry_1030 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T10:25:05.693811-05:00 early_entry_1025 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T10:20:06.301184-05:00 early_entry_1020 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T10:15:05.597609-05:00 early_entry_1015 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261222110005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261222110005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261222110005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261222110005)

</details>
