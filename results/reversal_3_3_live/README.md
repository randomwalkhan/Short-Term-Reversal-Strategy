# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-01 10:50:06 EST`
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
  ROST           88.89               18            1.52              2.31        215.52                45.27         0.578          pass              0.415             22.4                           0.329               -4.39             -0.230                       ok            True                  False
  QCOM           81.82               33            1.22              1.46        170.11                75.72         0.576          pass              0.374             38.3                           0.450                0.08              0.564                       ok            True                  False
  PANW           84.62               39            0.93              2.64        402.83                76.09         0.544          pass              0.606             78.4                           0.749               26.60              2.248                       ok            True                  False
  TMUS           83.33               24            0.58              0.69        168.81                29.22         0.538          pass              0.444             69.5                           0.812               -0.42              0.216                       ok            True                  False
  AAPL           96.00               25            0.75              1.85        353.21                28.25         0.532          pass              0.710             52.3                           0.667               -0.41              0.113                       ok            True                  False
  ASML           71.88               32            0.71              6.51       1313.34                70.07         0.620          pass              0.392             61.0                           0.638               -7.11             -0.679  downtrend_blocked_slope           False                  False
   TRI           76.92               13            2.02              1.53        107.13                59.09         0.617          pass              0.167             28.5                           0.617               -1.87              0.461                       ok           False                  False
  MSFT           92.31               13            1.90              6.48        484.42                38.42         0.566          pass              0.432              9.1                           0.181               -7.55             -0.578  downtrend_blocked_slope           False                  False
  ISRG           85.29               34            0.70              2.10        427.93                48.88         0.554          pass              0.536             60.0                           0.727               -2.72              0.084 downtrend_blocked_streak           False                  False
   LIN           80.00                5            1.84              6.85        527.41                20.67         0.553          pass              0.082              8.9                           0.231               -0.55              0.263                       ok           False                  False
  CHTR           78.05               41            0.75              0.79        149.89                68.85         0.542          pass              0.446             63.8                           0.375                7.30              1.121                       ok           False                  False
  CRWD           87.50               48            0.13              0.21        235.15                75.28         0.541          pass              0.745             96.8                           0.766                5.26             -0.107                       ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                            detail
2026-12-01T10:50:06.679101-05:00 early_entry_1050 early_entry_shadow                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:45:04.069624-05:00 early_entry_1045 early_entry_shadow                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:40:06.135636-05:00 early_entry_1040 early_entry_shadow                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:35:06.117960-05:00 early_entry_1035 early_entry_shadow                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:35:06.117960-05:00      manage_1030               exit {"asset_type": "option", "contract_symbol": "AMGN270115C00460000", "fill_price": 23.13, "pnl": -5140.0, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "AMGN"}
2026-12-01T10:30:06.077427-05:00 early_entry_1030 early_entry_shadow                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:25:05.976208-05:00 early_entry_1025 early_entry_shadow                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:20:01.117957-05:00 early_entry_1020 early_entry_shadow                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:15:06.083970-05:00 early_entry_1015 early_entry_shadow                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:10:06.627925-05:00 early_entry_1010 early_entry_shadow                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261201105006)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261201105006)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261201105006)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261201105006)

</details>
