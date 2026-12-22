# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-22 11:30:06 EST`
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
  MCHP           81.25               32            0.81              0.37         64.77                83.54         0.635          pass              0.487             81.2                           0.628                9.91              1.152                       ok            True                  False
   TXN           80.00               10            4.31              9.03        295.16                79.98         0.551          pass              0.100             15.0                           0.240                3.61              0.766                       ok            True                  False
  TMUS           86.36               22            0.64              0.76        168.22                29.99         0.544          pass              0.304              0.0                           0.217                1.29              0.194                       ok            True                  False
  CHTR          100.00               29            1.97              2.41        173.89                67.33         0.532          pass              0.582              0.6                           0.014               -3.87             -0.222                       ok            True                  False
  NXPI           83.33               12            4.22              8.04        268.91                74.39         0.529          pass              0.220             21.7                           0.360                2.68              0.681                       ok            True                  False
  ODFL           87.50               32            0.70              0.83        169.11                34.20         0.506          pass              0.493             31.8                           0.315               -3.56             -0.359                       ok            True                  False
   ADI           88.89                9            4.19             10.80        363.59                97.60         0.662          pass              0.347             14.8                           0.251                4.31              0.892                       ok           False                  False
    ZS           77.14               35            1.16              2.32        285.20                92.53         0.594          pass              0.376             49.9                           0.472               -1.56              0.399 downtrend_blocked_streak           False                  False
  PANW           82.93               41            0.19              0.67        492.97                65.12         0.580          pass              0.606             90.1                           0.691                4.50              0.928                       ok           False                  False
  CRWD           78.95               38            1.05              1.88        255.32                82.90         0.575          pass              0.420             58.6                           0.545               -1.47              0.408                       ok           False                  False
  UPRO           66.67               24            2.16              1.87        122.44                77.43         0.552          pass              0.177              9.4                           0.157                0.54              0.489                       ok           False                  False
  VRTX           87.50               16            1.83              6.71        521.26                40.95         0.530          pass              0.317              8.1                           0.142               -4.71             -0.331  downtrend_blocked_slope           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-22T11:30:06.010108-05:00 early_entry_1130 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T11:25:06.258336-05:00 early_entry_1125 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T11:20:05.842939-05:00 early_entry_1120 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T11:15:04.464941-05:00 early_entry_1115 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T11:10:04.363643-05:00 early_entry_1110 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T11:05:04.310884-05:00 early_entry_1105 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T11:00:05.523367-05:00 early_entry_1100 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T10:55:05.336229-05:00 early_entry_1055 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T10:50:05.922520-05:00 early_entry_1050 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T10:45:05.283369-05:00 early_entry_1045 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261222113006)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261222113006)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261222113006)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261222113006)

</details>
