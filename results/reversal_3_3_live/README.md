# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-30 10:30:05 EST`
Last processed slot: `manage_1030`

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
- Equity: `$73,828.90`
- Realized PnL: `$64,488.90`
- Unrealized PnL: `$-660.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode         instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
   TXN     option         option TXN270129C00290000       2026-12-29                   1     22     37180.0                 36520.0         16.9           16.6       291.0        290.02          bid_ask_mid                       16.6                bid_ask_mid                    True          -660.0                  -1.78         88.46               26              1.42         51.18           52.18                  53.74                 148.0           85.0               0.14                      ok
```

## Today's Closed Trades (2026-12-30)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  DXCM           90.24               41            0.52              0.30         82.00                69.30         0.639          pass              0.632             31.7                           0.297                6.44              0.613                  ok            True                  False
  MCHP           80.65               31            1.05              0.50         67.16                65.85         0.608          pass              0.218              0.0                           0.163               17.44              1.482                  ok            True                  False
   KHC           93.33               15            0.98              0.17         24.57                26.94         0.583          pass              0.451              1.2                           0.050                3.21              0.567                  ok            True                  False
   PEP           92.31               13            1.11              1.11        141.38                21.20         0.562          pass              0.404              0.0                           0.222                2.12              0.393                  ok            True                  False
  QCOM           81.58               38            0.53              0.61        162.82                54.66         0.559          pass              0.321             12.1                           0.167               11.12              0.505                  ok            True                  False
   TXN           91.67               36            0.68              1.39        291.41                53.87         0.555          pass              0.540              0.0                           0.199               11.96              0.741                  ok            True                  False
  CTAS           96.00               25            0.54              0.87        231.45                22.39         0.549          pass              0.636             26.9                           0.317                6.48              0.604                  ok            True                  False
   AEP           85.71               21            0.58              0.51        126.19                20.56         0.543          pass              0.280              0.0                           0.096                3.85              0.438                  ok            True                  False
   LIN           86.96               23            0.60              2.14        511.04                17.18         0.524          pass              0.325              0.0                           0.214                4.31              0.524                  ok            True                  False
   BKR           82.14               28            0.98              0.34         49.00                34.33         0.524          pass              0.230              0.0                           0.185               11.55              1.102                  ok            True                  False
  ORLY           93.33               30            0.77              0.49         90.63                25.93         0.510          pass              0.593             17.7                           0.285                5.02              0.625                  ok            True                  False
  META           81.48               27            1.29              6.54        719.27                37.43         0.500          pass              0.235             10.8                           0.284                8.36              0.762                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-30T10:30:05.095660-05:00 early_entry_1030 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T10:25:06.121470-05:00 early_entry_1025 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T10:20:06.311666-05:00 early_entry_1020 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T10:15:04.992018-05:00 early_entry_1015 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T10:10:06.139132-05:00 early_entry_1010 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T10:05:06.142528-05:00 early_entry_1005 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T10:00:06.105676-05:00 early_entry_1000 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T00:00:05.969072-05:00     data_refresh       data_refresh                                             {'saved': 91, 'empty': 2}
2026-12-29T15:10:04.894132-05:00       entry_1500       slot_skipped                                       {"reason": "already_processed"}
2026-12-29T15:05:06.710195-05:00       entry_1500       slot_skipped                                       {"reason": "already_processed"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261230103005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261230103005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261230103005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261230103005)

</details>
