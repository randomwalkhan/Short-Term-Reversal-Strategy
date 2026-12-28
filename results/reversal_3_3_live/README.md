# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-28 15:45:01 EST`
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

- Cash: `$35,128.90`
- Equity: `$69,168.90`
- Realized PnL: `$59,168.90`
- Unrealized PnL: `$0.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  CRWD     option         option CRWD270219C00260000       2026-12-28                   0     16     34040.0                 34040.0        21.28          21.28      258.27        258.38          bid_ask_mid                      21.28                bid_ask_mid                    True             0.0                    0.0          80.0               40              0.53         55.74           55.61                  74.31                1499.0          146.0               0.04                      ok
```

## Today's Closed Trades (2026-12-28)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  CRWD           80.00               40            0.51              0.93        259.24                74.31         0.621          pass              0.505             80.8                           0.679               11.63              1.457                  ok            True                  False
  PANW           82.05               39            0.52              1.81        500.18                65.08         0.598          pass              0.530             73.9                           0.450               13.31              1.651                  ok            True                  False
  QCOM           84.38               32            1.01              1.16        164.36                61.61         0.580          pass              0.473             50.6                           0.600                4.85              0.956                  ok            True                  False
   APP           94.29               35            1.18              4.18        503.86                61.43         0.558          pass              0.772             56.3                           0.595               11.40              1.719                  ok            True                  False
  TMUS           83.33               18            1.27              1.53        172.23                30.67         0.539          pass              0.200              1.4                           0.173                7.85              1.143                  ok            True                  False
  MSFT           86.11               36            0.51              1.67        465.92                38.24         0.537          pass              0.562             57.3                           0.386                5.53              0.983                  ok            True                  False
  SOXL           65.79               38            0.01              0.00         38.77               198.16         0.885          pass              0.575             99.8                           0.764               14.93              2.345                  ok           False                  False
  PCAR          100.00               13            0.18              0.13        107.47                29.92         0.680          pass              0.713             75.2                           0.478                2.04              0.401                  ok           False                  False
   STX           71.43               42            0.14              0.60        600.77                88.40         0.642          pass              0.554             96.6                           0.684               17.94              1.752                  ok           False                  False
  MPWR           72.97               37            0.44              4.44       1433.37                87.22         0.641          pass              0.500             85.3                           0.670                4.97              0.994                  ok           False                  False
    ZS           80.95               42            0.24              0.49        289.21                75.75         0.635          pass              0.557             89.4                           0.713               11.92              1.472                  ok           False                  False
  UPRO           72.41               29            0.81              0.72        126.51                63.71         0.629          pass              0.377             62.4                           0.615               14.64              2.122                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                                                                                                                                                                                detail
2026-12-28T15:10:04.512654-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                       {"reason": "already_processed"}
2026-12-28T15:05:06.528822-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                       {"reason": "already_processed"}
2026-12-28T15:00:04.613307-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                       {"reason": "already_processed"}
2026-12-28T14:55:05.483211-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                       {"reason": "already_processed"}
2026-12-28T14:50:05.511263-05:00       entry_1500                   entry {"allocated_cash": 34040.0, "asset_type": "option", "contract_symbol": "CRWD270219C00260000", "contracts": 16, "early_entry_score": 0.502, "entry_mode": "regular", "entry_option_price": 21.275, "execution_mode": "option", "matched_signals": 40, "option_liquidity_status": "ok", "option_open_interest": 1499.0, "option_spread_pct": 4.0, "option_volume": 146.0, "success_rate": 80.0, "ticker": "CRWD", "timing_score": 0.62}
2026-12-28T14:50:05.511263-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                                              {"early_entry_score": 0.524, "option_liquidity_status": "low_volume", "option_open_interest": 110.0, "option_spread_pct": 7.54, "option_volume": 3.0, "reason": "no_trade_low_option_liquidity", "ticker": "WDC", "timing_score": 0.628}
2026-12-28T14:50:05.511263-05:00       entry_1500          timing_overlay                                                                                                                                                                                                                                                                                                                          {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-28", "training_samples": 6101, "window": 5}
2026-12-28T12:00:05.366292-05:00 early_entry_1200      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T11:55:06.371538-05:00 early_entry_1155      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T11:50:04.392383-05:00 early_entry_1150      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261228154501)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261228154501)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261228154501)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261228154501)

</details>
