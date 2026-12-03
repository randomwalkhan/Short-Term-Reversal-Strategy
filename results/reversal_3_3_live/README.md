# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-03 15:30:04 EST`
Last processed slot: `manage_1530`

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
- Equity: `$90,289.30`
- Realized PnL: `$79,541.80`
- Unrealized PnL: `$747.50`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  AMGN     option         option AMGN270115C00480000       2026-12-03                   0     23     44275.0                 45022.5        19.25          19.58      477.92         477.6          bid_ask_mid                      19.58                bid_ask_mid                    True           747.5                   1.69         100.0               14              0.93         31.53           32.19                  35.54                 927.0           68.0               0.08                      ok
```

## Today's Closed Trades (2026-12-03)

```text
ticker asset_type execution_mode         instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct           exit_reason
   APP     option         option APP270115C00420000     12          2026-12-02         2026-12-03         36.7       33.03 -4404.0       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  AMGN          100.00               14            0.95              3.22        481.02                35.54         0.610          pass              0.606             39.3                           0.417                8.26              0.983                  ok            True                  False
  ABNB           88.00               25            1.44              1.86        183.52                56.95         0.589          pass              0.516             48.0                           0.501                0.80              0.562                  ok            True                  False
  SHOP           85.29               34            1.13              1.13        142.08                67.83         0.547          pass              0.560             68.0                           0.608                1.10              0.782                  ok            True                  False
  PYPL          100.00               16            1.75              0.72         58.68                36.83         0.543          pass              0.614             39.8                           0.491                0.12              0.649                  ok            True                  False
  AMZN           82.61               23            1.40              2.58        261.36                45.41         0.523          pass              0.357             49.5                           0.560               -3.34              0.115                  ok            True                  False
  IDXX          100.00               19            1.68              8.46        717.29                33.45         0.519          pass              0.638             42.2                           0.681                1.48              0.428                  ok            True                  False
  VRTX           92.86               28            1.17              4.44        537.97                40.09         0.505          pass              0.675             53.9                           0.593               -0.54              0.012                  ok            True                  False
  NVDA           69.23               26            1.31              1.39        151.13               127.91         0.814          pass              0.398             70.0                           0.641               -0.65              0.549                  ok           False                  False
  UPRO           82.05               39            0.10              0.09        127.61                95.64         0.722          pass              0.612             97.4                           0.823                1.69              0.994                  ok           False                  False
   APP           83.33                6            5.28             15.60        415.68               118.05         0.669          pass              0.249             31.1                           0.508                2.35              1.265                  ok           False                  False
  MELI           52.94               17            2.28             24.34       1513.61                61.76         0.570          pass              0.151             15.7                           0.457                4.65              1.195                  ok           False                  False
  CDNS           85.37               41            0.01              0.03        307.09                56.95         0.552          pass              0.697             99.6                           0.591                0.41              0.364                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           detail
2026-12-03T15:10:04.725813-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "already_processed"}
2026-12-03T15:05:06.512504-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "already_processed"}
2026-12-03T15:00:05.002086-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "already_processed"}
2026-12-03T14:55:05.741920-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "already_processed"}
2026-12-03T14:50:04.681630-05:00       entry_1500                   entry                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"allocated_cash": 44275.0, "asset_type": "option", "contract_symbol": "AMGN270115C00480000", "contracts": 23, "early_entry_score": 0.61, "entry_mode": "regular", "entry_option_price": 19.25, "execution_mode": "option", "matched_signals": 14, "option_liquidity_status": "ok", "option_open_interest": 927.0, "option_spread_pct": 7.79, "option_volume": 68.0, "success_rate": 100.0, "ticker": "AMGN", "timing_score": 0.611}
2026-12-03T14:50:04.681630-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           {"early_entry_score": 0.548, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 2.0, "option_spread_pct": 28.17, "option_volume": 1.0, "reason": "no_trade_low_option_liquidity", "ticker": "UPRO", "timing_score": 0.721}
2026-12-03T14:50:04.681630-05:00       entry_1500          timing_overlay                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-03", "training_samples": 6196, "window": 5}
2026-12-03T12:00:04.593328-05:00 early_entry_1200      early_entry_shadow    {"contract_symbol": "GEHC270115C00085000", "current_drop_pct": 0.74, "early_entry_score": 0.787, "early_reclaim_pct": 68.5, "entry_ask": 2.3, "entry_bid": 2.1, "entry_mode": "early", "entry_option_price": 2.2, "hypothetical_budget": 44770.9, "hypothetical_contracts": 203, "matched_signals": 34, "option_liquidity_status": "ok", "option_open_interest": 1066.0, "option_spread_pct": 9.09, "option_volume": 21.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.705, "shadow_only": true, "success_rate": 94.12, "ticker": "GEHC", "timing_score": 0.447, "top_candidates": [{"current_drop_pct": 0.74, "early_entry_score": 0.787, "early_reclaim_pct": 68.5, "matched_signals": 34, "recovery_stability_score": 0.705, "success_rate": 94.12, "ticker": "GEHC", "timing_score": 0.447, "trend_health_status": "ok"}, {"current_drop_pct": 0.8, "early_entry_score": 0.697, "early_reclaim_pct": 72.5, "matched_signals": 44, "recovery_stability_score": 0.637, "success_rate": 88.64, "ticker": "DASH", "timing_score": 0.489, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-03T11:55:05.570087-05:00 early_entry_1155      early_entry_shadow {"contract_symbol": "GEHC270115C00085000", "current_drop_pct": 0.89, "early_entry_score": 0.723, "early_reclaim_pct": 62.4, "entry_ask": 2.25, "entry_bid": 2.05, "entry_mode": "early", "entry_option_price": 2.15, "hypothetical_budget": 44770.9, "hypothetical_contracts": 208, "matched_signals": 30, "option_liquidity_status": "ok", "option_open_interest": 1066.0, "option_spread_pct": 9.3, "option_volume": 21.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.664, "shadow_only": true, "success_rate": 93.33, "ticker": "GEHC", "timing_score": 0.463, "top_candidates": [{"current_drop_pct": 0.89, "early_entry_score": 0.723, "early_reclaim_pct": 62.4, "matched_signals": 30, "recovery_stability_score": 0.664, "success_rate": 93.33, "ticker": "GEHC", "timing_score": 0.463, "trend_health_status": "ok"}, {"current_drop_pct": 0.81, "early_entry_score": 0.696, "early_reclaim_pct": 72.2, "matched_signals": 44, "recovery_stability_score": 0.655, "success_rate": 88.64, "ticker": "DASH", "timing_score": 0.488, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-03T11:50:04.689293-05:00 early_entry_1150      early_entry_shadow                                                                                                                                                                                                                                          {"contract_symbol": "DASH270115C00180000", "current_drop_pct": 0.81, "early_entry_score": 0.696, "early_reclaim_pct": 72.2, "entry_ask": 8.7, "entry_bid": 8.25, "entry_mode": "early", "entry_option_price": 8.475, "hypothetical_budget": 44770.9, "hypothetical_contracts": 52, "matched_signals": 44, "option_liquidity_status": "ok", "option_open_interest": 13996.0, "option_spread_pct": 5.31, "option_volume": 28.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.679, "shadow_only": true, "success_rate": 88.64, "ticker": "DASH", "timing_score": 0.488, "top_candidates": [{"current_drop_pct": 0.81, "early_entry_score": 0.696, "early_reclaim_pct": 72.2, "matched_signals": 44, "recovery_stability_score": 0.679, "success_rate": 88.64, "ticker": "DASH", "timing_score": 0.488, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261203153004)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261203153004)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261203153004)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261203153004)

</details>
