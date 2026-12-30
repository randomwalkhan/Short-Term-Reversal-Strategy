# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-30 10:20:06 EST`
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
- Equity: `$73,883.90`
- Realized PnL: `$64,488.90`
- Unrealized PnL: `$-605.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode         instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
   TXN     option         option TXN270129C00290000       2026-12-29                   1     22     37180.0                 36575.0         16.9          16.62       291.0        290.61          bid_ask_mid                      16.62                bid_ask_mid                    True          -605.0                  -1.63         88.46               26              1.42         51.18           51.53                  53.74                 148.0           85.0               0.14                      ok
```

## Today's Closed Trades (2026-12-30)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score   timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
  MCHP           81.82               33            0.83              0.39         67.20                65.85         0.613            pass              0.273              3.4                           0.200               17.71              1.492                                 ok            True                  False
   KHC           94.44               18            0.71              0.12         24.59                26.94         0.585            pass              0.534             12.5                           0.111                3.49              0.579                                 ok            True                  False
   PEP           93.75               16            0.91              0.90        141.46                21.20         0.561            pass              0.513             16.8                           0.301                2.33              0.403                                 ok            True                  False
   BKR           83.87               31            0.73              0.25         49.03                34.33         0.525            pass              0.331             11.7                           0.171               11.84              1.114                                 ok            True                  False
  ORLY           93.94               33            0.56              0.36         90.69                25.93         0.507            pass              0.696             40.0                           0.403                5.24              0.635                                 ok            True                  False
  META           83.33               30            1.05              5.32        719.79                37.43         0.500 below_threshold              0.354             27.4                           0.381                8.63              0.773                                 ok            True                  False
  SOXL           67.57               37            0.91              0.24         37.10               191.95         0.870            pass              0.394             42.4                           0.250               22.77              0.345                                 ok           False                  False
  PCAR          100.00                7            0.77              0.58        107.66                28.01         0.662            pass              0.531             21.7                           0.241                5.25              0.712                                 ok           False                  False
  DXCM           90.24               41            0.39              0.22         82.03                69.30         0.648            pass              0.686             49.2                           0.346                6.58              0.619                                 ok           False                  False
  MPWR           70.27               37            0.60              5.99       1423.49                84.71         0.635            pass              0.274             10.3                           0.182               10.71              0.225                                 ok           False                  False
  MRVL           75.61               41            0.11              0.13        159.57                72.26         0.609            pass              0.448             62.5                           0.307                6.89             -0.138                                 ok           False                  False
    MU           67.57               37            0.46              2.28        711.37                81.49         0.609            pass              0.343             34.1                           0.309               -4.58             -1.169 downtrend_blocked_slope_and_streak           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-30T10:20:06.311666-05:00 early_entry_1020 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T10:15:04.992018-05:00 early_entry_1015 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T10:10:06.139132-05:00 early_entry_1010 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T10:05:06.142528-05:00 early_entry_1005 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T10:00:06.105676-05:00 early_entry_1000 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T00:00:05.969072-05:00     data_refresh       data_refresh                                             {'saved': 91, 'empty': 2}
2026-12-29T15:10:04.894132-05:00       entry_1500       slot_skipped                                       {"reason": "already_processed"}
2026-12-29T15:05:06.710195-05:00       entry_1500       slot_skipped                                       {"reason": "already_processed"}
2026-12-29T15:00:05.891322-05:00       entry_1500       slot_skipped                                       {"reason": "already_processed"}
2026-12-29T14:55:04.890912-05:00       entry_1500       slot_skipped                                       {"reason": "already_processed"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261230102006)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261230102006)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261230102006)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261230102006)

</details>
