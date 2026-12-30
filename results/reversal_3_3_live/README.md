# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-30 15:33:30 EST`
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

- Cash: `$35,520.90`
- Equity: `$74,145.90`
- Realized PnL: `$60,770.90`
- Unrealized PnL: `$3,375.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode           instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
 CMCSA     option         option CMCSA270219C00027000       2026-12-30                   0    250     35250.0                 38625.0         1.41           1.54       27.34         27.39          bid_ask_mid                       1.54                bid_ask_mid                    True          3375.0                   9.57         94.12               34              0.62         30.96            35.4                  40.28                 630.0          257.0               0.04                      ok
```

## Today's Closed Trades (2026-12-30)

```text
ticker asset_type execution_mode         instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct           exit_reason
   TXN     option         option TXN270129C00290000     22          2026-12-29         2026-12-30         16.9       15.21 -3718.0       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  DXCM           88.89               36            0.82              0.47         81.93                69.30         0.644          pass              0.576             33.8                           0.471                6.12              0.599                  ok            True                  False
  NXPI           91.43               35            1.04              1.96        268.30                63.35         0.569          pass              0.633             34.7                           0.495               10.21              0.614                  ok            True                  False
  CTAS           92.86               14            1.20              1.95        230.98                22.39         0.562          pass              0.483             19.1                           0.370                5.77              0.574                  ok            True                  False
   ADI           93.33               30            1.24              3.12        357.30                55.73         0.550          pass              0.657             37.7                           0.537                9.59              0.562                  ok            True                  False
  ORLY           88.89               18            1.21              0.77         90.51                25.93         0.547          pass              0.365              6.8                           0.294                4.56              0.605                  ok            True                  False
   LIN           83.33               12            1.12              4.00        510.25                17.18         0.544          pass              0.165              2.9                           0.185                3.76              0.500                  ok            True                  False
   TXN           87.50               24            1.92              3.93        290.32                53.87         0.534          pass              0.445             32.7                           0.511               10.56              0.683                  ok            True                  False
  QCOM           80.65               31            1.43              1.64        162.38                54.66         0.529          pass              0.320             36.7                           0.527               10.11              0.463                  ok            True                  False
  TTWO           84.00               25            1.67              2.44        207.77                50.17         0.529          pass              0.314             18.3                           0.451               -1.13              0.155                  ok            True                  False
  CPRT           93.10               29            1.09              0.26         33.98                43.44         0.522          pass              0.536              2.6                           0.254                3.02              0.496                  ok            True                  False
  AMGN          100.00               24            0.78              2.61        475.47                20.59         0.515          pass              0.595             16.7                           0.344                1.89              0.187                  ok            True                  False
  GILD           92.86               28            0.81              0.94        165.49                26.78         0.514          pass              0.528              4.6                           0.196                6.55              0.831                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                                                                                                                                                                                  detail
2026-12-30T14:54:31.977543-05:00       entry_1500                   entry {"allocated_cash": 35250.0, "asset_type": "option", "contract_symbol": "CMCSA270219C00027000", "contracts": 250, "early_entry_score": 0.737, "entry_mode": "regular", "entry_option_price": 1.41, "execution_mode": "option", "matched_signals": 34, "option_liquidity_status": "ok", "option_open_interest": 630.0, "option_spread_pct": 4.26, "option_volume": 257.0, "success_rate": 94.12, "ticker": "CMCSA", "timing_score": 0.55}
2026-12-30T14:54:31.977543-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                              {"early_entry_score": 0.248, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 17.0, "option_spread_pct": 6.94, "option_volume": 2.0, "reason": "no_trade_low_option_liquidity", "ticker": "TTWO", "timing_score": 0.551}
2026-12-30T14:54:31.977543-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                                         {"early_entry_score": 0.376, "option_liquidity_status": "low_open_interest", "option_open_interest": 68.0, "option_spread_pct": 2.06, "option_volume": 24.0, "reason": "no_trade_low_option_liquidity", "ticker": "WDC", "timing_score": 0.582}
2026-12-30T14:54:31.977543-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                                               {"early_entry_score": 0.685, "option_liquidity_status": "low_volume", "option_open_interest": 218.0, "option_spread_pct": 12.6, "option_volume": 2.0, "reason": "no_trade_low_option_liquidity", "ticker": "CHTR", "timing_score": 0.582}
2026-12-30T14:54:31.977543-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                             {"early_entry_score": 0.561, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 37.0, "option_spread_pct": 11.32, "option_volume": 2.0, "reason": "no_trade_low_option_liquidity", "ticker": "NXPI", "timing_score": 0.587}
2026-12-30T14:54:31.977543-05:00       entry_1500          timing_overlay                                                                                                                                                                                                                                                                                                                            {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-30", "training_samples": 6097, "window": 5}
2026-12-30T13:32:30.160266-05:00      manage_1330                    exit                                                                                                                                                                                                                                                         {"asset_type": "option", "contract_symbol": "TXN270129C00290000", "fill_price": 15.21, "pnl": -3718.0, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "TXN"}
2026-12-30T12:00:06.985993-05:00 early_entry_1200      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T11:55:04.061378-05:00 early_entry_1155      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T11:50:05.090379-05:00 early_entry_1150      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261230153330)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261230153330)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261230153330)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261230153330)

</details>
