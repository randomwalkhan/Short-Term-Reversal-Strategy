# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-08 10:45:05 EST`
Last processed slot: `early_entry_1045`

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
- Equity: `$95,351.80`
- Realized PnL: `$84,654.30`
- Unrealized PnL: `$697.50`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  AMGN     option         option AMGN270115C00490000       2026-12-07                   1     31     47275.0                 47972.5        15.25          15.48      480.35        479.42          bid_ask_mid                      15.48                bid_ask_mid                    True           697.5                   1.48         100.0               13              1.03         31.83           33.83                  30.47                1596.0           46.0               0.09                      ok
```

## Today's Closed Trades (2026-12-08)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
  MCHP           86.21               29            1.02              0.43         60.37                78.44         0.647          pass              0.424             22.5                           0.289               -2.09              0.569                                 ok            True                  False
   LIN          100.00               10            0.98              3.57        520.63                18.38         0.586          pass              0.489             10.1                           0.240                0.32              0.071                                 ok            True                  False
  NXPI           92.11               38            0.77              1.39        257.67                71.71         0.570          pass              0.604             12.4                           0.132                0.10              0.801                                 ok            True                  False
  VRTX           93.10               29            1.15              4.40        544.16                39.36         0.527          pass              0.684             51.8                           0.502                0.23             -0.157                                 ok            True                  False
  FAST           92.00               25            0.77              0.29         52.92                27.30         0.510          pass              0.471              0.0                           0.227                1.09              0.188                                 ok            True                  False
   HON           92.59               27            0.79              1.27        229.70                30.67         0.505          pass              0.500              0.0                           0.305                2.91              0.409                                 ok            True                  False
  SOXL           64.52               31            2.76              0.64         33.08               279.10         0.938          pass              0.304             23.3                           0.258              -24.93             -0.202                                 ok           False                  False
  NVDA           72.97               37            0.21              0.19        130.79               126.55         0.810          pass              0.454             64.5                           0.421              -20.75             -1.869 downtrend_blocked_slope_and_streak           False                  False
  DRAM           66.67               33            0.91              0.25         39.45               119.78         0.758          pass              0.259             10.0                           0.126               -0.94              1.167                                 ok           False                  False
  MPWR           72.73               33            0.61              5.61       1304.88               122.82         0.748          pass              0.363             44.9                           0.286               -2.60              0.830                                 ok           False                  False
    MU           66.67               30            2.27             10.75        673.51               124.07         0.697          pass              0.225              7.2                           0.133               -6.35              0.822                                 ok           False                  False
  MRVL           78.38               37            1.09              1.12        146.23               113.94         0.674          pass              0.320             24.2                           0.236                0.26              1.120                                 ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    detail
2026-12-08T10:45:05.199492-05:00 early_entry_1045 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-08T10:40:06.542984-05:00 early_entry_1040 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-08T10:35:05.750222-05:00 early_entry_1035 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-08T10:30:05.298606-05:00 early_entry_1030 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-08T10:25:05.659828-05:00 early_entry_1025 early_entry_shadow   {"contract_symbol": "VRTX270108C00540000", "current_drop_pct": 0.8, "early_entry_score": 0.799, "early_reclaim_pct": 66.7, "entry_ask": 20.8, "entry_bid": 18.2, "entry_mode": "early", "entry_option_price": 19.5, "hypothetical_budget": 23689.65, "hypothetical_contracts": 12, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 5.0, "option_spread_pct": 13.33, "option_volume": 6.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.801, "shadow_only": true, "success_rate": 94.29, "ticker": "VRTX", "timing_score": 0.512, "top_candidates": [{"current_drop_pct": 0.8, "early_entry_score": 0.799, "early_reclaim_pct": 66.7, "matched_signals": 35, "recovery_stability_score": 0.801, "success_rate": 94.29, "ticker": "VRTX", "timing_score": 0.512, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-08T10:20:06.346533-05:00 early_entry_1020 early_entry_shadow {"contract_symbol": "VRTX270108C00540000", "current_drop_pct": 0.83, "early_entry_score": 0.762, "early_reclaim_pct": 65.4, "entry_ask": 20.8, "entry_bid": 18.2, "entry_mode": "early", "entry_option_price": 19.5, "hypothetical_budget": 23689.65, "hypothetical_contracts": 12, "matched_signals": 32, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 5.0, "option_spread_pct": 13.33, "option_volume": 6.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.787, "shadow_only": true, "success_rate": 93.75, "ticker": "VRTX", "timing_score": 0.528, "top_candidates": [{"current_drop_pct": 0.83, "early_entry_score": 0.762, "early_reclaim_pct": 65.4, "matched_signals": 32, "recovery_stability_score": 0.787, "success_rate": 93.75, "ticker": "VRTX", "timing_score": 0.528, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-08T10:15:05.509040-05:00 early_entry_1015 early_entry_shadow      {"contract_symbol": "VRTX270115C00540000", "current_drop_pct": 0.71, "early_entry_score": 0.747, "early_reclaim_pct": 70.5, "entry_ask": 25.0, "entry_bid": 18.5, "entry_mode": "early", "entry_option_price": 21.75, "hypothetical_budget": 23689.65, "hypothetical_contracts": 10, "matched_signals": 36, "option_liquidity_status": "low_volume,wide_spread", "option_open_interest": 513.0, "option_spread_pct": 29.89, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.77, "shadow_only": true, "success_rate": 91.67, "ticker": "VRTX", "timing_score": 0.507, "top_candidates": [{"current_drop_pct": 0.71, "early_entry_score": 0.747, "early_reclaim_pct": 70.5, "matched_signals": 36, "recovery_stability_score": 0.77, "success_rate": 91.67, "ticker": "VRTX", "timing_score": 0.507, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-08T10:10:05.395222-05:00 early_entry_1010 early_entry_shadow    {"contract_symbol": "VRTX270115C00540000", "current_drop_pct": 0.86, "early_entry_score": 0.746, "early_reclaim_pct": 63.8, "entry_ask": 25.0, "entry_bid": 18.5, "entry_mode": "early", "entry_option_price": 21.75, "hypothetical_budget": 23689.65, "hypothetical_contracts": 10, "matched_signals": 31, "option_liquidity_status": "low_volume,wide_spread", "option_open_interest": 513.0, "option_spread_pct": 29.89, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.709, "shadow_only": true, "success_rate": 93.55, "ticker": "VRTX", "timing_score": 0.532, "top_candidates": [{"current_drop_pct": 0.86, "early_entry_score": 0.746, "early_reclaim_pct": 63.8, "matched_signals": 31, "recovery_stability_score": 0.709, "success_rate": 93.55, "ticker": "VRTX", "timing_score": 0.532, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-08T10:05:04.406408-05:00 early_entry_1005 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-08T10:00:06.360480-05:00 early_entry_1000 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261208104505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261208104505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261208104505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261208104505)

</details>
