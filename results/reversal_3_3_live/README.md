# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-04 15:00:06 EST`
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
  QCOM     option         option QCOM270115C00170000       2026-12-04                   0     50     49500.0                 48750.0          9.9           9.75      165.36        165.03          bid_ask_mid                       9.75                bid_ask_mid                    True          -750.0                  -1.52         84.21               19              2.17         52.67           52.75                  73.82                4664.0          106.0               0.02                      ok
```

## Today's Closed Trades (2026-12-04)

```text
ticker asset_type execution_mode          instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct                  exit_reason
  AMGN     option         option AMGN270115C00480000     23          2026-12-03         2026-12-04        19.25      23.625 10062.5   22.727273 take_profit_day1_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score   timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
    ZS           81.82               22            2.34              4.95        300.63                96.13         0.633            pass              0.304             37.5                           0.351               43.74              3.952                  ok            True                  False
  QCOM           82.35               17            2.37              2.80        167.83                73.82         0.579            pass              0.315             49.1                           0.366                2.43              0.658                  ok            True                  False
  CRWD           80.00               25            2.14              4.07        269.87                87.35         0.579            pass              0.285             42.5                           0.298                9.18              1.669                  ok            True                  False
  ABNB           90.91               33            0.75              0.96        181.77                54.05         0.578            pass              0.667             55.0                           0.373                4.64              0.752                  ok            True                  False
   AEP           93.33               15            0.52              0.48        130.10                17.24         0.567            pass              0.494             16.0                           0.235                3.72              0.384                  ok            True                  False
   HON           93.75               16            1.47              2.45        236.27                36.92         0.547            pass              0.461              0.0                           0.176                7.34              0.976                  ok            True                  False
  CHTR           81.40               43            0.56              0.60        150.71                68.09         0.519            pass              0.529             80.1                           0.761               12.72              1.759                  ok            True                  False
  ODFL           93.75               16            1.71              2.22        184.48                37.34         0.510            pass              0.497             13.3                           0.265                5.02              0.931                  ok            True                  False
   APP           90.48               21            2.83              7.94        397.43               117.82         0.505            pass              0.554             50.3                           0.774                2.76              1.246                  ok            True                  False
   BKR           80.77               26            1.12              0.39         49.24                43.55         0.505            pass              0.324             48.8                           0.520                4.68              0.912                  ok            True                  False
  PYPL           96.67               30            0.93              0.38         57.73                35.14         0.500 below_threshold              0.613             10.0                           0.196                1.74              0.697                  ok            True                  False
   ADI           76.92               13            2.64              6.77        362.99               108.26         0.726            pass              0.223             43.6                           0.464               -5.62              0.087                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                                                                                                                                                                              detail
2026-12-04T15:00:06.261216-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-04T14:55:06.069193-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-04T14:50:05.000683-05:00       entry_1500                   entry {"allocated_cash": 49500.0, "asset_type": "option", "contract_symbol": "QCOM270115C00170000", "contracts": 50, "early_entry_score": 0.39, "entry_mode": "regular", "entry_option_price": 9.9, "execution_mode": "option", "matched_signals": 19, "option_liquidity_status": "ok", "option_open_interest": 4664.0, "option_spread_pct": 2.02, "option_volume": 106.0, "success_rate": 84.21, "ticker": "QCOM", "timing_score": 0.58}
2026-12-04T14:50:05.000683-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                                          {"early_entry_score": 0.157, "option_liquidity_status": "low_volume", "option_open_interest": 266.0, "option_spread_pct": 10.67, "option_volume": 12.0, "reason": "no_trade_low_option_liquidity", "ticker": "TXN", "timing_score": 0.636}
2026-12-04T14:50:05.000683-05:00       entry_1500          timing_overlay                                                                                                                                                                                                                                                                                                                        {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-04", "training_samples": 6187, "window": 5}
2026-12-04T12:00:06.182518-05:00 early_entry_1200      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T11:55:06.970204-05:00 early_entry_1155      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T11:50:04.123928-05:00 early_entry_1150      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T11:45:06.089632-05:00 early_entry_1145      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T11:40:05.874547-05:00 early_entry_1140      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261204150006)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261204150006)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261204150006)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261204150006)

</details>
