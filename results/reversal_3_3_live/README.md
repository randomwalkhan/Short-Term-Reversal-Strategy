# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-01 16:00:04 EST`
Last processed slot: `manage_1600`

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
- Equity: `$99,109.80`
- Realized PnL: `$88,829.80`
- Unrealized PnL: `$280.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  PANW     option         option PANW270115C00400000       2026-12-01                   0     16     48840.0                 49120.0        30.52           30.7      398.49        397.77          bid_ask_mid                       30.7                bid_ask_mid                    True           280.0                   0.57         82.35               34              1.35         55.45           56.57                  76.09                3064.0          252.0               0.03                      ok
```

## Today's Closed Trades (2026-12-01)

```text
ticker asset_type execution_mode          instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct           exit_reason
  AMGN     option         option AMGN270115C00460000     20          2026-11-30         2026-12-01         25.7       23.13 -5140.0       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
    ZS           81.58               38            1.04              1.89        259.65                88.36         0.596          pass              0.495             68.9                           0.435               35.07              3.495                  ok            True                  False
  ROST           88.24               17            1.73              2.62        215.39                45.27         0.570          pass              0.382             19.5                           0.396               -4.59             -0.240                  ok            True                  False
  PANW           81.25               32            1.53              4.33        402.10                76.09         0.547          pass              0.429             64.7                           0.538               25.84              2.220                  ok            True                  False
  AAPL          100.00               23            0.85              2.11        353.10                28.25         0.543          pass              0.678             45.8                           0.580               -0.51              0.108                  ok            True                  False
   LIN           84.62               13            1.25              4.63        528.36                20.67         0.541          pass              0.312             38.4                           0.520                0.05              0.291                  ok            True                  False
  MDLZ          100.00               22            0.63              0.29         66.83                20.81         0.538          pass              0.679             48.5                           0.661               -1.48              0.060                  ok            True                  False
  CRWD           85.00               40            1.02              1.67        234.52                75.28         0.532          pass              0.611             74.7                           0.464                4.32             -0.147                  ok            True                  False
 CMCSA           95.45               22            1.11              0.20         25.51                28.00         0.520          pass              0.607             25.0                           0.296               -1.11              0.160                  ok            True                  False
  CTAS           95.45               22            0.73              1.16        225.30                18.74         0.509          pass              0.615             28.0                           0.371               -0.01              0.232                  ok            True                  False
  VRSK           81.25               32            0.80              1.13        202.77                36.86         0.502          pass              0.329             33.0                           0.289               -5.23             -0.215                  ok            True                  False
   TRI           78.57               14            1.92              1.45        107.16                59.09         0.619          pass              0.185             32.1                           0.471               -1.76              0.466                  ok           False                  False
  QCOM           86.96               46            0.08              0.10        170.69                75.72         0.568          pass              0.730             96.0                           0.692                1.23              0.616                  ok           False                  False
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

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261201160004)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261201160004)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261201160004)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261201160004)

</details>
