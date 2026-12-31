# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-31 11:15:05 EST`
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

- Cash: `$35,520.90`
- Equity: `$69,270.90`
- Realized PnL: `$60,770.90`
- Unrealized PnL: `$-1,500.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode           instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
 CMCSA     option         option CMCSA270219C00027000       2026-12-30                   1    250     35250.0                 33750.0         1.41           1.35       27.34         27.11          bid_ask_mid                       1.35                bid_ask_mid                    True         -1500.0                  -4.26         94.12               34              0.62         30.96           34.57                  40.28                 630.0          257.0               0.04                      ok
```

## Today's Closed Trades (2026-12-31)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  DXCM           87.10               31            1.07              0.62         81.75                68.51         0.650          pass              0.437             14.1                           0.187                4.19              0.448                  ok            True                  False
  MCHP           80.65               31            1.13              0.52         65.68                65.12         0.582          pass              0.249             11.3                           0.162                9.87              0.776                  ok            True                  False
  NXPI           90.00               30            1.28              2.39        265.27                61.18         0.580          pass              0.465              2.3                           0.088                4.04              0.054                  ok            True                  False
   APP           92.31               26            1.81              6.28        492.45                59.28         0.568          pass              0.594             34.3                           0.519                8.47              0.754                  ok            True                  False
   TXN           90.00               30            1.24              2.48        286.02                52.57         0.543          pass              0.474              6.4                           0.204                3.76              0.029                  ok            True                  False
   ADP           88.89               18            0.87              1.95        320.67                18.84         0.543          pass              0.345              0.0                           0.214                4.54              0.546                  ok            True                  False
   LIN           86.67               15            0.80              2.84        505.05                17.08         0.542          pass              0.299             11.2                           0.221                2.93              0.375                  ok            True                  False
  CTAS           93.75               16            1.20              1.92        228.13                22.72         0.539          pass              0.461              0.0                           0.150                3.96              0.389                  ok            True                  False
  ORLY           86.67               15            1.33              0.84         89.42                25.25         0.538          pass              0.291              8.8                           0.199                3.09              0.488                  ok            True                  False
  CHTR          100.00               34            1.33              1.67        178.48                58.31         0.536          pass              0.780             55.5                           0.801                2.59              0.378                  ok            True                  False
  TTWO           89.19               37            0.57              0.82        205.43                49.69         0.536          pass              0.522             14.6                           0.195                1.50              0.055                  ok            True                  False
 CMCSA           93.55               31            0.97              0.19         27.29                40.10         0.533          pass              0.606             17.2                           0.318                5.92              0.705                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-31T11:15:05.482387-05:00 early_entry_1115 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:10:05.449814-05:00 early_entry_1110 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:05:05.927085-05:00 early_entry_1105 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:00:04.344702-05:00 early_entry_1100 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T10:55:06.376884-05:00 early_entry_1055 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T10:50:06.260272-05:00 early_entry_1050 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T10:45:03.340469-05:00 early_entry_1045 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T10:40:05.374600-05:00 early_entry_1040 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T10:35:06.741631-05:00 early_entry_1035 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T10:30:05.897354-05:00 early_entry_1030 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261231111505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261231111505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261231111505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261231111505)

</details>
