# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-01 10:35:06 EST`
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
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day     trend_health_status  call_candidate  early_entry_candidate
  QCOM           81.82               33            1.07              1.27        170.18                75.72         0.585          pass              0.398             46.0                           0.420                0.23              0.571                      ok            True                  False
  ROST           86.67               15            1.87              2.83        215.30                45.27         0.575          pass              0.271              0.7                           0.154               -4.72             -0.246                      ok            True                  False
  AAPL          100.00               20            1.02              2.53        352.92                28.25         0.552          pass              0.627             35.0                           0.462               -0.68              0.100                      ok            True                  False
  PANW           83.78               37            1.05              2.98        402.68                76.09         0.549          pass              0.563             75.7                           0.666               26.45              2.242                      ok            True                  False
  TMUS           84.21               19            1.02              1.20        168.58                29.22         0.544          pass              0.366             46.4                           0.618               -0.85              0.195                      ok            True                  False
  AMZN           83.33               30            1.04              1.88        257.94                46.16         0.520          pass              0.468             64.7                           0.527               -0.66             -0.234                      ok            True                  False
  DASH           82.05               39            1.26              1.48        167.48                65.62         0.518          pass              0.468             55.9                           0.665               -2.23              0.134                      ok            True                  False
   WDC           74.42               43            0.39              0.89        321.25               127.81         0.753          pass              0.485             69.8                           0.414               14.04              0.983                      ok           False                  False
  ASML           70.37               27            1.22             11.28       1311.29                70.07         0.618          pass              0.273             32.5                           0.284               -7.59             -0.702 downtrend_blocked_slope           False                  False
   TRI           72.73               11            2.38              1.79        107.01                59.09         0.605          pass              0.115             16.1                           0.328               -2.22              0.445                      ok           False                  False
    ZS           84.78               46            0.36              0.66        260.18                88.36         0.593          pass              0.654             89.2                           0.483               35.99              3.526                      ok           False                  False
  MSFT           92.31               13            1.89              6.45        484.43                38.42         0.567          pass              0.412              2.5                           0.157               -7.55             -0.577 downtrend_blocked_slope           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                            detail
2026-12-01T10:35:06.117960-05:00 early_entry_1035 early_entry_shadow                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:35:06.117960-05:00      manage_1030               exit {"asset_type": "option", "contract_symbol": "AMGN270115C00460000", "fill_price": 23.13, "pnl": -5140.0, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "AMGN"}
2026-12-01T10:30:06.077427-05:00 early_entry_1030 early_entry_shadow                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:25:05.976208-05:00 early_entry_1025 early_entry_shadow                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:20:01.117957-05:00 early_entry_1020 early_entry_shadow                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:15:06.083970-05:00 early_entry_1015 early_entry_shadow                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:10:06.627925-05:00 early_entry_1010 early_entry_shadow                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:05:06.718465-05:00 early_entry_1005 early_entry_shadow                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:00:05.042838-05:00 early_entry_1000 early_entry_shadow                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T00:00:05.878043-05:00     data_refresh       data_refresh                                                                                                                                                         {'saved': 91, 'empty': 2}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261201103506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261201103506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261201103506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261201103506)

</details>
