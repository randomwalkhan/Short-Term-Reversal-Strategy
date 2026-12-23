# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-23 09:30:05 EST`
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
  QCOM     option         option QCOM270219C00150000       2026-12-22                   1     16     32640.0                 33104.0         20.4          20.69      162.15        160.85     last_price_stale                        NaN                unavailable                   False           464.0                   1.42         80.77               26              1.82          53.8             0.0                  70.59                1040.0           21.0               0.04                      ok
```

## Today's Closed Trades (2026-12-23)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
   ADI           94.87               39            0.62              1.54        355.93                97.60         0.708          pass              0.860             66.5                           0.453                4.79              0.912                  ok            True                  False
  MCHP           80.65               31            0.93              0.43         65.96                83.54         0.654          pass              0.328             35.3                           0.320               11.82              1.231                  ok            True                  False
   TXN           90.32               31            1.02              2.09        290.97                73.14         0.652          pass              0.544             21.2                           0.253                1.53              0.894                  ok            True                  False
  NXPI           91.43               35            0.75              1.40        264.44                70.62         0.627          pass              0.686             50.6                           0.602                0.38              0.703                  ok            True                  False
  CDNS           85.29               34            1.29              2.51        276.63                49.18         0.590          pass              0.360              0.0                           0.235              -10.71             -0.025                  ok            True                  False
  QCOM           86.49               37            0.58              0.66        161.51                62.16         0.581          pass              0.595             61.3                           0.556               -0.08              0.729                  ok            True                  False
  FTNT           85.71               42            0.53              0.73        196.42                66.87         0.575          pass              0.410              0.0                           0.166               11.30              1.568                  ok            True                  False
  SHOP           85.71               35            0.70              0.87        175.64                52.97         0.530          pass              0.476             34.7                           0.271               13.43              1.428                  ok            True                  False
  MSFT           84.85               33            0.82              2.64        457.78                38.02         0.521          pass              0.342              2.3                           0.250               -0.60              0.354                  ok            True                  False
  SOXL           63.33               30            4.61              1.23         37.66               225.79         0.844          pass              0.261             14.5                           0.301                1.05              2.540                  ok           False                  False
  MPWR           70.00               30            1.57             15.57       1411.59                99.63         0.680          pass              0.247             15.3                           0.277                2.81              1.213                  ok           False                  False
   STX           72.73               44            0.05              0.20        588.10                93.77         0.667          pass              0.558             97.2                           0.625                9.29              1.933                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et         slot   event_type                    detail
2026-12-23T09:30:05.171534-05:00 data_refresh data_refresh {'saved': 91, 'empty': 2}
2026-12-23T09:25:05.542020-05:00 data_refresh data_refresh {'saved': 91, 'empty': 2}
2026-12-23T09:20:06.006655-05:00 data_refresh data_refresh {'saved': 91, 'empty': 2}
2026-12-23T09:15:06.363018-05:00 data_refresh data_refresh {'saved': 91, 'empty': 2}
2026-12-23T09:10:04.962871-05:00 data_refresh data_refresh {'saved': 91, 'empty': 2}
2026-12-23T09:05:04.631785-05:00 data_refresh data_refresh {'saved': 91, 'empty': 2}
2026-12-23T09:00:05.907699-05:00 data_refresh data_refresh {'saved': 91, 'empty': 2}
2026-12-23T08:55:05.650215-05:00 data_refresh data_refresh {'saved': 91, 'empty': 2}
2026-12-23T08:50:05.735304-05:00 data_refresh data_refresh {'saved': 91, 'empty': 2}
2026-12-23T08:45:06.801486-05:00 data_refresh data_refresh {'saved': 91, 'empty': 2}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261223093005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261223093005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261223093005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261223093005)

</details>
