# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-22 15:00:06 EST`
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
- Equity: `$66,808.90`
- Realized PnL: `$56,648.90`
- Unrealized PnL: `$160.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  QCOM     option         option QCOM270219C00150000       2026-12-22                   0     16     32640.0                 32800.0         20.4           20.5      162.15        161.77          bid_ask_mid                       20.5                bid_ask_mid                    True           160.0                   0.49         80.77               26              1.82          53.8           54.76                  70.59                1040.0           21.0               0.04                      ok
```

## Today's Closed Trades (2026-12-22)

```text
ticker asset_type execution_mode         instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct           exit_reason
   TXN     option         option TXN270219C00285000     12          2026-12-21         2026-12-22       26.925     24.2325 -3231.0       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day      trend_health_status  call_candidate  early_entry_candidate
   ADI           86.67               15            3.08              7.93        364.82                97.60         0.685          pass              0.392             37.4                           0.508                5.53              0.944                       ok            True                  False
  CHTR          100.00               40            0.57              0.70        174.62                67.33         0.546          pass              0.867             71.0                           0.476               -2.51             -0.158                       ok            True                  False
  AMGN          100.00               24            0.69              2.27        469.16                30.27         0.539          pass              0.598             16.9                           0.366               -2.96             -0.221                       ok            True                  False
   CEG           85.00               40            0.77              1.51        280.08                56.87         0.526          pass              0.572             62.0                           0.497               16.01              2.019                       ok            True                  False
   TXN           78.57               14            3.15              6.59        296.21                79.98         0.592          pass              0.200             38.0                           0.511                4.87              0.821                       ok           False                  False
    ZS           76.47               34            1.39              2.79        285.00                92.53         0.586          pass              0.338             39.8                           0.297               -1.79              0.388 downtrend_blocked_streak           False                  False
  PANW           82.50               40            0.25              0.85        492.90                65.12         0.581          pass              0.587             87.5                           0.568                4.44              0.926                       ok           False                  False
  CRWD           78.95               38            1.21              2.17        255.19                82.90         0.565          pass              0.399             52.1                           0.371               -1.64              0.401 downtrend_blocked_streak           False                  False
  QCOM           76.19               21            2.05              2.37        164.14                70.59         0.560          pass              0.293             54.6                           0.700                3.24              0.717                       ok           False                  False
  INSM           89.13               46            0.00              0.00        170.12                49.72         0.558          pass              0.769             90.0                           0.448               -0.38             -0.021                       ok           False                  False
  NXPI           78.57               14            3.43              6.55        269.55                74.39         0.557          pass              0.191             36.3                           0.590                3.52              0.718                       ok           False                  False
  UPRO           70.37               27            1.79              1.55        122.58                77.43         0.555          pass              0.282             37.6                           0.389                0.92              0.506                       ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                                                                                                                                                                                detail
2026-12-22T15:00:06.056579-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                       {"reason": "already_processed"}
2026-12-22T14:55:06.194893-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                       {"reason": "already_processed"}
2026-12-22T14:50:04.317757-05:00       entry_1500                   entry {"allocated_cash": 32640.0, "asset_type": "option", "contract_symbol": "QCOM270219C00150000", "contracts": 16, "early_entry_score": 0.361, "entry_mode": "regular", "entry_option_price": 20.4, "execution_mode": "option", "matched_signals": 26, "option_liquidity_status": "ok", "option_open_interest": 1040.0, "option_spread_pct": 4.41, "option_volume": 21.0, "success_rate": 80.77, "ticker": "QCOM", "timing_score": 0.548}
2026-12-22T14:50:04.317757-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                              {"early_entry_score": 0.402, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 1.0, "option_spread_pct": 2.78, "option_volume": 6.0, "reason": "no_trade_low_option_liquidity", "ticker": "ADI", "timing_score": 0.693}
2026-12-22T14:50:04.317757-05:00       entry_1500          timing_overlay                                                                                                                                                                                                                                                                                                                          {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-22", "training_samples": 6077, "window": 5}
2026-12-22T12:00:06.408022-05:00 early_entry_1200      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T11:55:05.798758-05:00 early_entry_1155      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T11:50:05.357767-05:00 early_entry_1150      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T11:45:04.165960-05:00 early_entry_1145      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T11:40:06.254770-05:00 early_entry_1140      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261222150006)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261222150006)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261222150006)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261222150006)

</details>
