# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-21 09:55:05 EST`
Last processed slot: `manage_1000`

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
   ADI           93.55               31            1.00              2.57        366.05               102.76         0.752          pass              0.611             11.6                           0.153                7.14              0.765                  ok            True                  False
   TXN           87.50               24            1.42              2.99        298.62                85.65         0.687          pass              0.419             19.0                           0.234                7.77              0.666                  ok            True                  False
  NXPI           86.96               23            1.63              3.12        272.25                79.05         0.664          pass              0.394             18.4                           0.176                4.63              0.556                  ok            True                  False
   WDC           80.95               42            0.61              1.57        364.43               109.36         0.640          pass              0.504             71.5                           0.547               21.43              2.441                  ok            True                  False
   PEP           90.91               11            1.08              1.06        138.92                20.81         0.561          pass              0.452             32.7                           0.279                0.15              0.116                  ok            True                  False
  SOXL           60.71               28            5.90              1.87         44.50               284.77         0.857          pass              0.218              3.9                           0.180               27.79              3.107                  ok           False                  False
  NVDA           65.00               40            0.16              0.16        141.15               133.93         0.768          pass              0.354             25.7                           0.158                7.73              0.649                  ok           False                  False
  DRAM           66.67               36            0.58              0.17         41.89               119.20         0.718          pass              0.392             49.0                           0.313                5.45              0.615                  ok           False                  False
  MPWR           67.74               31            1.39             14.97       1531.26               117.48         0.710          pass              0.319             36.1                           0.324               15.99              1.701                  ok           False                  False
  MCHP           78.57               28            1.22              0.55         64.27                86.35         0.676          pass              0.315             42.3                           0.359                5.22              0.721                  ok           False                  False
    MU           68.57               35            1.54              8.67        802.65               127.80         0.673          pass              0.325             30.3                           0.241               17.09              2.035                  ok           False                  False
    ZS           76.32               38            0.94              1.87        283.65                96.09         0.629          pass              0.258              2.9                           0.167                2.90              0.031                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et           slot    event_type                                                                                                                                                                           detail
2026-12-21T09:50:05.567289-05:00    manage_1000          exit {"asset_type": "option", "contract_symbol": "MU270129C00800000", "fill_price": 58.8825, "pnl": -3271.25, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "MU"}
2026-12-21T03:00:06.114976-05:00   data_refresh  data_refresh                                                                                                                                                        {'saved': 91, 'empty': 2}
2026-12-19T02:55:06.459049-05:00 share_ext_0255 market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:50:06.882605-05:00 share_ext_0250 market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:45:05.958116-05:00 share_ext_0245 market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:40:01.720956-05:00 share_ext_0240 market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:35:06.859276-05:00 share_ext_0235 market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:30:06.211118-05:00 share_ext_0230 market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:25:06.464340-05:00 share_ext_0225 market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:20:06.654049-05:00 share_ext_0220 market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261221095505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261221095505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261221095505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261221095505)

</details>
