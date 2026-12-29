# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-29 15:45:05 EST`
Last processed slot: `manual`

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
- Equity: `$74,928.90`
- Realized PnL: `$64,488.90`
- Unrealized PnL: `$440.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode         instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
   TXN     option         option TXN270129C00290000       2026-12-29                   0     22     37180.0                 37620.0         16.9           17.1       291.0         291.2          bid_ask_mid                       17.1                bid_ask_mid                    True           440.0                   1.18         88.46               26              1.42         51.18           50.67                  53.74                 148.0           85.0               0.14                      ok
```

## Today's Closed Trades (2026-12-29)

```text
ticker asset_type execution_mode          instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price    pnl  return_pct                  exit_reason
  CRWD     option         option CRWD270219C00260000     16          2026-12-28         2026-12-29       21.275        24.6 5320.0   15.628672 take_profit_day1_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  NXPI           90.00               30            1.13              2.16        271.02                63.39         0.617          pass              0.575             37.6                           0.365               11.77              1.042                  ok            True                  False
   TXN           88.46               26            1.35              2.79        293.99                53.74         0.588          pass              0.430             13.0                           0.351               11.21              1.147                  ok            True                  False
   ADI           93.10               29            1.26              3.18        361.07                55.72         0.584          pass              0.592             19.0                           0.318                9.50              0.958                  ok            True                  False
   APP           94.59               37            0.92              3.22        497.68                60.48         0.563          pass              0.743             39.2                           0.400               14.48              1.653                  ok            True                  False
  CHTR          100.00               32            1.63              2.12        184.60                59.09         0.557          pass              0.653             16.7                           0.255                4.54              0.652                  ok            True                  False
  QCOM           81.25               32            1.27              1.46        163.78                57.12         0.554          pass              0.254              6.3                           0.275                9.42              0.890                  ok            True                  False
  TTWO           86.21               29            1.07              1.58        209.52                51.95         0.553          pass              0.474             42.2                           0.670               -1.05              0.184                  ok            True                  False
  SOXL           62.07               29            6.38              1.76         38.73               192.85         0.666          pass              0.209              5.2                           0.286               20.38              1.673                  ok           False                  False
  DXCM           88.64               44            0.07              0.04         81.74                70.14         0.652          pass              0.747             84.0                           0.566                5.36              0.633                  ok           False                  False
  MPWR           70.00               30            1.63             16.51       1437.60                85.35         0.629          pass              0.248             17.3                           0.299               10.31              0.804                  ok           False                  False
  MCHP           76.92               26            1.37              0.65         67.76                66.05         0.624          pass              0.199             10.1                           0.150               18.43              1.887                  ok           False                  False
   STX           71.43               42            0.38              1.63        605.81                85.11         0.618          pass              0.454             64.2                           0.351               15.07              1.321                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                                                                                                                                                                              detail
2026-12-29T15:10:04.894132-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-29T15:05:06.710195-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-29T15:00:05.891322-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-29T14:55:04.890912-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-29T14:50:06.104824-05:00       entry_1500                   entry {"allocated_cash": 37180.0, "asset_type": "option", "contract_symbol": "TXN270129C00290000", "contracts": 22, "early_entry_score": 0.417, "entry_mode": "regular", "entry_option_price": 16.9, "execution_mode": "option", "matched_signals": 26, "option_liquidity_status": "ok", "option_open_interest": 148.0, "option_spread_pct": 13.61, "option_volume": 85.0, "success_rate": 88.46, "ticker": "TXN", "timing_score": 0.584}
2026-12-29T14:50:06.104824-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                          {"early_entry_score": 0.705, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 83.0, "option_spread_pct": 5.78, "option_volume": 5.0, "reason": "no_trade_low_option_liquidity", "ticker": "CHTR", "timing_score": 0.585}
2026-12-29T14:50:06.104824-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                          {"early_entry_score": 0.657, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 37.0, "option_spread_pct": 8.96, "option_volume": 2.0, "reason": "no_trade_low_option_liquidity", "ticker": "NXPI", "timing_score": 0.604}
2026-12-29T14:50:06.104824-05:00       entry_1500          timing_overlay                                                                                                                                                                                                                                                                                                                        {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-29", "training_samples": 6101, "window": 5}
2026-12-29T11:33:45.619654-05:00 early_entry_1130      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-29T11:33:45.619654-05:00      manage_1130                    exit                                                                                                                                                                                                                                              {"asset_type": "option", "contract_symbol": "CRWD270219C00260000", "fill_price": 24.6, "pnl": 5320.0, "reason": "take_profit_day1_hit_at_scan", "return_pct": 15.63, "ticker": "CRWD"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261229154505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261229154505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261229154505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261229154505)

</details>
