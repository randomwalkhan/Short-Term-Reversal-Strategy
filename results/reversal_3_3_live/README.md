# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-01 11:25:04 EST`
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
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day      trend_health_status  call_candidate  early_entry_candidate
  ROST           88.89               18            1.54              2.33        215.51                45.27         0.577          pass              0.413             21.6                           0.355               -4.40             -0.231                       ok            True                  False
  PANW           84.62               39            0.73              2.05        403.08                76.09         0.555          pass              0.622             83.2                           0.719               26.87              2.257                       ok            True                  False
  AAPL          100.00               20            1.06              2.62        352.88                28.25         0.549          pass              0.619             32.4                           0.285               -0.72              0.098                       ok            True                  False
  TMUS           81.82               22            0.72              0.85        168.73                29.22         0.540          pass              0.368             62.0                           0.591               -0.56              0.209                       ok            True                  False
  AMZN           83.33               30            1.10              2.00        257.88                46.16         0.516          pass              0.461             62.5                           0.399               -0.72             -0.237                       ok            True                  False
  ASML           72.73               33            0.47              4.35       1314.26                70.07         0.629          pass              0.438             74.0                           0.641               -6.89             -0.668  downtrend_blocked_slope           False                  False
   TRI           75.00               12            2.19              1.66        107.07                59.09         0.611          pass              0.142             22.5                           0.252               -2.04              0.453                       ok           False                  False
  MSFT           90.00               10            2.10              7.16        484.13                38.42         0.570          pass              0.333              3.2                           0.143               -7.74             -0.587  downtrend_blocked_slope           False                  False
  QCOM           78.57               28            1.80              2.16        169.81                75.72         0.568          pass              0.214             12.3                           0.188               -0.52              0.537                       ok           False                  False
  ISRG           81.48               27            1.14              3.42        427.36                48.88         0.567          pass              0.313             34.6                           0.276               -3.15              0.063 downtrend_blocked_streak           False                  False
  TEAM           80.85               47            0.12              0.13        144.93                73.13         0.566          pass              0.561             93.8                           0.592               -3.43              0.345                       ok           False                  False
   LIN           71.43                7            1.58              5.88        527.82                20.67         0.546          pass              0.120             21.7                           0.492               -0.29              0.275                       ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-01T11:25:04.072954-05:00 early_entry_1125 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T11:20:01.170651-05:00 early_entry_1120 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T11:15:05.586525-05:00 early_entry_1115 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T11:10:06.162602-05:00 early_entry_1110 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T11:05:06.882729-05:00 early_entry_1105 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T11:00:04.863316-05:00 early_entry_1100 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:55:03.905031-05:00 early_entry_1055 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:50:06.679101-05:00 early_entry_1050 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:45:04.069624-05:00 early_entry_1045 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:40:06.135636-05:00 early_entry_1040 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261201112504)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261201112504)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261201112504)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261201112504)

</details>
