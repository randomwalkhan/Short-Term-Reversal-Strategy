# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-30 12:10:05 EST`
Last processed slot: `manage_1200`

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
- Equity: `$71,188.90`
- Realized PnL: `$64,488.90`
- Unrealized PnL: `$-3,300.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode         instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
   TXN     option         option TXN270129C00290000       2026-12-29                   1     22     37180.0                 33880.0         16.9           15.4       291.0        289.17          bid_ask_mid                       15.4                bid_ask_mid                    True         -3300.0                  -8.88         88.46               26              1.42         51.18           49.38                  53.74                 148.0           85.0               0.14                      ok
```

## Today's Closed Trades (2026-12-30)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  DXCM           88.57               35            0.91              0.52         81.91                69.30         0.644          pass              0.522             20.7                           0.287                6.03              0.595                  ok            True                  False
  NXPI           91.89               37            0.60              1.13        268.65                63.35         0.592          pass              0.660             34.4                           0.337               10.70              0.634                  ok            True                  False
   KHC           90.00               10            1.50              0.26         24.53                26.94         0.571          pass              0.349              8.6                           0.246                2.66              0.543                  ok            True                  False
   PEP           90.91               11            1.24              1.23        141.32                21.20         0.563          pass              0.358              1.4                           0.157                1.99              0.388                  ok            True                  False
   LIN           86.67               15            0.85              3.03        510.66                17.18         0.552          pass              0.281              4.8                           0.193                4.05              0.512                  ok            True                  False
  CTAS           95.83               24            0.60              0.98        231.40                22.39         0.550          pass              0.604             18.4                           0.256                6.42              0.601                  ok            True                  False
   TXN           91.18               34            0.97              1.99        291.16                53.87         0.542          pass              0.574             20.7                           0.330               11.63              0.727                  ok            True                  False
  TTWO           87.88               33            0.85              1.25        208.29                50.17         0.542          pass              0.449             10.6                           0.201               -0.31              0.193                  ok            True                  False
   AEP           80.00               15            0.97              0.85        126.04                20.56         0.541          pass              0.116              9.6                           0.238                3.45              0.420                  ok            True                  False
   ADI           95.00               40            0.66              1.64        357.94                55.73         0.537          pass              0.771             39.0                           0.467               10.24              0.589                  ok            True                  False
  TMUS           83.33               18            1.31              1.57        170.93                29.73         0.533          pass              0.205              3.0                           0.112                8.66              1.106                  ok            True                  False
  QCOM           80.65               31            1.47              1.67        162.36                54.66         0.528          pass              0.234              8.1                           0.205               10.08              0.462                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-30T12:00:06.985993-05:00 early_entry_1200 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T11:55:04.061378-05:00 early_entry_1155 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T11:50:05.090379-05:00 early_entry_1150 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T11:45:05.145987-05:00 early_entry_1145 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T11:40:06.526111-05:00 early_entry_1140 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T11:35:06.105902-05:00 early_entry_1135 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T11:30:06.169256-05:00 early_entry_1130 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T11:25:06.064842-05:00 early_entry_1125 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T11:20:05.817552-05:00 early_entry_1120 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T11:15:05.202242-05:00 early_entry_1115 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261230121005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261230121005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261230121005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261230121005)

</details>
