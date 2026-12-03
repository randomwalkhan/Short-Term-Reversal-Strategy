# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-03 14:55:05 EST`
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

- Cash: `$45,266.80`
- Equity: `$89,714.30`
- Realized PnL: `$79,541.80`
- Unrealized PnL: `$172.50`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  AMGN     option         option AMGN270115C00480000       2026-12-03                   0     23     44275.0                 44447.5        19.25          19.32      477.92        478.76          bid_ask_mid                      19.32                bid_ask_mid                    True           172.5                   0.39         100.0               14              0.93         31.53           31.06                  35.54                 927.0           68.0               0.08                      ok
```

## Today's Closed Trades (2026-12-03)

```text
ticker asset_type execution_mode         instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct           exit_reason
   APP     option         option APP270115C00420000     12          2026-12-02         2026-12-03         36.7       33.03 -4404.0       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  AMGN          100.00               17            0.79              2.68        481.25                35.54         0.601          pass              0.655             49.5                           0.476                8.44              0.991                  ok            True                  False
  ABNB           88.46               26            1.30              1.68        183.60                56.95         0.591          pass              0.551             53.0                           0.600                0.95              0.568                  ok            True                  False
  PYPL          100.00               14            1.86              0.77         58.66                36.83         0.549          pass              0.590             36.0                           0.347                0.01              0.644                  ok            True                  False
  IDXX          100.00               12            1.99             10.06        716.61                33.45         0.544          pass              0.561             31.2                           0.548                1.16              0.413                  ok            True                  False
  SHOP           85.29               34            1.18              1.18        142.06                67.83         0.544          pass              0.555             66.6                           0.661                1.05              0.779                  ok            True                  False
  SBUX           96.43               28            0.56              0.43        109.82                34.97         0.538          pass              0.766             64.2                           0.326                0.26              0.432                  ok            True                  False
  AMZN           82.61               23            1.43              2.62        261.35                45.41         0.522          pass              0.354             48.6                           0.534               -3.37              0.114                  ok            True                  False
  MDLZ          100.00               23            0.57              0.27         66.84                18.27         0.508          pass              0.712             58.2                           0.534                0.01              0.109                  ok            True                  False
  VRTX           92.59               27            1.23              4.66        537.87                40.09         0.508          pass              0.655             51.6                           0.556               -0.60              0.009                  ok            True                  False
  NVDA           68.42               19            2.02              2.15        150.80               127.91         0.814          pass              0.302             53.6                           0.300               -1.37              0.515                  ok           False                  False
  UPRO           83.33               36            0.42              0.37        127.49                95.64         0.722          pass              0.603             89.4                           0.594                1.37              0.979                  ok           False                  False
   APP           83.33                6            5.31             15.70        415.64               118.05         0.667          pass              0.248             30.6                           0.546                2.31              1.263                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             detail
2026-12-03T14:55:05.741920-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    {"reason": "already_processed"}
2026-12-03T14:50:04.681630-05:00       entry_1500                   entry                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"allocated_cash": 44275.0, "asset_type": "option", "contract_symbol": "AMGN270115C00480000", "contracts": 23, "early_entry_score": 0.61, "entry_mode": "regular", "entry_option_price": 19.25, "execution_mode": "option", "matched_signals": 14, "option_liquidity_status": "ok", "option_open_interest": 927.0, "option_spread_pct": 7.79, "option_volume": 68.0, "success_rate": 100.0, "ticker": "AMGN", "timing_score": 0.611}
2026-12-03T14:50:04.681630-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"early_entry_score": 0.548, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 2.0, "option_spread_pct": 28.17, "option_volume": 1.0, "reason": "no_trade_low_option_liquidity", "ticker": "UPRO", "timing_score": 0.721}
2026-12-03T14:50:04.681630-05:00       entry_1500          timing_overlay                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-03", "training_samples": 6196, "window": 5}
2026-12-03T12:00:04.593328-05:00 early_entry_1200      early_entry_shadow      {"contract_symbol": "GEHC270115C00085000", "current_drop_pct": 0.74, "early_entry_score": 0.787, "early_reclaim_pct": 68.5, "entry_ask": 2.3, "entry_bid": 2.1, "entry_mode": "early", "entry_option_price": 2.2, "hypothetical_budget": 44770.9, "hypothetical_contracts": 203, "matched_signals": 34, "option_liquidity_status": "ok", "option_open_interest": 1066.0, "option_spread_pct": 9.09, "option_volume": 21.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.705, "shadow_only": true, "success_rate": 94.12, "ticker": "GEHC", "timing_score": 0.447, "top_candidates": [{"current_drop_pct": 0.74, "early_entry_score": 0.787, "early_reclaim_pct": 68.5, "matched_signals": 34, "recovery_stability_score": 0.705, "success_rate": 94.12, "ticker": "GEHC", "timing_score": 0.447, "trend_health_status": "ok"}, {"current_drop_pct": 0.8, "early_entry_score": 0.697, "early_reclaim_pct": 72.5, "matched_signals": 44, "recovery_stability_score": 0.637, "success_rate": 88.64, "ticker": "DASH", "timing_score": 0.489, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-03T11:55:05.570087-05:00 early_entry_1155      early_entry_shadow   {"contract_symbol": "GEHC270115C00085000", "current_drop_pct": 0.89, "early_entry_score": 0.723, "early_reclaim_pct": 62.4, "entry_ask": 2.25, "entry_bid": 2.05, "entry_mode": "early", "entry_option_price": 2.15, "hypothetical_budget": 44770.9, "hypothetical_contracts": 208, "matched_signals": 30, "option_liquidity_status": "ok", "option_open_interest": 1066.0, "option_spread_pct": 9.3, "option_volume": 21.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.664, "shadow_only": true, "success_rate": 93.33, "ticker": "GEHC", "timing_score": 0.463, "top_candidates": [{"current_drop_pct": 0.89, "early_entry_score": 0.723, "early_reclaim_pct": 62.4, "matched_signals": 30, "recovery_stability_score": 0.664, "success_rate": 93.33, "ticker": "GEHC", "timing_score": 0.463, "trend_health_status": "ok"}, {"current_drop_pct": 0.81, "early_entry_score": 0.696, "early_reclaim_pct": 72.2, "matched_signals": 44, "recovery_stability_score": 0.655, "success_rate": 88.64, "ticker": "DASH", "timing_score": 0.488, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-03T11:50:04.689293-05:00 early_entry_1150      early_entry_shadow                                                                                                                                                                                                                                            {"contract_symbol": "DASH270115C00180000", "current_drop_pct": 0.81, "early_entry_score": 0.696, "early_reclaim_pct": 72.2, "entry_ask": 8.7, "entry_bid": 8.25, "entry_mode": "early", "entry_option_price": 8.475, "hypothetical_budget": 44770.9, "hypothetical_contracts": 52, "matched_signals": 44, "option_liquidity_status": "ok", "option_open_interest": 13996.0, "option_spread_pct": 5.31, "option_volume": 28.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.679, "shadow_only": true, "success_rate": 88.64, "ticker": "DASH", "timing_score": 0.488, "top_candidates": [{"current_drop_pct": 0.81, "early_entry_score": 0.696, "early_reclaim_pct": 72.2, "matched_signals": 44, "recovery_stability_score": 0.679, "success_rate": 88.64, "ticker": "DASH", "timing_score": 0.488, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-03T11:45:05.600899-05:00 early_entry_1145      early_entry_shadow {"contract_symbol": "GEHC270115C00085000", "current_drop_pct": 0.85, "early_entry_score": 0.739, "early_reclaim_pct": 64.0, "entry_ask": 2.3, "entry_bid": 2.05, "entry_mode": "early", "entry_option_price": 2.175, "hypothetical_budget": 44770.9, "hypothetical_contracts": 205, "matched_signals": 31, "option_liquidity_status": "ok", "option_open_interest": 1066.0, "option_spread_pct": 11.49, "option_volume": 21.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.709, "shadow_only": true, "success_rate": 93.55, "ticker": "GEHC", "timing_score": 0.459, "top_candidates": [{"current_drop_pct": 0.85, "early_entry_score": 0.739, "early_reclaim_pct": 64.0, "matched_signals": 31, "recovery_stability_score": 0.709, "success_rate": 93.55, "ticker": "GEHC", "timing_score": 0.459, "trend_health_status": "ok"}, {"current_drop_pct": 0.72, "early_entry_score": 0.712, "early_reclaim_pct": 75.3, "matched_signals": 45, "recovery_stability_score": 0.691, "success_rate": 88.89, "ticker": "DASH", "timing_score": 0.488, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-03T11:40:04.853745-05:00 early_entry_1140      early_entry_shadow                                                                                                                                                                                                                                             {"contract_symbol": "DASH270115C00180000", "current_drop_pct": 0.63, "early_entry_score": 0.721, "early_reclaim_pct": 78.4, "entry_ask": 8.9, "entry_bid": 8.15, "entry_mode": "early", "entry_option_price": 8.525, "hypothetical_budget": 44770.9, "hypothetical_contracts": 52, "matched_signals": 45, "option_liquidity_status": "ok", "option_open_interest": 13996.0, "option_spread_pct": 8.8, "option_volume": 28.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.668, "shadow_only": true, "success_rate": 88.89, "ticker": "DASH", "timing_score": 0.493, "top_candidates": [{"current_drop_pct": 0.63, "early_entry_score": 0.721, "early_reclaim_pct": 78.4, "matched_signals": 45, "recovery_stability_score": 0.668, "success_rate": 88.89, "ticker": "DASH", "timing_score": 0.493, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-03T11:35:06.676445-05:00 early_entry_1135      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261203145505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261203145505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261203145505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261203145505)

</details>
