# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-04 15:05:03 EST`
Last processed slot: `entry_1500`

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

- Cash: `$50,104.30`
- Equity: `$98,854.30`
- Realized PnL: `$89,604.30`
- Unrealized PnL: `$-750.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  QCOM     option         option QCOM270115C00170000       2026-12-04                   0     50     49500.0                 48750.0          9.9           9.75      165.36        164.39          bid_ask_mid                       9.75                bid_ask_mid                    True          -750.0                  -1.52         84.21               19              2.17         52.67           54.03                  73.82                4664.0          106.0               0.02                      ok
```

## Today's Closed Trades (2026-12-04)

```text
ticker asset_type execution_mode          instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct                  exit_reason
  AMGN     option         option AMGN270115C00480000     23          2026-12-03         2026-12-04        19.25      23.625 10062.5   22.727273 take_profit_day1_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  CRWD           81.48               27            1.87              3.55        270.10                87.35         0.584          pass              0.361             49.9                           0.387                9.48              1.682                  ok            True                  False
  ABNB           90.32               31            0.93              1.19        181.67                54.05         0.580          pass              0.606             44.3                           0.323                4.45              0.744                  ok            True                  False
   AEP           92.86               14            0.58              0.53        130.07                17.24         0.569          pass              0.455              9.5                           0.264                3.66              0.381                  ok            True                  False
   HON           93.75               16            1.55              2.57        236.22                36.92         0.542          pass              0.464              1.1                           0.053                7.26              0.972                  ok            True                  False
  AMZN           83.33               18            1.87              3.39        257.33                40.37         0.526          pass              0.270             25.0                           0.197               -1.33              0.309                  ok            True                  False
  ODFL           92.31               13            1.88              2.44        184.38                37.34         0.517          pass              0.423              7.6                           0.210                4.83              0.923                  ok            True                  False
   APP           85.71               14            3.56             10.00        396.54               117.82         0.502          pass              0.342             37.4                           0.599                1.99              1.212                  ok            True                  False
   ADI           75.00               12            3.16              8.08        362.43               108.26         0.703          pass              0.182             32.7                           0.277               -6.12              0.063                  ok           False                  False
    MU           58.33               24            3.85             20.51        752.31               140.27         0.633          pass              0.298             47.2                           0.465                5.99              1.606                  ok           False                  False
    ZS           76.92               26            2.09              4.44        300.85                96.13         0.617          pass              0.300             44.0                           0.434               44.09              3.963                  ok           False                  False
   TXN           85.71                7            3.98              8.22        291.11                88.12         0.612          pass              0.253             13.1                           0.170               -1.00              0.584                  ok           False                  False
  DRAM           57.14               21            4.98              1.55         43.90               138.07         0.585          pass              0.241             36.4                           0.420               10.20              2.124                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                                                                                                                                                                              detail
2026-12-04T15:05:03.200501-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-04T15:00:06.261216-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-04T14:55:06.069193-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-04T14:50:05.000683-05:00       entry_1500                   entry {"allocated_cash": 49500.0, "asset_type": "option", "contract_symbol": "QCOM270115C00170000", "contracts": 50, "early_entry_score": 0.39, "entry_mode": "regular", "entry_option_price": 9.9, "execution_mode": "option", "matched_signals": 19, "option_liquidity_status": "ok", "option_open_interest": 4664.0, "option_spread_pct": 2.02, "option_volume": 106.0, "success_rate": 84.21, "ticker": "QCOM", "timing_score": 0.58}
2026-12-04T14:50:05.000683-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                                          {"early_entry_score": 0.157, "option_liquidity_status": "low_volume", "option_open_interest": 266.0, "option_spread_pct": 10.67, "option_volume": 12.0, "reason": "no_trade_low_option_liquidity", "ticker": "TXN", "timing_score": 0.636}
2026-12-04T14:50:05.000683-05:00       entry_1500          timing_overlay                                                                                                                                                                                                                                                                                                                        {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-04", "training_samples": 6187, "window": 5}
2026-12-04T12:00:06.182518-05:00 early_entry_1200      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T11:55:06.970204-05:00 early_entry_1155      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T11:50:04.123928-05:00 early_entry_1150      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T11:45:06.089632-05:00 early_entry_1145      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261204150503)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261204150503)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261204150503)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261204150503)

</details>
