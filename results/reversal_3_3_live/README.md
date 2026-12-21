# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-21 10:00:05 EST`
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
   ADI           92.59               27            1.35              3.46        365.67               102.76         0.753          pass              0.528              1.2                           0.052                6.76              0.749                  ok            True                  False
   TXN           86.96               23            1.63              3.43        298.43                85.65         0.681          pass              0.365              8.3                           0.210                7.54              0.657                  ok            True                  False
  NXPI           84.21               19            1.93              3.70        272.00                79.05         0.666          pass              0.277             12.6                           0.191                4.30              0.542                  ok            True                  False
   WDC           80.95               42            0.54              1.37        364.51               109.36         0.644          pass              0.515             75.1                           0.639               21.52              2.445                  ok            True                  False
  CHTR           96.97               33            1.37              1.77        183.15                65.47         0.556          pass              0.649             13.3                           0.168               13.35              0.508                  ok            True                  False
  CDNS           84.62               39            0.52              1.18        323.82                57.87         0.522          pass              0.389              6.9                           0.176               11.20              0.836                  ok            True                  False
  PYPL           94.12               34            0.53              0.21         55.28                37.13         0.507          pass              0.676             29.8                           0.351               -4.78             -0.532                  ok            True                  False
  SOXL           60.71               28            6.52              2.07         44.38               284.77         0.832          pass              0.237             11.4                           0.201               26.86              3.074                  ok           False                  False
  MPWR           70.00               30            1.45             15.56       1531.00               117.48         0.715          pass              0.306             33.5                           0.289               15.92              1.699                  ok           False                  False
  DRAM           68.57               35            1.06              0.31         41.83               119.20         0.701          pass              0.299             20.6                           0.254                4.95              0.593                  ok           False                  False
  MCHP           73.91               23            1.60              0.72         64.20                86.35         0.679          pass              0.229             24.8                           0.221                4.82              0.704                  ok           False                  False
    MU           68.75               32            2.05             11.57        801.41               127.80         0.662          pass              0.254             13.7                           0.233               16.47              2.011                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                           detail
2026-12-21T10:00:05.420634-05:00 early_entry_1000 early_entry_shadow                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T09:50:05.567289-05:00      manage_1000               exit {"asset_type": "option", "contract_symbol": "MU270129C00800000", "fill_price": 58.8825, "pnl": -3271.25, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "MU"}
2026-12-21T03:00:06.114976-05:00     data_refresh       data_refresh                                                                                                                                                        {'saved': 91, 'empty': 2}
2026-12-19T02:55:06.459049-05:00   share_ext_0255      market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:50:06.882605-05:00   share_ext_0250      market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:45:05.958116-05:00   share_ext_0245      market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:40:01.720956-05:00   share_ext_0240      market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:35:06.859276-05:00   share_ext_0235      market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:30:06.211118-05:00   share_ext_0230      market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:25:06.464340-05:00   share_ext_0225      market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261221100005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261221100005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261221100005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261221100005)

</details>
