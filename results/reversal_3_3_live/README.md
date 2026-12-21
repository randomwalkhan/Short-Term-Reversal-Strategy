# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-21 15:05:06 EST`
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

- Cash: `$37,569.90`
- Equity: `$69,879.90`
- Realized PnL: `$59,879.90`
- Unrealized PnL: `$0.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode         instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
   TXN     option         option TXN270219C00285000       2026-12-21                   0     12     32310.0                 32310.0        26.92          26.92      295.99        296.15          bid_ask_mid                      26.92                bid_ask_mid                    True             0.0                    0.0          88.0               25               1.3         45.67            45.6                  85.65                 270.0           35.0               0.05                      ok
```

## Today's Closed Trades (2026-12-21)

```text
ticker asset_type execution_mode        instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price      pnl  return_pct           exit_reason
    MU     option         option MU270129C00800000      5          2026-12-18         2026-12-21       65.425     58.8825 -3271.25       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
   ADI           94.29               35            0.84              2.17        366.22               102.76         0.734          pass              0.805             61.4                           0.674                7.31              0.772                  ok            True                   True
   TXN           88.46               26            1.25              2.63        298.77                85.65         0.681          pass              0.547             49.0                           0.625                7.96              0.674                  ok            True                  False
  NXPI           83.33               18            2.10              4.01        271.87                79.05         0.655          pass              0.311             34.4                           0.374                4.13              0.534                  ok            True                  False
  SNPS           83.33               36            0.86              2.90        479.64                67.30         0.567          pass              0.366             15.7                           0.115               19.21              1.453                  ok            True                  False
   PEP           90.00               10            1.12              1.10        138.90                20.81         0.560          pass              0.458             45.3                           0.601                0.11              0.114                  ok            True                  False
  AMGN          100.00               25            0.57              1.89        474.73                29.81         0.558          pass              0.705             49.8                           0.554               -1.75             -0.214                  ok            True                  False
 CMCSA           93.33               30            0.73              0.14         26.56                40.94         0.541          pass              0.641             32.8                           0.306                5.03             -0.108                  ok            True                  False
  CHTR           90.00               10            3.81              4.90        181.81                65.47         0.531          pass              0.351             10.5                           0.344               10.55              0.395                  ok            True                  False
  SOXL           60.71               28            6.74              2.13         44.36               284.77         0.816          pass              0.278             25.6                           0.331               26.56              3.063                  ok           False                  False
  NVDA           66.67               39            0.45              0.45        141.03               133.93         0.758          pass              0.383             37.9                           0.387                7.42              0.635                  ok           False                  False
  DRAM           66.67               36            0.57              0.17         41.89               119.20         0.714          pass              0.447             67.6                           0.643                5.46              0.616                  ok           False                  False
  MPWR           66.67               27            2.22             23.88       1527.44               117.48         0.684          pass              0.262             26.9                           0.394               15.01              1.663                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                                                                                                                                                                              detail
2026-12-21T15:05:06.221187-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-21T15:00:05.774240-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-21T14:55:04.282944-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-21T14:50:06.302815-05:00       entry_1500                   entry {"allocated_cash": 32310.0, "asset_type": "option", "contract_symbol": "TXN270219C00285000", "contracts": 12, "early_entry_score": 0.522, "entry_mode": "regular", "entry_option_price": 26.925, "execution_mode": "option", "matched_signals": 25, "option_liquidity_status": "ok", "option_open_interest": 270.0, "option_spread_pct": 4.64, "option_volume": 35.0, "success_rate": 88.0, "ticker": "TXN", "timing_score": 0.684}
2026-12-21T14:50:06.302815-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                          {"early_entry_score": 0.823, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 18.0, "option_spread_pct": 10.71, "option_volume": 1.0, "reason": "no_trade_low_option_liquidity", "ticker": "ADI", "timing_score": 0.731}
2026-12-21T14:50:06.302815-05:00       entry_1500          timing_overlay                                                                                                                                                                                                                                                                                                                        {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-21", "training_samples": 6080, "window": 5}
2026-12-21T12:00:03.627302-05:00 early_entry_1200      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T11:55:06.371428-05:00 early_entry_1155      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T11:50:06.291087-05:00 early_entry_1150      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T11:45:06.635622-05:00 early_entry_1145      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261221150506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261221150506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261221150506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261221150506)

</details>
