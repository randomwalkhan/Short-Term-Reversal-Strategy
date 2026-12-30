# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-30 10:35:16 EST`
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
- Equity: `$72,068.90`
- Realized PnL: `$64,488.90`
- Unrealized PnL: `$-2,420.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode         instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
   TXN     option         option TXN270129C00290000       2026-12-29                   1     22     37180.0                 34760.0         16.9           15.8       291.0        289.14          bid_ask_mid                       15.8                bid_ask_mid                    True         -2420.0                  -6.51         88.46               26              1.42         51.18           51.02                  53.74                 148.0           85.0               0.14                      ok
```

## Today's Closed Trades (2026-12-30)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  CHTR          100.00               39            0.57              0.72        182.64                58.45         0.583          pass              0.720             22.8                           0.268                4.87              0.649                  ok            True                  False
   KHC           93.33               15            0.99              0.17         24.57                26.94         0.581          pass              0.475              9.3                           0.158                3.19              0.566                  ok            True                  False
   PEP           92.31               13            1.13              1.13        141.37                21.20         0.561          pass              0.412              2.6                           0.125                2.10              0.392                  ok            True                  False
  CTAS           96.00               25            0.53              0.87        231.45                22.39         0.549          pass              0.637             27.5                           0.312                6.49              0.605                  ok            True                  False
   ADI           94.74               38            0.76              1.91        357.82                55.73         0.545          pass              0.634              0.0                           0.150               10.13              0.584                  ok            True                  False
   TXN           91.18               34            0.98              2.01        291.15                53.87         0.543          pass              0.512              0.0                           0.177               11.62              0.727                  ok            True                  False
   AEP           86.36               22            0.55              0.48        126.20                20.56         0.540          pass              0.338             11.5                           0.265                3.88              0.439                  ok            True                  False
   BKR           80.77               26            1.13              0.39         48.97                34.33         0.524          pass              0.180              0.0                           0.177               11.38              1.095                  ok            True                  False
   LIN           86.96               23            0.61              2.20        511.02                17.18         0.522          pass              0.353              9.5                           0.229                4.29              0.523                  ok            True                  False
  ORLY           92.86               28            0.81              0.52         90.62                25.93         0.519          pass              0.560             14.9                           0.300                4.97              0.623                  ok            True                  False
   HON           90.62               32            0.61              1.01        235.75                28.10         0.514          pass              0.481              0.0                           0.274                8.04              0.906                  ok            True                  False
  FAST           84.21               19            1.18              0.43         52.21                20.91         0.506          pass              0.281             19.5                           0.265                0.90              0.178                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-30T10:35:16.703941-05:00 early_entry_1035 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T10:30:05.095660-05:00 early_entry_1030 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T10:25:06.121470-05:00 early_entry_1025 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T10:20:06.311666-05:00 early_entry_1020 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T10:15:04.992018-05:00 early_entry_1015 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T10:10:06.139132-05:00 early_entry_1010 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T10:05:06.142528-05:00 early_entry_1005 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T10:00:06.105676-05:00 early_entry_1000 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T00:00:05.969072-05:00     data_refresh       data_refresh                                             {'saved': 91, 'empty': 2}
2026-12-29T15:10:04.894132-05:00       entry_1500       slot_skipped                                       {"reason": "already_processed"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261230103516)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261230103516)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261230103516)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261230103516)

</details>
