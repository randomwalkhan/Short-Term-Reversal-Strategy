# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-30 12:15:06 EST`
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
- Equity: `$71,188.90`
- Realized PnL: `$64,488.90`
- Unrealized PnL: `$-3,300.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode         instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
   TXN     option         option TXN270129C00290000       2026-12-29                   1     22     37180.0                 33880.0         16.9           15.4       291.0        289.46          bid_ask_mid                       15.4                bid_ask_mid                    True         -3300.0                  -8.88         88.46               26              1.42         51.18           48.83                  53.74                 148.0           85.0               0.14                      ok
```

## Today's Closed Trades (2026-12-30)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  DXCM           88.57               35            0.91              0.52         81.91                69.30         0.644          pass              0.521             20.3                           0.322                6.02              0.595                  ok            True                  False
  NXPI           92.31               39            0.54              1.01        268.71                63.35         0.584          pass              0.704             41.3                           0.404               10.77              0.637                  ok            True                  False
  TTWO           86.21               29            0.94              1.38        208.23                50.17         0.558          pass              0.374              8.8                           0.250               -0.40              0.188                  ok            True                  False
 CMCSA           94.12               34            0.58              0.11         27.46                40.28         0.557          pass              0.592              0.0                           0.134                6.05              0.814                  ok            True                  False
   TXN           91.18               34            0.87              1.79        291.24                53.87         0.549          pass              0.599             28.8                           0.417               11.74              0.732                  ok            True                  False
  CTAS           95.83               24            0.68              1.10        231.35                22.39         0.545          pass              0.572              8.2                           0.197                6.34              0.598                  ok            True                  False
   LIN           86.67               15            0.93              3.33        510.53                17.18         0.545          pass              0.266              0.0                           0.208                3.96              0.508                  ok            True                  False
   ADI           94.87               39            0.67              1.67        357.92                55.73         0.542          pass              0.758             37.9                           0.483               10.23              0.589                  ok            True                  False
  TMUS           80.00               15            1.46              1.76        170.85                29.73         0.537          pass              0.087              0.0                           0.164                8.49              1.099                  ok            True                  False
  QCOM           80.65               31            1.38              1.57        162.41                54.66         0.534          pass              0.251             13.5                           0.291               10.17              0.466                  ok            True                  False
  ORLY           93.33               30            0.66              0.42         90.66                25.93         0.518          pass              0.635             31.4                           0.343                5.14              0.630                  ok            True                  False
   HON           88.89               27            0.93              1.54        235.52                28.10         0.518          pass              0.402              0.0                           0.247                7.69              0.891                  ok            True                  False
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

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261230121506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261230121506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261230121506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261230121506)

</details>
