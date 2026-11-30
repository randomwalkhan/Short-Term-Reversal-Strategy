# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-11-30 10:25:06 EST`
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

- Cash: `$103,969.80`
- Equity: `$103,969.80`
- Realized PnL: `$93,969.80`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-11-30)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  IDXX           95.45               22            1.37              6.89        716.28                78.75         0.710          pass              0.565              4.6                           0.076                0.73              0.235                  ok            True                  False
   AEP           92.31               13            0.55              0.49        127.46                16.00         0.586          pass              0.407              0.0                           0.205               -1.71             -0.063                  ok            True                  False
   MAR          100.00               16            0.88              2.59        419.90                25.65         0.583          pass              0.596             32.4                           0.210               -1.21             -0.165                  ok            True                  False
  AMGN           88.24               17            0.91              3.03        472.78                33.46         0.581          pass              0.425             33.6                           0.377                1.46              0.416                  ok            True                  False
  ROST           86.96               23            1.23              1.93        223.38                44.03         0.569          pass              0.354              8.2                           0.165               -4.41             -0.174                  ok            True                  False
   HON           90.48               21            1.08              1.72        227.74                37.97         0.562          pass              0.409              0.0                           0.157                1.60              0.353                  ok            True                  False
  AAPL          100.00               23            0.83              2.09        357.65                28.22         0.555          pass              0.548              1.9                           0.051               -0.20              0.086                  ok            True                  False
  MDLZ          100.00               14            1.40              0.67         67.48                23.81         0.545          pass              0.533             17.4                           0.344               -1.07              0.026                  ok            True                  False
  PCAR           82.35               17            1.57              1.21        109.45                30.33         0.528          pass              0.175              4.4                           0.159                1.48              0.340                  ok            True                  False
   ROP           80.00               20            1.21              4.09        482.70                31.22         0.522          pass              0.211             30.7                           0.355               -0.29              0.068                  ok            True                  False
  GEHC           80.77               26            1.15              0.68         84.33                33.91         0.517          pass              0.267             29.5                           0.377                0.76              0.124                  ok            True                  False
  REGN           80.77               26            1.20              8.35        988.56                56.74         0.516          pass              0.179              0.0                           0.210                2.69              0.443                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-11-30T10:25:06.617498-05:00 early_entry_1025 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-11-30T10:20:05.965020-05:00 early_entry_1020 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-11-30T10:15:04.699062-05:00 early_entry_1015 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-11-30T10:10:04.553958-05:00 early_entry_1010 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-11-30T10:05:06.635246-05:00 early_entry_1005 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-11-30T10:00:04.632985-05:00 early_entry_1000 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-11-30T09:20:05.805510-05:00     data_refresh       data_refresh                                             {'saved': 91, 'empty': 2}
2026-11-27T15:10:05.760522-05:00       entry_1500       slot_skipped                                       {"reason": "already_processed"}
2026-11-27T15:05:06.271487-05:00       entry_1500       slot_skipped                                       {"reason": "already_processed"}
2026-11-27T15:00:04.764303-05:00       entry_1500       slot_skipped                                       {"reason": "already_processed"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261130102506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261130102506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261130102506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261130102506)

</details>
