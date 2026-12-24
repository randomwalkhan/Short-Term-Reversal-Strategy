# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-24 10:20:06 EST`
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

- Cash: `$34,008.90`
- Equity: `$69,128.90`
- Realized PnL: `$56,648.90`
- Unrealized PnL: `$2,480.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  QCOM     option         option QCOM270219C00150000       2026-12-22                   2     16     32640.0                 35120.0         20.4          21.95      162.15        165.54          bid_ask_mid                      21.95                bid_ask_mid                    True          2480.0                    7.6         80.77               26              1.82          53.8           50.62                  70.59                1040.0           21.0               0.04                      ok
```

## Today's Closed Trades (2026-12-24)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  SOXL           65.79               38            0.17              0.05         40.03               226.38         0.921          pass              0.558             93.2                           0.572               10.90              2.942                  ok           False                  False
   STX           72.73               44            0.04              0.15        606.05                93.80         0.665          pass              0.556             96.5                           0.504               12.64              2.069                  ok           False                  False
  DRAM           67.50               40            0.09              0.02         40.88                89.97         0.662          pass              0.540             91.2                           0.642               -2.91              0.253                  ok           False                  False
   WDC           80.95               42            0.16              0.41        362.44                88.25         0.646          pass              0.530             80.0                           0.411               14.89              2.229                  ok           False                  False
  AVGO           79.41               34            0.10              0.27        399.54                60.92         0.629          pass              0.489             88.6                           0.766               26.44              2.414                  ok           False                  False
  LRCX           71.79               39            0.58              0.74        180.96                81.58         0.617          pass              0.400             48.3                           0.359               -5.99              0.168                  ok           False                  False
  NXPI           90.70               43            0.21              0.40        269.57                70.32         0.614          pass              0.726             59.9                           0.478                2.71              0.821                  ok           False                  False
  AMAT           67.57               37            0.53              1.12        301.64                78.13         0.611          pass              0.409             55.9                           0.422               -7.81             -0.058                  ok           False                  False
  KLAC           74.29               35            0.82              0.81        140.22                78.88         0.605          pass              0.291             21.4                           0.216               -2.91              0.272                  ok           False                  False
  INTC           67.44               43            0.36              0.15         57.94                81.10         0.597          pass              0.492             77.4                           0.629                0.42              0.735                  ok           False                  False
  MRVL           75.68               37            1.22              1.41        163.98                87.20         0.594          pass              0.332             30.8                           0.320                5.64              1.464                  ok           False                  False
   CEG           85.00               40            0.30              0.60        281.40                53.86         0.574          pass              0.471             26.7                           0.211               15.88              2.279                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-24T10:20:06.563878-05:00 early_entry_1020 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-24T10:15:04.908616-05:00 early_entry_1015 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-24T10:10:06.240791-05:00 early_entry_1010 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-24T10:05:06.054869-05:00 early_entry_1005 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-24T10:00:05.265034-05:00 early_entry_1000 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-23T15:10:05.658869-05:00       entry_1500       slot_skipped                                       {"reason": "already_processed"}
2026-12-23T15:05:05.091543-05:00       entry_1500       slot_skipped                                       {"reason": "already_processed"}
2026-12-23T15:00:05.647730-05:00       entry_1500       slot_skipped                                       {"reason": "already_processed"}
2026-12-23T14:55:04.774136-05:00       entry_1500       slot_skipped                                       {"reason": "already_processed"}
2026-12-23T14:50:06.561370-05:00       entry_1500      entry_skipped                {"reason": "no_trade_after_option_and_timing_filters"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261224102006)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261224102006)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261224102006)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261224102006)

</details>
