# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-24 14:50:05 EST`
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

- Cash: `$34,008.90`
- Equity: `$69,168.90`
- Realized PnL: `$56,648.90`
- Unrealized PnL: `$2,520.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  QCOM     option         option QCOM270219C00150000       2026-12-22                   2     16     32640.0                 35160.0         20.4          21.98      162.15         164.5          bid_ask_mid                      21.98                bid_ask_mid                    True          2520.0                   7.72         80.77               26              1.82          53.8           53.02                  70.59                1040.0           21.0               0.04                      ok
```

## Today's Closed Trades (2026-12-24)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  NXPI           88.89               27            1.32              2.49        268.67                70.32         0.628          pass              0.499             28.6                           0.188                1.57              0.770                  ok            True                  False
   ADI           92.59               27            1.41              3.57        361.09                93.30         0.608          pass              0.544             11.3                           0.085                3.48              0.958                  ok            True                  False
   CEG           84.62               39            0.69              1.35        281.08                53.86         0.552          pass              0.454             27.4                           0.272               15.44              2.262                  ok            True                  False
  SOXL           63.33               30            4.17              1.17         39.55               226.38         0.827          pass              0.242              8.7                           0.147                6.46              2.757                  ok           False                  False
  MPWR           71.43               35            1.18             11.98       1444.48               100.04         0.644          pass              0.374             47.5                           0.340                5.50              1.320                  ok           False                  False
  AVGO           75.86               29            0.74              2.06        398.77                60.92         0.616          pass              0.245             18.8                           0.287               25.63              2.385                  ok           False                  False
   STX           71.43               42            1.05              4.45        604.20                93.80         0.613          pass              0.326             21.5                           0.260               11.49              2.022                  ok           False                  False
  DRAM           65.62               32            1.68              0.48         40.68                89.97         0.607          pass              0.233              8.4                           0.353               -4.46              0.180                  ok           False                  False
  NVDA           65.85               41            0.12              0.12        140.76                70.94         0.601          pass              0.509             83.0                           0.353                5.89              1.171                  ok           False                  False
   TXN           92.50               40            0.20              0.41        293.53                73.33         0.590          pass              0.811             72.9                           0.439                3.02              0.949                  ok           False                  False
   WDC           78.95               38            1.40              3.56        361.10                88.25         0.588          pass              0.259              4.5                           0.130               13.46              2.172                  ok           False                  False
    MU           68.57               35            1.72              9.28        767.05                98.83         0.584          pass              0.273             15.9                           0.257                2.53              0.817                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                     detail
2026-12-24T14:50:05.066915-05:00       entry_1500           entry_skipped                                                                                                                                                                                                     {"reason": "no_trade_after_option_and_timing_filters"}
2026-12-24T14:50:05.066915-05:00       entry_1500 entry_candidate_skipped                  {"early_entry_score": 0.454, "option_liquidity_status": "low_volume", "option_open_interest": 467.0, "option_spread_pct": 6.86, "option_volume": 13.0, "reason": "no_trade_low_option_liquidity", "ticker": "CEG", "timing_score": 0.552}
2026-12-24T14:50:05.066915-05:00       entry_1500 entry_candidate_skipped  {"early_entry_score": 0.544, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 1.0, "option_spread_pct": 11.27, "option_volume": 9.0, "reason": "no_trade_low_option_liquidity", "ticker": "ADI", "timing_score": 0.608}
2026-12-24T14:50:05.066915-05:00       entry_1500 entry_candidate_skipped {"early_entry_score": 0.499, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 7.0, "option_spread_pct": 12.44, "option_volume": 4.0, "reason": "no_trade_low_option_liquidity", "ticker": "NXPI", "timing_score": 0.628}
2026-12-24T14:50:05.066915-05:00       entry_1500          timing_overlay                                                                                                                                               {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-24", "training_samples": 6081, "window": 5}
2026-12-24T12:00:04.975150-05:00 early_entry_1200      early_entry_shadow                                                                                                                                                                                      {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-24T11:55:05.939602-05:00 early_entry_1155      early_entry_shadow                                                                                                                                                                                      {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-24T11:50:05.052117-05:00 early_entry_1150      early_entry_shadow                                                                                                                                                                                      {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-24T11:45:06.773078-05:00 early_entry_1145      early_entry_shadow                                                                                                                                                                                      {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-24T11:40:04.822360-05:00 early_entry_1140      early_entry_shadow                                                                                                                                                                                      {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261224145005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261224145005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261224145005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261224145005)

</details>
