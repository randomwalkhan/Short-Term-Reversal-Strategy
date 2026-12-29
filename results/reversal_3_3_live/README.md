# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-29 15:05:06 EST`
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

- Cash: `$37,308.90`
- Equity: `$74,433.90`
- Realized PnL: `$64,488.90`
- Unrealized PnL: `$-55.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode         instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
   TXN     option         option TXN270129C00290000       2026-12-29                   0     22     37180.0                 37125.0         16.9          16.88       291.0        291.65          bid_ask_mid                      16.88                bid_ask_mid                    True           -55.0                  -0.15         88.46               26              1.42         51.18            50.0                  53.74                 148.0           85.0               0.14                      ok
```

## Today's Closed Trades (2026-12-29)

```text
ticker asset_type execution_mode          instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price    pnl  return_pct                  exit_reason
  CRWD     option         option CRWD270219C00260000     16          2026-12-28         2026-12-29       21.275        24.6 5320.0   15.628672 take_profit_day1_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  MCHP           80.65               31            0.97              0.46         67.84                66.05         0.623          pass              0.329             36.5                           0.387               18.92              1.905                  ok            True                  False
  NXPI           91.18               34            0.79              1.51        271.30                63.39         0.615          pass              0.689             56.3                           0.473               12.16              1.058                  ok            True                  False
   ADI           93.10               29            1.22              3.10        361.10                55.72         0.586          pass              0.598             21.2                           0.303                9.54              0.960                  ok            True                  False
  CHTR          100.00               35            0.98              1.27        184.96                59.09         0.585          pass              0.652              8.8                           0.146                5.24              0.682                  ok            True                  False
   TXN           89.66               29            1.20              2.48        294.13                53.74         0.581          pass              0.511             22.8                           0.448               11.38              1.154                  ok            True                  False
  QCOM           81.25               32            1.08              1.24        163.88                57.12         0.567          pass              0.299             20.6                           0.347                9.63              0.899                  ok            True                  False
   APP           94.59               37            0.95              3.33        497.63                60.48         0.561          pass              0.736             37.0                           0.386               14.44              1.651                  ok            True                  False
  TTWO           84.62               26            1.27              1.86        209.40                51.95         0.556          pass              0.380             31.6                           0.468               -1.24              0.175                  ok            True                  False
  VRSK           92.86               28            0.59              0.89        214.62                28.12         0.540          pass              0.604             28.9                           0.361                1.13              0.377                  ok            True                  False
  MSFT           86.11               36            0.55              1.78        462.97                38.13         0.521          pass              0.516             42.5                           0.547                7.71              1.049                  ok            True                  False
  SOXL           62.07               29            6.16              1.70         38.76               192.85         0.678          pass              0.220              8.5                           0.355               20.66              1.684                  ok           False                  False
  MPWR           70.00               30            1.57             15.87       1437.88                85.35         0.633          pass              0.258             20.5                           0.337               10.38              0.806                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                                                                                                                                                                              detail
2026-12-29T15:05:06.710195-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-29T15:00:05.891322-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-29T14:55:04.890912-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-29T14:50:06.104824-05:00       entry_1500                   entry {"allocated_cash": 37180.0, "asset_type": "option", "contract_symbol": "TXN270129C00290000", "contracts": 22, "early_entry_score": 0.417, "entry_mode": "regular", "entry_option_price": 16.9, "execution_mode": "option", "matched_signals": 26, "option_liquidity_status": "ok", "option_open_interest": 148.0, "option_spread_pct": 13.61, "option_volume": 85.0, "success_rate": 88.46, "ticker": "TXN", "timing_score": 0.584}
2026-12-29T14:50:06.104824-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                          {"early_entry_score": 0.705, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 83.0, "option_spread_pct": 5.78, "option_volume": 5.0, "reason": "no_trade_low_option_liquidity", "ticker": "CHTR", "timing_score": 0.585}
2026-12-29T14:50:06.104824-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                          {"early_entry_score": 0.657, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 37.0, "option_spread_pct": 8.96, "option_volume": 2.0, "reason": "no_trade_low_option_liquidity", "ticker": "NXPI", "timing_score": 0.604}
2026-12-29T14:50:06.104824-05:00       entry_1500          timing_overlay                                                                                                                                                                                                                                                                                                                        {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-29", "training_samples": 6101, "window": 5}
2026-12-29T11:33:45.619654-05:00 early_entry_1130      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-29T11:33:45.619654-05:00      manage_1130                    exit                                                                                                                                                                                                                                              {"asset_type": "option", "contract_symbol": "CRWD270219C00260000", "fill_price": 24.6, "pnl": 5320.0, "reason": "take_profit_day1_hit_at_scan", "return_pct": 15.63, "ticker": "CRWD"}
2026-12-29T11:17:11.536191-05:00 early_entry_1115      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261229150506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261229150506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261229150506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261229150506)

</details>
