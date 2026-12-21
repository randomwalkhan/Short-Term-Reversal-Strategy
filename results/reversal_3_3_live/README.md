# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-21 10:05:06 EST`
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
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
   ADI           90.00               20            1.83              4.70        365.14               102.76         0.760          pass              0.409              0.0                           0.170                6.24              0.727                                 ok            True                  False
   TXN           84.21               19            2.18              4.58        297.94                85.65         0.669          pass              0.253              4.7                           0.204                6.95              0.631                                 ok            True                  False
  NXPI           80.00               15            2.69              5.15        271.38                79.05         0.640          pass              0.097              0.0                           0.150                3.50              0.507                                 ok            True                  False
  CHTR           97.14               35            1.29              1.66        183.20                65.47         0.549          pass              0.677             18.6                           0.262               13.45              0.512                                 ok            True                  False
  VRSK           92.86               28            0.52              0.76        206.58                28.33         0.511          pass              0.591             25.7                           0.356                1.89             -0.066                                 ok            True                  False
  SOXL           60.00               25            7.93              2.51         44.19               284.77         0.785          pass              0.201              7.4                           0.175               24.94              3.005                                 ok           False                  False
  DRAM           65.62               32            1.49              0.44         41.77               119.20         0.689          pass              0.262             15.5                           0.233                4.49              0.573                                 ok           False                  False
  MPWR           62.50               24            2.55             27.48       1525.89               117.48         0.681          pass              0.180              6.2                           0.110               14.62              1.647                                 ok           False                  False
  MSTR           68.75               48            0.08              0.04         59.13               112.28         0.648          pass              0.556             96.9                           0.718               -9.17             -1.610 downtrend_blocked_slope_and_streak           False                  False
  MCHP           70.00               20            2.39              1.08         64.05                86.35         0.648          pass              0.132              0.0                           0.190                3.98              0.667                                 ok           False                  False
    MU           68.97               29            2.56             14.47        800.17               127.80         0.647          pass              0.241             16.4                           0.242               15.87              1.987                                 ok           False                  False
    ZS           75.00               36            1.05              2.10        283.55                96.09         0.630          pass              0.299             20.8                           0.214                2.78              0.026                                 ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                           detail
2026-12-21T10:05:06.402429-05:00 early_entry_1005 early_entry_shadow                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T10:00:05.420634-05:00 early_entry_1000 early_entry_shadow                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T09:50:05.567289-05:00      manage_1000               exit {"asset_type": "option", "contract_symbol": "MU270129C00800000", "fill_price": 58.8825, "pnl": -3271.25, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "MU"}
2026-12-21T03:00:06.114976-05:00     data_refresh       data_refresh                                                                                                                                                        {'saved': 91, 'empty': 2}
2026-12-19T02:55:06.459049-05:00   share_ext_0255      market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:50:06.882605-05:00   share_ext_0250      market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:45:05.958116-05:00   share_ext_0245      market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:40:01.720956-05:00   share_ext_0240      market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:35:06.859276-05:00   share_ext_0235      market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:30:06.211118-05:00   share_ext_0230      market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261221100506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261221100506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261221100506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261221100506)

</details>
