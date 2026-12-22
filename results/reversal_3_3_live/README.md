# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-22 15:05:04 EST`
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
- Equity: `$67,128.90`
- Realized PnL: `$56,648.90`
- Unrealized PnL: `$480.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  QCOM     option         option QCOM270219C00150000       2026-12-22                   0     16     32640.0                 33120.0         20.4           20.7      162.15        162.11          bid_ask_mid                       20.7                bid_ask_mid                    True           480.0                   1.47         80.77               26              1.82          53.8           54.83                  70.59                1040.0           21.0               0.04                      ok
```

## Today's Closed Trades (2026-12-22)

```text
ticker asset_type execution_mode         instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct           exit_reason
   TXN     option         option TXN270219C00285000     12          2026-12-21         2026-12-22       26.925     24.2325 -3231.0       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day      trend_health_status  call_candidate  early_entry_candidate
   ADI           86.67               15            2.94              7.57        364.98                97.60         0.692          pass              0.401             40.3                           0.516                5.68              0.951                       ok            True                  False
  CHTR          100.00               37            0.71              0.87        174.55                67.33         0.557          pass              0.828             64.2                           0.413               -2.64             -0.164                       ok            True                  False
  QCOM           80.77               26            1.82              2.11        164.25                70.59         0.548          pass              0.361             59.5                           0.717                3.47              0.727                       ok            True                  False
  AMGN          100.00               24            0.68              2.25        469.16                30.27         0.539          pass              0.600             17.6                           0.396               -2.95             -0.221                       ok            True                  False
   CEG           85.00               40            0.72              1.42        280.12                56.87         0.529          pass              0.579             64.4                           0.503               16.07              2.021                       ok            True                  False
   APP           90.91               44            0.54              1.87        495.36                64.58         0.519          pass              0.717             57.9                           0.348               13.87              1.405                       ok            True                  False
  DXCM           88.89               45            0.05              0.03         80.28                72.09         0.613          pass              0.748             83.3                           0.483                2.82              0.393                       ok           False                  False
   TXN           78.57               14            2.95              6.17        296.39                79.98         0.604          pass              0.213             42.0                           0.529                5.09              0.830                       ok           False                  False
    ZS           76.47               34            1.36              2.72        285.03                92.53         0.588          pass              0.343             41.3                           0.398               -1.76              0.389 downtrend_blocked_streak           False                  False
  PANW           82.05               39            0.36              1.25        492.72                65.12         0.580          pass              0.550             81.5                           0.549                4.32              0.920                       ok           False                  False
  NXPI           78.57               14            3.21              6.12        269.73                74.39         0.570          pass              0.205             40.4                           0.610                3.76              0.728                       ok           False                  False
  CRWD           78.95               38            1.21              2.17        255.19                82.90         0.565          pass              0.399             52.1                           0.342               -1.64              0.401 downtrend_blocked_streak           False                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                                                                                                                                                                                detail
2026-12-22T15:05:04.429585-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                       {"reason": "already_processed"}
2026-12-22T15:00:06.056579-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                       {"reason": "already_processed"}
2026-12-22T14:55:06.194893-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                       {"reason": "already_processed"}
2026-12-22T14:50:04.317757-05:00       entry_1500                   entry {"allocated_cash": 32640.0, "asset_type": "option", "contract_symbol": "QCOM270219C00150000", "contracts": 16, "early_entry_score": 0.361, "entry_mode": "regular", "entry_option_price": 20.4, "execution_mode": "option", "matched_signals": 26, "option_liquidity_status": "ok", "option_open_interest": 1040.0, "option_spread_pct": 4.41, "option_volume": 21.0, "success_rate": 80.77, "ticker": "QCOM", "timing_score": 0.548}
2026-12-22T14:50:04.317757-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                              {"early_entry_score": 0.402, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 1.0, "option_spread_pct": 2.78, "option_volume": 6.0, "reason": "no_trade_low_option_liquidity", "ticker": "ADI", "timing_score": 0.693}
2026-12-22T14:50:04.317757-05:00       entry_1500          timing_overlay                                                                                                                                                                                                                                                                                                                          {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-22", "training_samples": 6077, "window": 5}
2026-12-22T12:00:06.408022-05:00 early_entry_1200      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T11:55:05.798758-05:00 early_entry_1155      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T11:50:05.357767-05:00 early_entry_1150      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T11:45:04.165960-05:00 early_entry_1145      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261222150504)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261222150504)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261222150504)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261222150504)

</details>
