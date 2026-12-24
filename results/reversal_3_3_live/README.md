# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-24 09:40:07 EST`
Last processed slot: `manage_0930`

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
- Equity: `$69,528.90`
- Realized PnL: `$56,648.90`
- Unrealized PnL: `$2,880.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  QCOM     option         option QCOM270219C00150000       2026-12-22                   2     16     32640.0                 35520.0         20.4           22.2      162.15        164.85     last_price_stale                        NaN                unavailable                   False          2880.0                   8.82         80.77               26              1.82          53.8             0.0                  70.59                1040.0           21.0               0.04                      ok
```

## Today's Closed Trades (2026-12-24)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score     timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day      trend_health_status  call_candidate  early_entry_candidate
  LRCX           73.17               41            0.00              0.00        181.28                81.58         0.641              pass              0.564            100.0                           0.628               -5.45              0.194                       ok           False                  False
  NXPI           92.86               42            0.24              0.46        269.54                70.32         0.621              pass              0.768             54.2                           0.366                2.68              0.820                       ok           False                  False
  AMAT           66.67               39            0.18              0.38        301.96                78.13         0.619              pass              0.510             85.1                           0.614               -7.49             -0.043                       ok           False                  False
  AVGO           79.41               34            0.33              0.92        399.25                60.92         0.617              pass              0.336             38.2                           0.380               26.14              2.404                       ok           False                  False
  INTC           67.44               43            0.21              0.08         57.96                81.10         0.608              pass              0.522             87.1                           0.654                0.57              0.742                       ok           False                  False
  MRVL           77.50               40            0.85              0.98        164.16                87.20         0.600              pass              0.415             51.8                           0.497                6.04              1.481                       ok           False                  False
  ASML           74.36               39            0.24              2.32       1364.02                51.34         0.544              pass              0.438             63.3                           0.544                4.01              0.931                       ok           False                  False
  AAPL             NaN                0            0.00              0.00        343.14                21.49           NaN no_signal_history                NaN              NaN                           0.324               -2.59             -0.050 downtrend_blocked_streak           False                  False
  ABNB             NaN                0            0.00              0.00        185.12                31.10           NaN no_signal_history                NaN              NaN                           0.380               -2.35             -0.162                       ok           False                  False
  ADBE             NaN                0            0.00              0.00        209.68                36.80           NaN no_signal_history                NaN              NaN                           0.665                0.76              0.004                       ok           False                  False
   ADI             NaN                0            0.00              0.00        364.23                93.30           NaN no_signal_history                NaN              NaN                           0.851                5.42              1.042                       ok           False                  False
   ADP             NaN                0            0.00              0.00        315.17                23.20           NaN no_signal_history                NaN              NaN                           0.598               -1.49             -0.064                       ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        detail
2026-12-23T15:10:05.658869-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "already_processed"}
2026-12-23T15:05:05.091543-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "already_processed"}
2026-12-23T15:00:05.647730-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "already_processed"}
2026-12-23T14:55:04.774136-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "already_processed"}
2026-12-23T14:50:06.561370-05:00       entry_1500           entry_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        {"reason": "no_trade_after_option_and_timing_filters"}
2026-12-23T14:50:06.561370-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      {"early_entry_score": 0.532, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 15.0, "option_spread_pct": 20.69, "option_volume": 10.0, "reason": "no_trade_low_option_liquidity", "ticker": "ABNB", "timing_score": 0.504}
2026-12-23T14:50:06.561370-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       {"early_entry_score": 0.512, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 1.0, "option_spread_pct": 24.94, "option_volume": 12.0, "reason": "no_trade_low_option_liquidity", "ticker": "SNPS", "timing_score": 0.583}
2026-12-23T14:50:06.561370-05:00       entry_1500          timing_overlay                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-23", "training_samples": 6081, "window": 5}
2026-12-23T12:00:05.937067-05:00 early_entry_1200      early_entry_shadow {"contract_symbol": "TXN270219C00285000", "current_drop_pct": 0.52, "early_entry_score": 0.74, "early_reclaim_pct": 63.5, "entry_ask": 24.0, "entry_bid": 22.0, "entry_mode": "early", "entry_option_price": 23.0, "hypothetical_budget": 17004.45, "hypothetical_contracts": 7, "matched_signals": 36, "option_liquidity_status": "ok", "option_open_interest": 270.0, "option_spread_pct": 8.7, "option_volume": 28.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.618, "shadow_only": true, "success_rate": 91.67, "ticker": "TXN", "timing_score": 0.65, "top_candidates": [{"current_drop_pct": 0.52, "early_entry_score": 0.74, "early_reclaim_pct": 63.5, "matched_signals": 36, "recovery_stability_score": 0.618, "success_rate": 91.67, "ticker": "TXN", "timing_score": 0.65, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-23T11:55:05.857050-05:00 early_entry_1155      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261224094007)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261224094007)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261224094007)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261224094007)

</details>
