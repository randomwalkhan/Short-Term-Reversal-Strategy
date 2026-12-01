# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-01 15:30:03 EST`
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

- Cash: `$49,989.80`
- Equity: `$99,229.80`
- Realized PnL: `$88,829.80`
- Unrealized PnL: `$400.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  PANW     option         option PANW270115C00400000       2026-12-01                   0     16     48840.0                 49240.0        30.52          30.78      398.49        399.01          bid_ask_mid                      30.78                bid_ask_mid                    True           400.0                   0.82         82.35               34              1.35         55.45           55.43                  76.09                3064.0          252.0               0.03                      ok
```

## Today's Closed Trades (2026-12-01)

```text
ticker asset_type execution_mode          instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct           exit_reason
  AMGN     option         option AMGN270115C00460000     20          2026-11-30         2026-12-01         25.7       23.13 -5140.0       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
   TRI           82.35               17            1.77              1.34        107.21                59.09         0.613          pass              0.283             37.4                           0.587               -1.62              0.473                  ok            True                  False
    ZS           82.93               41            0.87              1.58        259.78                88.36         0.589          pass              0.559             74.0                           0.456               35.30              3.503                  ok            True                  False
  ROST           86.67               15            1.91              2.89        215.27                45.27         0.570          pass              0.302             11.2                           0.315               -4.76             -0.248                  ok            True                  False
   LIN           83.33               12            1.28              4.76        528.30                20.67         0.544          pass              0.266             36.6                           0.533                0.02              0.289                  ok            True                  False
  PANW           83.33               36            1.23              3.48        402.47                76.09         0.542          pass              0.531             71.6                           0.617               26.23              2.234                  ok            True                  False
  AAPL          100.00               23            0.88              2.17        353.07                28.25         0.541          pass              0.673             44.1                           0.472               -0.53              0.107                  ok            True                  False
  CRWD           85.00               40            0.90              1.48        234.60                75.28         0.539          pass              0.620             77.6                           0.469                4.44             -0.142                  ok            True                  False
  MDLZ          100.00               21            0.91              0.43         66.78                20.81         0.527          pass              0.601             25.2                           0.393               -1.76              0.047                  ok            True                  False
  ORLY          100.00               11            1.73              1.15         94.11                20.56         0.523          pass              0.492             11.1                           0.300                0.28              0.276                  ok            True                  False
 CMCSA           95.83               24            0.94              0.17         25.53                28.00         0.518          pass              0.656             36.8                           0.346               -0.94              0.168                  ok            True                  False
   PEP           83.33               24            0.99              0.98        141.77                26.78         0.511          pass              0.331             32.6                           0.421               -3.85             -0.045                  ok            True                  False
  CTAS           95.45               22            0.74              1.18        225.30                18.74         0.508          pass              0.612             27.0                           0.437               -0.02              0.232                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                                                                                                                                                                                   detail
2026-12-01T15:10:06.166605-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                          {"reason": "already_processed"}
2026-12-01T15:05:05.584966-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                          {"reason": "already_processed"}
2026-12-01T15:00:05.127825-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                          {"reason": "already_processed"}
2026-12-01T14:55:06.108772-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                          {"reason": "already_processed"}
2026-12-01T14:50:06.640159-05:00       entry_1500                   entry {"allocated_cash": 48840.0, "asset_type": "option", "contract_symbol": "PANW270115C00400000", "contracts": 16, "early_entry_score": 0.484, "entry_mode": "regular", "entry_option_price": 30.525, "execution_mode": "option", "matched_signals": 34, "option_liquidity_status": "ok", "option_open_interest": 3064.0, "option_spread_pct": 3.11, "option_volume": 252.0, "success_rate": 82.35, "ticker": "PANW", "timing_score": 0.546}
2026-12-01T14:50:06.640159-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                                               {"early_entry_score": 0.305, "option_liquidity_status": "low_volume", "option_open_interest": 191.0, "option_spread_pct": 13.59, "option_volume": 1.0, "reason": "no_trade_low_option_liquidity", "ticker": "ROST", "timing_score": 0.571}
2026-12-01T14:50:06.640159-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                   {"early_entry_score": 0.199, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 12.0, "option_spread_pct": 17.39, "option_volume": 1.0, "reason": "no_trade_low_option_liquidity", "ticker": "TRI", "timing_score": 0.618}
2026-12-01T14:50:06.640159-05:00       entry_1500          timing_overlay                                                                                                                                                                                                                                                                                                                             {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-01", "training_samples": 6208, "window": 5}
2026-12-01T12:00:06.244907-05:00 early_entry_1200      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T11:55:04.875927-05:00 early_entry_1155      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                    {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261201153003)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261201153003)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261201153003)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261201153003)

</details>
