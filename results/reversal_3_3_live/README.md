# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-21 15:40:05 EST`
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

- Cash: `$37,569.90`
- Equity: `$70,119.90`
- Realized PnL: `$59,879.90`
- Unrealized PnL: `$240.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode         instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
   TXN     option         option TXN270219C00285000       2026-12-21                   0     12     32310.0                 32550.0        26.92          27.12      295.99        296.24          bid_ask_mid                      27.12                bid_ask_mid                    True           240.0                   0.74          88.0               25               1.3         45.67           46.23                  85.65                 270.0           35.0               0.05                      ok
```

## Today's Closed Trades (2026-12-21)

```text
ticker asset_type execution_mode        instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price      pnl  return_pct           exit_reason
    MU     option         option MU270129C00800000      5          2026-12-18         2026-12-21       65.425     58.8825 -3271.25       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
   ADI           94.12               34            0.89              2.28        366.17               102.76         0.736          pass              0.789             59.5                           0.544                7.26              0.770                  ok            True                  False
   TXN           88.89               27            1.22              2.56        298.80                85.65         0.678          pass              0.569             50.2                           0.546                7.99              0.676                  ok            True                  False
  NXPI           82.35               17            2.31              4.42        271.69                79.05         0.648          pass              0.257             27.7                           0.264                3.90              0.524                  ok            True                  False
  AMGN          100.00               18            0.88              2.94        474.28                29.81         0.583          pass              0.578             22.2                           0.205               -2.06             -0.229                  ok            True                  False
  SNPS           80.00               30            1.46              4.91        478.77                67.30         0.561          pass              0.210              7.0                           0.206               18.49              1.426                  ok            True                  False
 CMCSA           92.31               26            1.11              0.21         26.53                40.94         0.540          pass              0.536             15.7                           0.175                4.63             -0.125                  ok            True                  False
  CTAS           90.48               21            0.74              1.17        223.99                23.00         0.524          pass              0.450             15.0                           0.156                1.22              0.067                  ok            True                  False
  CHTR           90.00               10            3.99              5.13        181.71                65.47         0.516          pass              0.371             17.7                           0.291               10.35              0.386                  ok            True                  False
  CDNS           84.21               38            0.73              1.65        323.62                57.87         0.513          pass              0.361              3.5                           0.281               10.97              0.827                  ok            True                  False
  SOXL           60.71               28            5.94              1.88         44.46               284.77         0.842          pass              0.307             34.4                           0.418               27.64              3.102                  ok           False                  False
  DRAM           66.67               36            0.52              0.15         41.89               119.20         0.716          pass              0.456             70.3                           0.632                5.51              0.618                  ok           False                  False
  MPWR           64.00               25            2.46             26.44       1526.34               117.48         0.680          pass              0.225             19.1                           0.221               14.73              1.652                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                                                                                                                                                                              detail
2026-12-21T15:10:06.430244-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-21T15:05:06.221187-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-21T15:00:05.774240-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-21T14:55:04.282944-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-21T14:50:06.302815-05:00       entry_1500                   entry {"allocated_cash": 32310.0, "asset_type": "option", "contract_symbol": "TXN270219C00285000", "contracts": 12, "early_entry_score": 0.522, "entry_mode": "regular", "entry_option_price": 26.925, "execution_mode": "option", "matched_signals": 25, "option_liquidity_status": "ok", "option_open_interest": 270.0, "option_spread_pct": 4.64, "option_volume": 35.0, "success_rate": 88.0, "ticker": "TXN", "timing_score": 0.684}
2026-12-21T14:50:06.302815-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                          {"early_entry_score": 0.823, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 18.0, "option_spread_pct": 10.71, "option_volume": 1.0, "reason": "no_trade_low_option_liquidity", "ticker": "ADI", "timing_score": 0.731}
2026-12-21T14:50:06.302815-05:00       entry_1500          timing_overlay                                                                                                                                                                                                                                                                                                                        {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-21", "training_samples": 6080, "window": 5}
2026-12-21T12:00:03.627302-05:00 early_entry_1200      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T11:55:06.371428-05:00 early_entry_1155      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T11:50:06.291087-05:00 early_entry_1150      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261221154005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261221154005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261221154005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261221154005)

</details>
