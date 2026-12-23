# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-23 10:45:05 EST`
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

- Cash: `$34,008.90`
- Equity: `$67,488.90`
- Realized PnL: `$56,648.90`
- Unrealized PnL: `$840.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  QCOM     option         option QCOM270219C00150000       2026-12-22                   1     16     32640.0                 33480.0         20.4          20.92      162.15        162.33          bid_ask_mid                      20.92                bid_ask_mid                    True           840.0                   2.57         80.77               26              1.82          53.8           55.52                  70.59                1040.0           21.0               0.04                      ok
```

## Today's Closed Trades (2026-12-23)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
   TXN           91.18               34            0.72              1.47        291.23                73.33         0.651          pass              0.672             49.7                           0.558                1.84              0.897                  ok            True                  False
  NXPI           91.89               37            0.59              1.10        264.57                70.32         0.622          pass              0.764             68.1                           0.637                0.54              0.724                  ok            True                   True
  DXCM           90.24               41            0.52              0.29         80.22                70.72         0.616          pass              0.616             27.2                           0.276                2.65              0.488                  ok            True                  False
  AMZN           89.29               28            0.76              1.44        272.21                30.50         0.530          pass              0.451             10.0                           0.182                5.13              0.822                  ok            True                  False
  MSFT           86.11               36            0.52              1.66        458.20                38.01         0.520          pass              0.523             44.9                           0.438               -0.30              0.361                  ok            True                  False
  META           83.78               37            0.57              2.94        730.78                38.79         0.510          pass              0.387             18.5                           0.231               11.86              1.283                  ok            True                  False
  SOXL           66.67               36            1.74              0.47         37.95               226.38         0.898          pass              0.466             67.6                           0.474                3.98              2.649                  ok           False                  False
   ADI           95.00               40            0.32              0.79        356.25                93.30         0.718          pass              0.921             82.9                           0.766                2.88              0.932                  ok           False                  False
  MPWR           72.22               36            0.66              6.58       1415.44               100.04         0.690          pass              0.457             71.7                           0.567                3.76              1.244                  ok           False                  False
  DRAM           67.57               37            0.62              0.17         40.18                89.97         0.653          pass              0.409             54.6                           0.273               -4.94              0.157                  ok           False                  False
  MCHP           75.00               24            1.44              0.66         65.86                74.89         0.652          pass              0.223             21.5                           0.228                7.03              1.363                  ok           False                  False
    MU           68.57               35            1.69              9.14        770.00                98.83         0.616          pass              0.315             29.0                           0.245                2.95              0.835                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         detail
2026-12-23T10:45:05.881307-05:00 early_entry_1045 early_entry_shadow                                                                                                                                                                                                                                      {"contract_symbol": "NXPI270219C00270000", "current_drop_pct": 0.59, "early_entry_score": 0.764, "early_reclaim_pct": 68.1, "entry_ask": 19.1, "entry_bid": 17.0, "entry_mode": "early", "entry_option_price": 18.05, "hypothetical_budget": 17004.45, "hypothetical_contracts": 9, "matched_signals": 37, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 7.0, "option_spread_pct": 11.63, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.637, "shadow_only": true, "success_rate": 91.89, "ticker": "NXPI", "timing_score": 0.622, "top_candidates": [{"current_drop_pct": 0.59, "early_entry_score": 0.764, "early_reclaim_pct": 68.1, "matched_signals": 37, "recovery_stability_score": 0.637, "success_rate": 91.89, "ticker": "NXPI", "timing_score": 0.622, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-23T10:40:04.591152-05:00 early_entry_1040 early_entry_shadow {"contract_symbol": "ADI270219C00350000", "current_drop_pct": 0.66, "early_entry_score": 0.843, "early_reclaim_pct": 64.0, "entry_ask": 28.0, "entry_bid": 25.5, "entry_mode": "early", "entry_option_price": 26.75, "hypothetical_budget": 17004.45, "hypothetical_contracts": 6, "matched_signals": 38, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 1.0, "option_spread_pct": 9.35, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.629, "shadow_only": true, "success_rate": 94.74, "ticker": "ADI", "timing_score": 0.711, "top_candidates": [{"current_drop_pct": 0.66, "early_entry_score": 0.843, "early_reclaim_pct": 64.0, "matched_signals": 38, "recovery_stability_score": 0.629, "success_rate": 94.74, "ticker": "ADI", "timing_score": 0.711, "trend_health_status": "ok"}, {"current_drop_pct": 0.52, "early_entry_score": 0.755, "early_reclaim_pct": 70.5, "matched_signals": 44, "recovery_stability_score": 0.651, "success_rate": 90.91, "ticker": "APP", "timing_score": 0.529, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-23T10:35:05.823961-05:00 early_entry_1035 early_entry_shadow  {"contract_symbol": "ADI270219C00350000", "current_drop_pct": 0.55, "early_entry_score": 0.872, "early_reclaim_pct": 70.3, "entry_ask": 27.9, "entry_bid": 25.9, "entry_mode": "early", "entry_option_price": 26.9, "hypothetical_budget": 17004.45, "hypothetical_contracts": 6, "matched_signals": 39, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 1.0, "option_spread_pct": 7.43, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.641, "shadow_only": true, "success_rate": 94.87, "ticker": "ADI", "timing_score": 0.712, "top_candidates": [{"current_drop_pct": 0.55, "early_entry_score": 0.872, "early_reclaim_pct": 70.3, "matched_signals": 39, "recovery_stability_score": 0.641, "success_rate": 94.87, "ticker": "ADI", "timing_score": 0.712, "trend_health_status": "ok"}, {"current_drop_pct": 0.64, "early_entry_score": 0.725, "early_reclaim_pct": 64.0, "matched_signals": 42, "recovery_stability_score": 0.565, "success_rate": 90.48, "ticker": "APP", "timing_score": 0.534, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-23T10:30:06.193078-05:00 early_entry_1030 early_entry_shadow                                                                                                                                                                                                                         {"contract_symbol": "NXPI270219C00270000", "current_drop_pct": 0.64, "early_entry_score": 0.756, "early_reclaim_pct": 65.7, "entry_ask": 19.1, "entry_bid": 16.2, "entry_mode": "early", "entry_option_price": 17.65, "hypothetical_budget": 17004.45, "hypothetical_contracts": 9, "matched_signals": 37, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 7.0, "option_spread_pct": 16.43, "option_volume": 12.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.596, "shadow_only": true, "success_rate": 91.89, "ticker": "NXPI", "timing_score": 0.619, "top_candidates": [{"current_drop_pct": 0.64, "early_entry_score": 0.756, "early_reclaim_pct": 65.7, "matched_signals": 37, "recovery_stability_score": 0.596, "success_rate": 91.89, "ticker": "NXPI", "timing_score": 0.619, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-23T10:25:06.796930-05:00 early_entry_1025 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-23T10:20:05.893247-05:00 early_entry_1020 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-23T10:15:05.611445-05:00 early_entry_1015 early_entry_shadow                                                                                                                                                                                                                             {"contract_symbol": "NXPI270219C00270000", "current_drop_pct": 0.52, "early_entry_score": 0.8, "early_reclaim_pct": 72.3, "entry_ask": 19.1, "entry_bid": 16.0, "entry_mode": "early", "entry_option_price": 17.55, "hypothetical_budget": 17004.45, "hypothetical_contracts": 9, "matched_signals": 39, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 7.0, "option_spread_pct": 17.66, "option_volume": 12.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.641, "shadow_only": true, "success_rate": 92.31, "ticker": "NXPI", "timing_score": 0.614, "top_candidates": [{"current_drop_pct": 0.52, "early_entry_score": 0.8, "early_reclaim_pct": 72.3, "matched_signals": 39, "recovery_stability_score": 0.641, "success_rate": 92.31, "ticker": "NXPI", "timing_score": 0.614, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-23T10:10:06.764403-05:00 early_entry_1010 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-23T10:05:06.972184-05:00 early_entry_1005 early_entry_shadow                                                                                                                                                                                                                                           {"contract_symbol": "ADI270219C00350000", "current_drop_pct": 0.62, "early_entry_score": 0.86, "early_reclaim_pct": 66.6, "entry_ask": 29.8, "entry_bid": 26.5, "entry_mode": "early", "entry_option_price": 28.15, "hypothetical_budget": 17004.45, "hypothetical_contracts": 6, "matched_signals": 39, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 1.0, "option_spread_pct": 11.72, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.707, "shadow_only": true, "success_rate": 94.87, "ticker": "ADI", "timing_score": 0.708, "top_candidates": [{"current_drop_pct": 0.62, "early_entry_score": 0.86, "early_reclaim_pct": 66.6, "matched_signals": 39, "recovery_stability_score": 0.707, "success_rate": 94.87, "ticker": "ADI", "timing_score": 0.708, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-23T10:00:06.140810-05:00 early_entry_1000 early_entry_shadow                                                                                                                                                                                                                        {"contract_symbol": "NXPI270219C00270000", "current_drop_pct": 0.59, "early_entry_score": 0.764, "early_reclaim_pct": 68.2, "entry_ask": 18.7, "entry_bid": 15.2, "entry_mode": "early", "entry_option_price": 16.95, "hypothetical_budget": 17004.45, "hypothetical_contracts": 10, "matched_signals": 37, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 7.0, "option_spread_pct": 20.65, "option_volume": 12.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.683, "shadow_only": true, "success_rate": 91.89, "ticker": "NXPI", "timing_score": 0.622, "top_candidates": [{"current_drop_pct": 0.59, "early_entry_score": 0.764, "early_reclaim_pct": 68.2, "matched_signals": 37, "recovery_stability_score": 0.683, "success_rate": 91.89, "ticker": "NXPI", "timing_score": 0.622, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261223104505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261223104505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261223104505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261223104505)

</details>
