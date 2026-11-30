# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-11-30 10:15:04 EST`
Last processed slot: `early_entry_1015`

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
  IDXX           95.65               23            1.32              6.64        716.39                78.75         0.707          pass              0.573              5.2                           0.122                0.78              0.237                  ok            True                  False
  AMGN           86.67               15            1.04              3.44        472.61                33.46         0.584          pass              0.344             24.7                           0.219                1.33              0.410                  ok            True                  False
   MAR          100.00               20            0.64              1.90        420.20                25.65         0.572          pass              0.675             50.5                           0.332               -0.98             -0.155                  ok            True                  False
  ROST           88.89               27            0.95              1.49        223.57                44.03         0.564          pass              0.494             29.0                           0.326               -4.14             -0.161                  ok            True                  False
   PEP           80.00               10            1.69              1.71        143.87                27.17         0.559          pass              0.081              8.3                           0.142               -2.26             -0.095                  ok            True                  False
   HON           91.30               23            1.01              1.62        227.79                37.97         0.554          pass              0.444              0.0                           0.157                1.67              0.356                  ok            True                  False
  MDLZ          100.00               17            1.18              0.56         67.53                23.81         0.540          pass              0.592             30.4                           0.477               -0.84              0.037                  ok            True                  False
  AAPL           96.43               28            0.58              1.46        357.91                28.22         0.537          pass              0.589              5.0                           0.085                0.05              0.097                  ok            True                  False
  PYPL           93.10               29            1.15              0.48         58.94                38.22         0.517          pass              0.624             32.0                           0.347               -1.38             -0.132                  ok            True                  False
  PCAR           80.00               20            1.44              1.11        109.50                30.33         0.514          pass              0.156             12.6                           0.141                1.62              0.346                  ok            True                  False
  REGN           83.87               31            0.87              6.05        989.55                56.74         0.509          pass              0.362             22.6                           0.198                3.04              0.458                  ok            True                  False
   EXC           83.33               18            1.08              0.35         46.51                15.86         0.506          pass              0.229             12.2                           0.206               -0.21              0.065                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                       detail
2026-11-30T10:15:04.699062-05:00 early_entry_1015 early_entry_shadow                                        {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-11-30T10:10:04.553958-05:00 early_entry_1010 early_entry_shadow                                        {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-11-30T10:05:06.635246-05:00 early_entry_1005 early_entry_shadow                                        {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-11-30T10:00:04.632985-05:00 early_entry_1000 early_entry_shadow                                        {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-11-30T09:20:05.805510-05:00     data_refresh       data_refresh                                                                                    {'saved': 91, 'empty': 2}
2026-11-27T15:10:05.760522-05:00       entry_1500       slot_skipped                                                                              {"reason": "already_processed"}
2026-11-27T15:05:06.271487-05:00       entry_1500       slot_skipped                                                                              {"reason": "already_processed"}
2026-11-27T15:00:04.764303-05:00       entry_1500       slot_skipped                                                                              {"reason": "already_processed"}
2026-11-27T14:55:06.245500-05:00       entry_1500       slot_skipped                                                                              {"reason": "already_processed"}
2026-11-27T14:50:03.601572-05:00       entry_1500     timing_overlay {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-11-27", "training_samples": 6212, "window": 5}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261130101504)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261130101504)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261130101504)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261130101504)

</details>
