# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-23 09:40:06 EST`
Last processed slot: `manage_0930`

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
- Equity: `$67,112.90`
- Realized PnL: `$56,648.90`
- Unrealized PnL: `$464.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  QCOM     option         option QCOM270219C00150000       2026-12-22                   1     16     32640.0                 33104.0         20.4          20.69      162.15        163.05     last_price_stale                        NaN                unavailable                   False           464.0                   1.42         80.77               26              1.82          53.8             0.0                  70.59                1040.0           21.0               0.04                      ok
```

## Today's Closed Trades (2026-12-23)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day     trend_health_status  call_candidate  early_entry_candidate
   ADI           93.33               30            1.12              2.80        355.39                93.30         0.728          pass              0.679             39.2                           0.386                2.05              0.895                      ok            True                  False
   TXN           90.32               31            1.04              2.13        290.95                73.33         0.650          pass              0.555             24.8                           0.287                1.51              0.882                      ok            True                  False
  NXPI           91.18               34            0.92              1.72        264.30                70.32         0.620          pass              0.671             50.4                           0.594                0.20              0.708                      ok            True                  False
   APP           90.70               43            0.59              2.05        496.72                61.70         0.539          pass              0.621             27.1                           0.279               13.20              1.555                      ok            True                  False
  SOXL           65.71               35            1.87              0.50         37.98               226.38         0.900          pass              0.454             65.8                           0.716                3.95              2.648                      ok           False                  False
  MPWR           71.43               35            1.05             10.38       1413.81               100.04         0.676          pass              0.400             55.4                           0.479                3.36              1.226                      ok           False                  False
  DRAM           67.57               37            0.32              0.09         40.23                89.97         0.669          pass              0.478             77.2                           0.625               -4.61              0.172                      ok           False                  False
    MU           68.57               35            0.83              4.49        771.99                98.83         0.664          pass              0.428             64.9                           0.568                3.85              0.875                      ok           False                  False
  MCHP           84.62               39            0.27              0.13         66.09                74.89         0.648          pass              0.630             83.0                           0.676                8.29              1.416                      ok           False                  False
  MRVL           75.68               37            1.19              1.35        160.95                87.20         0.602          pass              0.409             56.1                           0.603                3.72              1.380                      ok           False                  False
  CDNS           83.87               31            1.38              2.68        276.56                72.18         0.597          pass              0.409             35.4                           0.293              -12.18             -0.530 downtrend_blocked_slope           False                  False
  SNPS           85.37               41            0.32              0.94        421.70                68.83         0.589          pass              0.609             69.0                           0.486               -8.00             -0.173                      ok           False                  False
```

## Recent Events

```text
                    timestamp_et         slot   event_type                    detail
2026-12-23T09:35:06.557977-05:00 data_refresh data_refresh {'saved': 91, 'empty': 2}
2026-12-23T09:30:05.171534-05:00 data_refresh data_refresh {'saved': 91, 'empty': 2}
2026-12-23T09:25:05.542020-05:00 data_refresh data_refresh {'saved': 91, 'empty': 2}
2026-12-23T09:20:06.006655-05:00 data_refresh data_refresh {'saved': 91, 'empty': 2}
2026-12-23T09:15:06.363018-05:00 data_refresh data_refresh {'saved': 91, 'empty': 2}
2026-12-23T09:10:04.962871-05:00 data_refresh data_refresh {'saved': 91, 'empty': 2}
2026-12-23T09:05:04.631785-05:00 data_refresh data_refresh {'saved': 91, 'empty': 2}
2026-12-23T09:00:05.907699-05:00 data_refresh data_refresh {'saved': 91, 'empty': 2}
2026-12-23T08:55:05.650215-05:00 data_refresh data_refresh {'saved': 91, 'empty': 2}
2026-12-23T08:50:05.735304-05:00 data_refresh data_refresh {'saved': 91, 'empty': 2}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261223094006)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261223094006)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261223094006)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261223094006)

</details>
