# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-22 11:15:04 EST`
Last processed slot: `early_entry_1115`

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
   ADI           80.00               10            4.07             10.49        363.73                97.60         0.653          pass              0.117             17.2                           0.459                4.45              0.897                       ok            True                  False
  MCHP           82.35               34            0.64              0.29         64.81                83.54         0.634          pass              0.542             85.2                           0.799               10.09              1.160                       ok            True                  False
   TXN           80.00               10            4.20              8.79        295.26                79.98         0.558          pass              0.108             17.3                           0.366                3.73              0.771                       ok            True                  False
  CHTR          100.00               35            1.06              1.30        174.36                67.33         0.555          pass              0.631              3.1                           0.079               -2.99             -0.180                       ok            True                  False
  NXPI           83.33               12            4.15              7.91        268.96                74.39         0.533          pass              0.224             22.9                           0.457                2.75              0.684                       ok            True                  False
  ODFL           87.88               33            0.55              0.65        169.18                34.20         0.510          pass              0.554             46.5                           0.547               -3.41             -0.352                       ok            True                  False
    ZS           77.14               35            1.18              2.37        285.18                92.53         0.592          pass              0.372             48.9                           0.433               -1.58              0.398 downtrend_blocked_streak           False                  False
  PANW           82.50               40            0.22              0.76        492.93                65.12         0.584          pass              0.591             88.7                           0.705                4.47              0.927                       ok           False                  False
  CRWD           78.95               38            1.22              2.18        255.18                82.90         0.564          pass              0.398             51.8                           0.341               -1.64              0.400 downtrend_blocked_streak           False                  False
  UPRO           70.37               27            2.02              1.74        122.49                77.43         0.547          pass              0.209             13.5                           0.172                0.68              0.496                       ok           False                  False
  TMUS           88.46               26            0.38              0.45        168.36                29.99         0.538          pass              0.484             32.6                           0.361                1.55              0.206                       ok           False                  False
  VRTX           87.50               16            1.81              6.63        521.30                40.95         0.531          pass              0.321              9.2                           0.163               -4.69             -0.330  downtrend_blocked_slope           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-22T11:15:04.464941-05:00 early_entry_1115 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T11:10:04.363643-05:00 early_entry_1110 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T11:05:04.310884-05:00 early_entry_1105 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T11:00:05.523367-05:00 early_entry_1100 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T10:55:05.336229-05:00 early_entry_1055 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T10:50:05.922520-05:00 early_entry_1050 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T10:45:05.283369-05:00 early_entry_1045 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T10:40:05.413832-05:00 early_entry_1040 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T10:35:05.570625-05:00 early_entry_1035 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T10:30:05.292686-05:00 early_entry_1030 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261222111504)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261222111504)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261222111504)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261222111504)

</details>
