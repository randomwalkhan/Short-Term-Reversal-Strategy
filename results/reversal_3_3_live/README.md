# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-07 15:05:05 EST`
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

- Cash: `$47,379.30`
- Equity: `$96,281.80`
- Realized PnL: `$84,654.30`
- Unrealized PnL: `$1,627.50`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  AMGN     option         option AMGN270115C00490000       2026-12-07                   0     31     47275.0                 48902.5        15.25          15.78      480.35        480.11          bid_ask_mid                      15.78                bid_ask_mid                    True          1627.5                   3.44         100.0               13              1.03         31.83           32.87                  30.47                1596.0           46.0               0.09                      ok
```

## Today's Closed Trades (2026-12-07)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
   TXN           80.00               10            3.21              6.34        279.47                79.57         0.652          pass              0.092              9.0                           0.195                3.56              0.540                  ok            True                  False
  AMGN          100.00               13            1.04              3.54        483.83                30.47         0.604          pass              0.614             44.5                           0.539               10.25              0.783                  ok            True                  False
   KDP           81.82               22            0.92              0.23         35.06                38.34         0.557          pass              0.260             25.3                           0.253               -0.01             -0.144                  ok            True                  False
  NXPI           84.62               13            3.29              6.18        265.95                70.15         0.550          pass              0.259             20.4                           0.365               10.47              1.327                  ok            True                  False
  CDNS           82.14               28            1.38              2.83        291.41                55.19         0.541          pass              0.360             42.8                           0.411                2.49              0.156                  ok            True                  False
   CSX          100.00               21            0.83              0.30         52.23                25.33         0.533          pass              0.589             20.9                           0.366                6.04              0.669                  ok            True                  False
  PANW           86.36               22            2.97              9.71        462.45                75.37         0.528          pass              0.406             34.4                           0.391               31.87              3.306                  ok            True                  False
   HON           90.91               22            1.16              1.89        231.93                30.83         0.520          pass              0.467             14.8                           0.148                8.18              0.787                  ok            True                  False
  PCAR           81.25               16            1.73              1.38        113.10                31.86         0.513          pass              0.170             15.1                           0.255                9.32              0.901                  ok            True                  False
  CTAS           94.12               17            1.01              1.56        221.71                17.98         0.508          pass              0.525             16.9                           0.292                0.06             -0.159                  ok            True                  False
  MPWR           66.67               24            2.41             22.62       1330.04               123.35         0.736          pass              0.295             42.7                           0.435               14.48              1.544                  ok           False                  False
   ADI           75.00               12            3.04              7.42        345.81               100.98         0.727          pass              0.110              8.1                           0.163               -2.18              0.198                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                                                                                                                                                                                 detail
2026-12-07T15:05:05.051293-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                        {"reason": "already_processed"}
2026-12-07T15:00:05.732971-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                        {"reason": "already_processed"}
2026-12-07T14:55:05.564660-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                        {"reason": "already_processed"}
2026-12-07T14:50:04.261173-05:00       entry_1500                   entry {"allocated_cash": 47275.0, "asset_type": "option", "contract_symbol": "AMGN270115C00490000", "contracts": 31, "early_entry_score": 0.616, "entry_mode": "regular", "entry_option_price": 15.25, "execution_mode": "option", "matched_signals": 13, "option_liquidity_status": "ok", "option_open_interest": 1596.0, "option_spread_pct": 9.18, "option_volume": 46.0, "success_rate": 100.0, "ticker": "AMGN", "timing_score": 0.604}
2026-12-07T14:50:04.261173-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                                              {"early_entry_score": 0.108, "option_liquidity_status": "low_volume", "option_open_interest": 306.0, "option_spread_pct": 10.71, "option_volume": 5.0, "reason": "no_trade_low_option_liquidity", "ticker": "TXN", "timing_score": 0.661}
2026-12-07T14:50:04.261173-05:00       entry_1500          timing_overlay                                                                                                                                                                                                                                                                                                                           {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-07", "training_samples": 6154, "window": 5}
2026-12-07T12:00:06.030210-05:00 early_entry_1200      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T11:55:03.914709-05:00 early_entry_1155      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T11:50:05.876578-05:00 early_entry_1150      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T11:45:06.129783-05:00 early_entry_1145      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261207150505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261207150505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261207150505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261207150505)

</details>
