# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-02 14:55:06 EST`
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

- Cash: `$49,905.80`
- Equity: `$92,925.80`
- Realized PnL: `$83,945.80`
- Unrealized PnL: `$-1,020.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode         instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
   APP     option         option APP270115C00420000       2026-12-02                   0     12     44040.0                 43020.0         36.7          35.85      422.98         422.1          bid_ask_mid                      35.85                bid_ask_mid                    True         -1020.0                  -2.32          90.0               40              1.13         60.39           58.94                  118.0                1454.0           30.0               0.07                      ok
```

## Today's Closed Trades (2026-12-02)

```text
ticker asset_type execution_mode          instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct           exit_reason
  PANW     option         option PANW270115C00400000     16          2026-12-01         2026-12-02       30.525     27.4725 -4884.0       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day     trend_health_status  call_candidate  early_entry_candidate
   APP           89.19               37            1.32              3.95        426.13               118.00         0.738          pass              0.635             45.5                           0.321                5.82              1.053                      ok            True                  False
   TXN           84.62               13            2.41              4.98        292.87                87.32         0.709          pass              0.322             35.9                           0.503               -2.69             -0.052                      ok            True                  False
  QCOM           81.82               33            1.17              1.39        170.07                75.42         0.607          pass              0.436             57.9                           0.664                1.21              0.779                      ok            True                  False
  NXPI           88.89               27            1.58              2.99        268.99                65.51         0.588          pass              0.567             52.5                           0.447                5.34              0.635                      ok            True                  False
  CDNS           81.82               22            2.09              4.56        310.17                56.99         0.561          pass              0.294             36.5                           0.459               -0.44              0.183                      ok            True                  False
  META           81.82               33            0.85              3.85        646.32                49.43         0.532          pass              0.394             46.5                           0.432                3.81              0.744                      ok            True                  False
  SOXL           62.96               27            4.08              1.31         45.11               318.02         0.972          pass              0.406             65.3                           0.638              -10.73             -1.123                      ok           False                  False
  DRAM           62.50               32            1.04              0.31         42.75               137.77         0.816          pass              0.448             73.3                           0.507                9.00              0.995                      ok           False                  False
  NVDA           70.00               20            2.10              2.30        155.43               128.46         0.810          pass              0.311             54.4                           0.513               -1.50              0.425                      ok           False                  False
  MPWR           61.90               21            2.51             25.04       1415.04               126.99         0.753          pass              0.302             51.1                           0.538                5.51              0.677                      ok           False                  False
   ADI           77.78                9            3.57              9.23        365.23               106.65         0.735          pass              0.090              5.5                           0.189               -7.21             -0.779 downtrend_blocked_slope           False                  False
   STX           69.23               39            0.90              3.76        592.04               126.69         0.733          pass              0.510             81.3                           0.432               16.63              1.533                      ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    detail
2026-12-02T14:55:06.379048-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           {"reason": "already_processed"}
2026-12-02T14:50:04.567341-05:00       entry_1500              entry                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          {"allocated_cash": 44040.0, "asset_type": "option", "contract_symbol": "APP270115C00420000", "contracts": 12, "early_entry_score": 0.7, "entry_mode": "regular", "entry_option_price": 36.7, "execution_mode": "option", "matched_signals": 40, "option_liquidity_status": "ok", "option_open_interest": 1454.0, "option_spread_pct": 6.54, "option_volume": 30.0, "success_rate": 90.0, "ticker": "APP", "timing_score": 0.732}
2026-12-02T14:50:04.567341-05:00       entry_1500     timing_overlay                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-02", "training_samples": 6218, "window": 5}
2026-12-02T12:00:04.445864-05:00 early_entry_1200 early_entry_shadow                                                                                                                                                                                                                                       {"contract_symbol": "APP270115C00430000", "current_drop_pct": 0.82, "early_entry_score": 0.701, "early_reclaim_pct": 66.1, "entry_ask": 33.4, "entry_bid": 31.6, "entry_mode": "early", "entry_option_price": 32.5, "hypothetical_budget": 46972.9, "hypothetical_contracts": 14, "matched_signals": 44, "option_liquidity_status": "ok", "option_open_interest": 1167.0, "option_spread_pct": 5.54, "option_volume": 31.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.743, "shadow_only": true, "success_rate": 88.64, "ticker": "APP", "timing_score": 0.726, "top_candidates": [{"current_drop_pct": 0.82, "early_entry_score": 0.701, "early_reclaim_pct": 66.1, "matched_signals": 44, "recovery_stability_score": 0.743, "success_rate": 88.64, "ticker": "APP", "timing_score": 0.726, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-02T11:55:05.348663-05:00 early_entry_1155 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T11:50:04.358354-05:00 early_entry_1150 early_entry_shadow {"contract_symbol": "APP270115C00440000", "current_drop_pct": 0.72, "early_entry_score": 0.714, "early_reclaim_pct": 70.2, "entry_ask": 28.5, "entry_bid": 27.1, "entry_mode": "early", "entry_option_price": 27.8, "hypothetical_budget": 46972.9, "hypothetical_contracts": 16, "matched_signals": 44, "option_liquidity_status": "ok", "option_open_interest": 561.0, "option_spread_pct": 5.04, "option_volume": 21.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.778, "shadow_only": true, "success_rate": 88.64, "ticker": "APP", "timing_score": 0.73, "top_candidates": [{"current_drop_pct": 0.72, "early_entry_score": 0.714, "early_reclaim_pct": 70.2, "matched_signals": 44, "recovery_stability_score": 0.778, "success_rate": 88.64, "ticker": "APP", "timing_score": 0.73, "trend_health_status": "ok"}, {"current_drop_pct": 1.31, "early_entry_score": 0.67, "early_reclaim_pct": 60.7, "matched_signals": 32, "recovery_stability_score": 0.643, "success_rate": 90.62, "ticker": "NXPI", "timing_score": 0.575, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-02T11:45:01.420655-05:00 early_entry_1145 early_entry_shadow                                                                                                                                                                                                                                            {"contract_symbol": "APP270115C00440000", "current_drop_pct": 0.8, "early_entry_score": 0.704, "early_reclaim_pct": 66.9, "entry_ask": 28.6, "entry_bid": 27.7, "entry_mode": "early", "entry_option_price": 28.15, "hypothetical_budget": 46972.9, "hypothetical_contracts": 16, "matched_signals": 44, "option_liquidity_status": "ok", "option_open_interest": 561.0, "option_spread_pct": 3.2, "option_volume": 21.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.75, "shadow_only": true, "success_rate": 88.64, "ticker": "APP", "timing_score": 0.727, "top_candidates": [{"current_drop_pct": 0.8, "early_entry_score": 0.704, "early_reclaim_pct": 66.9, "matched_signals": 44, "recovery_stability_score": 0.75, "success_rate": 88.64, "ticker": "APP", "timing_score": 0.727, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-02T11:40:06.270965-05:00 early_entry_1140 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T11:35:01.353771-05:00 early_entry_1135 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T11:30:04.428164-05:00 early_entry_1130 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261202145506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261202145506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261202145506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261202145506)

</details>
