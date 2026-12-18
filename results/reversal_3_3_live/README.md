# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-18 09:50:04 EST`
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

- Cash: `$73,151.15`
- Equity: `$73,151.15`
- Realized PnL: `$63,151.15`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-18)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
   ADI           94.59               37            0.78              1.99        362.01               102.70         0.746          pass              0.835             63.9                           0.692                3.16              0.270                  ok            True                   True
   TXN           90.62               32            0.79              1.61        290.19                85.43         0.700          pass              0.696             65.3                           0.637                2.26              0.088                  ok            True                   True
  MCHP           83.78               37            0.50              0.22         63.50                86.75         0.683          pass              0.573             74.6                           0.691                1.25              0.130                  ok            True                  False
  QCOM           82.86               35            0.72              0.85        167.65                76.04         0.634          pass              0.509             67.6                           0.727                2.98              0.214                  ok            True                  False
  DRAM           80.00               10            6.94              2.16         43.48               117.38         0.565          pass              0.066              3.3                           0.242               -2.15              0.260                  ok            True                  False
  CTAS           88.24               17            1.02              1.61        224.70                23.57         0.529          pass              0.328              3.1                           0.077                0.32             -0.012                  ok            True                  False
  SOXL           62.07               29            5.25              1.67         44.80               286.31         0.932          pass              0.325             35.0                           0.763               12.91              1.590                  ok           False                  False
  NVDA           66.67               30            1.50              1.45        137.15               134.01         0.802          pass              0.324             36.7                           0.295               -2.24             -0.269                  ok           False                  False
  MPWR           72.97               37            0.70              7.57       1536.73               117.65         0.754          pass              0.473             72.5                           0.758               14.14              1.259                  ok           False                  False
  KLAC           74.29               35            0.82              0.87        150.93                96.62         0.703          pass              0.413             58.7                           0.695                3.03              0.287                  ok           False                  False
  MRVL           77.50               40            0.68              0.84        176.33               110.35         0.699          pass              0.513             81.0                           0.883               15.52              1.510                  ok           False                  False
   STX           70.27               37            1.86              8.20        627.26               113.39         0.684          pass              0.352             34.4                           0.510               13.98              1.585                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                  detail
2026-12-18T09:20:06.696773-05:00     data_refresh            data_refresh                                                                                                                                                                                                                                               {'saved': 91, 'empty': 2}
2026-12-17T15:10:06.298420-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                         {"reason": "already_processed"}
2026-12-17T15:05:05.204367-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                         {"reason": "already_processed"}
2026-12-17T15:00:06.268677-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                         {"reason": "already_processed"}
2026-12-17T14:55:02.424550-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                         {"reason": "already_processed"}
2026-12-17T14:50:05.435654-05:00       entry_1500           entry_skipped                                                                                                                                                                                                                  {"reason": "no_trade_after_option_and_timing_filters"}
2026-12-17T14:50:05.435654-05:00       entry_1500 entry_candidate_skipped {"early_entry_score": 0.673, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 6.0, "option_spread_pct": 37.25, "option_volume": 2.0, "reason": "no_trade_low_option_liquidity", "ticker": "CMCSA", "timing_score": 0.526}
2026-12-17T14:50:05.435654-05:00       entry_1500 entry_candidate_skipped  {"early_entry_score": 0.691, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 3.0, "option_spread_pct": 16.42, "option_volume": 3.0, "reason": "no_trade_low_option_liquidity", "ticker": "SHOP", "timing_score": 0.527}
2026-12-17T14:50:05.435654-05:00       entry_1500          timing_overlay                                                                                                                                                            {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-17", "training_samples": 6093, "window": 5}
2026-12-17T12:00:04.431867-05:00 early_entry_1200      early_entry_shadow                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261218095004)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261218095004)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261218095004)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261218095004)

</details>
