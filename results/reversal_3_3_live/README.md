# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-08 11:00:06 EST`
Last processed slot: `manage_1100`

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
- Equity: `$93,879.30`
- Realized PnL: `$84,654.30`
- Unrealized PnL: `$-775.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  AMGN     option         option AMGN270115C00490000       2026-12-07                   1     31     47275.0                 46500.0        15.25           15.0      480.35        481.93          bid_ask_mid                       15.0                bid_ask_mid                    True          -775.0                  -1.64         100.0               13              1.03         31.83           30.57                  30.47                1596.0           46.0               0.09                      ok
```

## Today's Closed Trades (2026-12-08)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
  UPRO           82.35               34            0.54              0.45        118.15                81.29         0.657          pass              0.310              7.2                           0.073               -1.70              0.150                                 ok            True                  False
  MCHP           81.82               22            1.57              0.66         60.28                78.44         0.650          pass              0.193              0.0                           0.225               -2.63              0.544                                 ok            True                  False
   LIN          100.00               10            0.98              3.60        520.62                18.38         0.585          pass              0.487              9.3                           0.212                0.31              0.071                                 ok            True                  False
  NXPI           92.11               38            0.80              1.45        257.64                71.71         0.568          pass              0.592              8.4                           0.111                0.06              0.799                                 ok            True                  False
  SBUX           94.12               17            1.10              0.84        108.88                28.39         0.548          pass              0.552             24.7                           0.194                1.58              0.225                                 ok            True                  False
  FAST           95.83               24            0.83              0.31         52.91                27.30         0.518          pass              0.570              8.3                           0.195                1.04              0.185                                 ok            True                  False
  VRTX           91.67               36            0.71              2.70        544.89                39.36         0.507          pass              0.746             70.4                           0.640                0.68             -0.137                                 ok            True                   True
   CEG           82.61               23            2.30              3.92        241.55                66.55         0.505          pass              0.245             12.8                           0.211               -5.60              0.121                                 ok            True                  False
  SOXL           64.29               28            3.63              0.85         33.00               279.10         0.929          pass              0.222              3.2                           0.228              -25.60             -0.243                                 ok           False                  False
  NVDA           70.97               31            0.97              0.89        130.49               126.55         0.800          pass              0.220              0.0                           0.197              -21.35             -1.904 downtrend_blocked_slope_and_streak           False                  False
  DRAM           66.67               33            0.73              0.20         39.47               119.78         0.766          pass              0.312             27.5                           0.241               -0.76              1.175                                 ok           False                  False
  MPWR           74.29               35            0.47              4.33       1305.43               122.82         0.747          pass              0.414             57.5                           0.421               -2.46              0.837                                 ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                detail
2026-12-08T11:00:06.177545-05:00 early_entry_1100 early_entry_shadow   {"contract_symbol": "VRTX270108C00540000", "current_drop_pct": 0.71, "early_entry_score": 0.746, "early_reclaim_pct": 70.4, "entry_ask": 22.7, "entry_bid": 18.3, "entry_mode": "early", "entry_option_price": 20.5, "hypothetical_budget": 23689.65, "hypothetical_contracts": 11, "matched_signals": 36, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 5.0, "option_spread_pct": 21.46, "option_volume": 2.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.64, "shadow_only": true, "success_rate": 91.67, "ticker": "VRTX", "timing_score": 0.507, "top_candidates": [{"current_drop_pct": 0.71, "early_entry_score": 0.746, "early_reclaim_pct": 70.4, "matched_signals": 36, "recovery_stability_score": 0.64, "success_rate": 91.67, "ticker": "VRTX", "timing_score": 0.507, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-08T10:55:04.208466-05:00 early_entry_1055 early_entry_shadow {"contract_symbol": "VRTX270108C00540000", "current_drop_pct": 0.87, "early_entry_score": 0.746, "early_reclaim_pct": 63.7, "entry_ask": 22.7, "entry_bid": 18.3, "entry_mode": "early", "entry_option_price": 20.5, "hypothetical_budget": 23689.65, "hypothetical_contracts": 11, "matched_signals": 31, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 5.0, "option_spread_pct": 21.46, "option_volume": 2.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.556, "shadow_only": true, "success_rate": 93.55, "ticker": "VRTX", "timing_score": 0.532, "top_candidates": [{"current_drop_pct": 0.87, "early_entry_score": 0.746, "early_reclaim_pct": 63.7, "matched_signals": 31, "recovery_stability_score": 0.556, "success_rate": 93.55, "ticker": "VRTX", "timing_score": 0.532, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-08T10:50:05.332452-05:00 early_entry_1050 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-08T10:45:05.199492-05:00 early_entry_1045 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-08T10:40:06.542984-05:00 early_entry_1040 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-08T10:35:05.750222-05:00 early_entry_1035 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-08T10:30:05.298606-05:00 early_entry_1030 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-08T10:25:05.659828-05:00 early_entry_1025 early_entry_shadow               {"contract_symbol": "VRTX270108C00540000", "current_drop_pct": 0.8, "early_entry_score": 0.799, "early_reclaim_pct": 66.7, "entry_ask": 20.8, "entry_bid": 18.2, "entry_mode": "early", "entry_option_price": 19.5, "hypothetical_budget": 23689.65, "hypothetical_contracts": 12, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 5.0, "option_spread_pct": 13.33, "option_volume": 6.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.801, "shadow_only": true, "success_rate": 94.29, "ticker": "VRTX", "timing_score": 0.512, "top_candidates": [{"current_drop_pct": 0.8, "early_entry_score": 0.799, "early_reclaim_pct": 66.7, "matched_signals": 35, "recovery_stability_score": 0.801, "success_rate": 94.29, "ticker": "VRTX", "timing_score": 0.512, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-08T10:20:06.346533-05:00 early_entry_1020 early_entry_shadow             {"contract_symbol": "VRTX270108C00540000", "current_drop_pct": 0.83, "early_entry_score": 0.762, "early_reclaim_pct": 65.4, "entry_ask": 20.8, "entry_bid": 18.2, "entry_mode": "early", "entry_option_price": 19.5, "hypothetical_budget": 23689.65, "hypothetical_contracts": 12, "matched_signals": 32, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 5.0, "option_spread_pct": 13.33, "option_volume": 6.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.787, "shadow_only": true, "success_rate": 93.75, "ticker": "VRTX", "timing_score": 0.528, "top_candidates": [{"current_drop_pct": 0.83, "early_entry_score": 0.762, "early_reclaim_pct": 65.4, "matched_signals": 32, "recovery_stability_score": 0.787, "success_rate": 93.75, "ticker": "VRTX", "timing_score": 0.528, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-08T10:15:05.509040-05:00 early_entry_1015 early_entry_shadow                  {"contract_symbol": "VRTX270115C00540000", "current_drop_pct": 0.71, "early_entry_score": 0.747, "early_reclaim_pct": 70.5, "entry_ask": 25.0, "entry_bid": 18.5, "entry_mode": "early", "entry_option_price": 21.75, "hypothetical_budget": 23689.65, "hypothetical_contracts": 10, "matched_signals": 36, "option_liquidity_status": "low_volume,wide_spread", "option_open_interest": 513.0, "option_spread_pct": 29.89, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.77, "shadow_only": true, "success_rate": 91.67, "ticker": "VRTX", "timing_score": 0.507, "top_candidates": [{"current_drop_pct": 0.71, "early_entry_score": 0.747, "early_reclaim_pct": 70.5, "matched_signals": 36, "recovery_stability_score": 0.77, "success_rate": 91.67, "ticker": "VRTX", "timing_score": 0.507, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261208110006)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261208110006)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261208110006)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261208110006)

</details>
