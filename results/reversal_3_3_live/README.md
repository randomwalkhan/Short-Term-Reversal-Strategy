# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-08 10:35:05 EST`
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

- Cash: `$47,379.30`
- Equity: `$96,669.30`
- Realized PnL: `$84,654.30`
- Unrealized PnL: `$2,015.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  AMGN     option         option AMGN270115C00490000       2026-12-07                   1     31     47275.0                 49290.0        15.25           15.9      480.35        480.07          bid_ask_mid                       15.9                bid_ask_mid                    True          2015.0                   4.26         100.0               13              1.03         31.83           34.09                  30.47                1596.0           46.0               0.09                      ok
```

## Today's Closed Trades (2026-12-08)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
   KHC           90.00               10            0.74              0.13         25.62                30.64         0.620          pass              0.534             68.3                           0.707                3.18              0.091                                 ok            True                  False
   LIN          100.00               11            0.88              3.23        520.78                18.38         0.585          pass              0.521             18.7                           0.285                0.41              0.076                                 ok            True                  False
 GOOGL           80.00               30            0.55              1.12        287.27                46.04         0.559          pass              0.240             16.9                           0.171                1.52              0.399                                 ok            True                  False
  GOOG           80.00               30            0.63              1.26        283.44                43.43         0.543          pass              0.231             14.5                           0.152                1.03              0.341                                 ok            True                  False
  VRTX           93.33               30            0.98              3.74        544.45                39.36         0.531          pass              0.719             59.1                           0.636                0.40             -0.149                                 ok            True                  False
   CEG           85.19               27            2.01              3.42        241.77                66.55         0.504          pass              0.334             10.6                           0.204               -5.31              0.134                                 ok            True                  False
  SOXL           67.65               34            1.26              0.29         33.23               279.10         0.956          pass              0.407             50.6                           0.322              -23.77             -0.133                                 ok           False                  False
  NVDA           74.36               39            0.05              0.05        130.85               126.55         0.809          pass              0.545             90.3                           0.551              -20.62             -1.862 downtrend_blocked_slope_and_streak           False                  False
  DRAM           64.86               37            0.08              0.02         39.55               119.78         0.779          pass              0.498             79.9                           0.383               -0.10              1.205                                 ok           False                  False
  MPWR           76.92               39            0.24              2.24       1306.32               122.82         0.741          pass              0.501             78.0                           0.477               -2.23              0.847                                 ok           False                  False
    MU           66.67               33            1.47              6.99        675.13               124.07         0.724          pass              0.309             27.8                           0.240               -5.59              0.859                                 ok           False                  False
  MRVL           79.49               39            0.61              0.63        146.44               113.94         0.694          pass              0.362             33.2                           0.233                0.74              1.142                                 ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    detail
2026-12-08T10:35:05.750222-05:00 early_entry_1035 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-08T10:30:05.298606-05:00 early_entry_1030 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-08T10:25:05.659828-05:00 early_entry_1025 early_entry_shadow   {"contract_symbol": "VRTX270108C00540000", "current_drop_pct": 0.8, "early_entry_score": 0.799, "early_reclaim_pct": 66.7, "entry_ask": 20.8, "entry_bid": 18.2, "entry_mode": "early", "entry_option_price": 19.5, "hypothetical_budget": 23689.65, "hypothetical_contracts": 12, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 5.0, "option_spread_pct": 13.33, "option_volume": 6.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.801, "shadow_only": true, "success_rate": 94.29, "ticker": "VRTX", "timing_score": 0.512, "top_candidates": [{"current_drop_pct": 0.8, "early_entry_score": 0.799, "early_reclaim_pct": 66.7, "matched_signals": 35, "recovery_stability_score": 0.801, "success_rate": 94.29, "ticker": "VRTX", "timing_score": 0.512, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-08T10:20:06.346533-05:00 early_entry_1020 early_entry_shadow {"contract_symbol": "VRTX270108C00540000", "current_drop_pct": 0.83, "early_entry_score": 0.762, "early_reclaim_pct": 65.4, "entry_ask": 20.8, "entry_bid": 18.2, "entry_mode": "early", "entry_option_price": 19.5, "hypothetical_budget": 23689.65, "hypothetical_contracts": 12, "matched_signals": 32, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 5.0, "option_spread_pct": 13.33, "option_volume": 6.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.787, "shadow_only": true, "success_rate": 93.75, "ticker": "VRTX", "timing_score": 0.528, "top_candidates": [{"current_drop_pct": 0.83, "early_entry_score": 0.762, "early_reclaim_pct": 65.4, "matched_signals": 32, "recovery_stability_score": 0.787, "success_rate": 93.75, "ticker": "VRTX", "timing_score": 0.528, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-08T10:15:05.509040-05:00 early_entry_1015 early_entry_shadow      {"contract_symbol": "VRTX270115C00540000", "current_drop_pct": 0.71, "early_entry_score": 0.747, "early_reclaim_pct": 70.5, "entry_ask": 25.0, "entry_bid": 18.5, "entry_mode": "early", "entry_option_price": 21.75, "hypothetical_budget": 23689.65, "hypothetical_contracts": 10, "matched_signals": 36, "option_liquidity_status": "low_volume,wide_spread", "option_open_interest": 513.0, "option_spread_pct": 29.89, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.77, "shadow_only": true, "success_rate": 91.67, "ticker": "VRTX", "timing_score": 0.507, "top_candidates": [{"current_drop_pct": 0.71, "early_entry_score": 0.747, "early_reclaim_pct": 70.5, "matched_signals": 36, "recovery_stability_score": 0.77, "success_rate": 91.67, "ticker": "VRTX", "timing_score": 0.507, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-08T10:10:05.395222-05:00 early_entry_1010 early_entry_shadow    {"contract_symbol": "VRTX270115C00540000", "current_drop_pct": 0.86, "early_entry_score": 0.746, "early_reclaim_pct": 63.8, "entry_ask": 25.0, "entry_bid": 18.5, "entry_mode": "early", "entry_option_price": 21.75, "hypothetical_budget": 23689.65, "hypothetical_contracts": 10, "matched_signals": 31, "option_liquidity_status": "low_volume,wide_spread", "option_open_interest": 513.0, "option_spread_pct": 29.89, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.709, "shadow_only": true, "success_rate": 93.55, "ticker": "VRTX", "timing_score": 0.532, "top_candidates": [{"current_drop_pct": 0.86, "early_entry_score": 0.746, "early_reclaim_pct": 63.8, "matched_signals": 31, "recovery_stability_score": 0.709, "success_rate": 93.55, "ticker": "VRTX", "timing_score": 0.532, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-08T10:05:04.406408-05:00 early_entry_1005 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-08T10:00:06.360480-05:00 early_entry_1000 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-08T00:00:05.141627-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 {'saved': 91, 'empty': 2}
2026-12-07T15:10:05.146621-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           {"reason": "already_processed"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261208103505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261208103505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261208103505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261208103505)

</details>
