# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-24 12:00:04 EST`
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

- Cash: `$34,008.90`
- Equity: `$70,288.90`
- Realized PnL: `$56,648.90`
- Unrealized PnL: `$3,640.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  QCOM     option         option QCOM270219C00150000       2026-12-22                   2     16     32640.0                 36280.0         20.4          22.68      162.15        165.71          bid_ask_mid                      22.68                bid_ask_mid                    True          3640.0                  11.15         80.77               26              1.82          53.8           53.82                  70.59                1040.0           21.0               0.04                      ok
```

## Today's Closed Trades (2026-12-24)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  SOXL           65.79               38            0.47              0.13         39.99               226.38         0.915          pass              0.524             81.9                           0.392               10.58              2.929                  ok           False                  False
    MU           71.79               39            0.10              0.55        770.79                98.83         0.664          pass              0.528             89.4                           0.453                4.22              0.891                  ok           False                  False
  DRAM           66.67               39            0.21              0.06         40.86                89.97         0.659          pass              0.496             78.8                           0.430               -3.03              0.247                  ok           False                  False
  LRCX           73.17               41            0.14              0.18        181.20                81.58         0.633          pass              0.526             87.4                           0.656               -5.58              0.188                  ok           False                  False
  AVGO           79.41               34            0.16              0.45        399.46                60.92         0.625          pass              0.465             80.8                           0.505               26.35              2.411                  ok           False                  False
  KLAC           72.97               37            0.31              0.30        140.44                78.88         0.623          pass              0.455             70.7                           0.586               -2.41              0.296                  ok           False                  False
  NXPI           92.50               40            0.45              0.85        269.37                70.32         0.619          pass              0.637             14.1                           0.156                2.47              0.810                  ok           False                  False
  AMAT           67.57               37            0.52              1.11        301.65                78.13         0.611          pass              0.410             56.4                           0.364               -7.80             -0.058                  ok           False                  False
   ADI           93.02               43            0.12              0.30        362.49                93.30         0.600          pass              0.858             83.6                           0.386                4.83              1.017                  ok           False                  False
  MRVL           75.68               37            1.33              1.53        163.92                87.20         0.587          pass              0.313             24.9                           0.298                5.53              1.459                  ok           False                  False
  INTC           66.67               42            0.70              0.28         57.88                81.10         0.580          pass              0.427             56.5                           0.302                0.08              0.719                  ok           False                  False
   CEG           85.00               40            0.45              0.88        281.28                53.86         0.564          pass              0.458             22.7                           0.300               15.71              2.273                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-24T12:00:04.975150-05:00 early_entry_1200 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-24T11:55:05.939602-05:00 early_entry_1155 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-24T11:50:05.052117-05:00 early_entry_1150 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-24T11:45:06.773078-05:00 early_entry_1145 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-24T11:40:04.822360-05:00 early_entry_1140 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-24T11:35:06.121913-05:00 early_entry_1135 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-24T11:30:06.053271-05:00 early_entry_1130 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-24T11:25:06.700383-05:00 early_entry_1125 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-24T11:20:05.921719-05:00 early_entry_1120 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-24T11:15:06.122380-05:00 early_entry_1115 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261224120004)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261224120004)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261224120004)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261224120004)

</details>
