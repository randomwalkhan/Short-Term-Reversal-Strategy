# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-30 11:15:05 EST`
Last processed slot: `early_entry_1115`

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
   TXN     option         option TXN270129C00290000       2026-12-29                   1     22     37180.0                 34760.0         16.9           15.8       291.0        289.17          bid_ask_mid                       15.8                bid_ask_mid                    True         -2420.0                  -6.51         88.46               26              1.42         51.18           51.31                  53.74                 148.0           85.0               0.14                      ok
```

## Today's Closed Trades (2026-12-30)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  DXCM           88.89               36            0.76              0.44         81.94                69.30         0.651          pass              0.487              3.8                           0.254                6.18              0.602                  ok            True                  False
  NXPI           92.31               39            0.52              0.98        268.72                63.35         0.588          pass              0.630             16.7                           0.230               10.79              0.638                  ok            True                  False
  CHTR          100.00               38            0.64              0.82        182.60                58.45         0.583          pass              0.721             25.5                           0.355                4.79              0.645                  ok            True                  False
   XEL           80.00               10            0.71              0.40         79.56                18.73         0.581          pass              0.058              0.0                           0.198                3.40              0.478                  ok            True                  False
   KHC           92.31               13            1.22              0.21         24.55                26.94         0.577          pass              0.406              0.0                           0.236                2.96              0.556                  ok            True                  False
   PEP           91.67               12            1.19              1.18        141.34                21.20         0.561          pass              0.390              3.2                           0.262                2.04              0.390                  ok            True                  False
   ADI           94.12               34            0.96              2.42        357.60                55.73         0.553          pass              0.615              7.7                           0.173                9.90              0.575                  ok            True                  False
  TTWO           88.24               34            0.63              0.92        208.42                50.17         0.553          pass              0.507             24.1                           0.244               -0.09              0.203                  ok            True                  False
   LIN           86.67               15            0.84              3.02        510.66                17.18         0.553          pass              0.266              0.0                           0.246                4.05              0.512                  ok            True                  False
  TMUS           86.96               23            0.70              0.84        171.24                29.73         0.552          pass              0.350              7.4                           0.197                9.33              1.134                  ok            True                  False
  CTAS           96.15               26            0.51              0.82        231.47                22.39         0.545          pass              0.655             31.3                           0.401                6.52              0.606                  ok            True                  False
   AEP           82.35               17            0.82              0.73        126.10                20.56         0.544          pass              0.164              0.0                           0.225                3.59              0.427                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-30T11:15:05.202242-05:00 early_entry_1115 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T11:10:05.335276-05:00 early_entry_1110 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T11:05:06.102770-05:00 early_entry_1105 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T10:35:16.703941-05:00 early_entry_1035 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T10:30:05.095660-05:00 early_entry_1030 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T10:25:06.121470-05:00 early_entry_1025 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T10:20:06.311666-05:00 early_entry_1020 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T10:15:04.992018-05:00 early_entry_1015 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T10:10:06.139132-05:00 early_entry_1010 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T10:05:06.142528-05:00 early_entry_1005 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261230111505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261230111505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261230111505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261230111505)

</details>
