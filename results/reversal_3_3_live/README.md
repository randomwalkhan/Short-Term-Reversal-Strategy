# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-23 09:45:06 EST`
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

- Cash: `$34,008.90`
- Equity: `$67,112.90`
- Realized PnL: `$56,648.90`
- Unrealized PnL: `$464.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  QCOM     option         option QCOM270219C00150000       2026-12-22                   1     16     32640.0                 33104.0         20.4          20.69      162.15        163.26     last_price_stale                        NaN                unavailable                   False           464.0                   1.42         80.77               26              1.82          53.8             0.0                  70.59                1040.0           21.0               0.04                      ok
```

## Today's Closed Trades (2026-12-23)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day      trend_health_status  call_candidate  early_entry_candidate
   TXN           90.62               32            0.83              1.69        291.14                73.33         0.656          pass              0.617             40.3                           0.462                1.73              0.892                       ok            True                  False
  NXPI           91.89               37            0.58              1.08        264.58                70.32         0.622          pass              0.766             68.8                           0.763                0.55              0.724                       ok            True                   True
  SOXL           67.57               37            1.20              0.32         38.05               226.38         0.909          pass              0.505             78.0                           0.813                4.66              2.679                       ok           False                  False
   ADI           94.87               39            0.39              0.98        356.17                93.30         0.719          pass              0.898             78.6                           0.722                2.80              0.928                       ok           False                  False
  MPWR           74.36               39            0.43              4.28       1416.42               100.04         0.687          pass              0.507             81.6                           0.649                4.00              1.255                       ok           False                  False
    MU           70.27               37            0.46              2.49        772.85                98.83         0.673          pass              0.489             80.5                           0.704                4.23              0.892                       ok           False                  False
  MRVL           77.50               40            0.58              0.65        161.25                87.20         0.619          pass              0.498             78.9                           0.761                4.37              1.409                       ok           False                  False
  CDNS           84.62               39            0.70              1.37        277.12                72.18         0.580          pass              0.576             67.1                           0.520              -11.58             -0.499  downtrend_blocked_slope           False                  False
  LRCX           75.76               33            1.68              2.12        179.17                81.58         0.575          pass              0.321             36.6                           0.454               -7.65              0.087                       ok           False                  False
  INTC           66.67               33            1.54              0.61         56.61                81.10         0.574          pass              0.337             42.1                           0.461               -2.70              0.591                       ok           False                  False
  KLAC           73.53               34            1.26              1.22        137.87                78.88         0.573          pass              0.358             46.9                           0.503               -4.84              0.181                       ok           False                  False
  MSTR           62.07               29            3.19              1.37         60.92               102.30         0.569          pass              0.291             35.7                           0.292              -15.05             -1.152 downtrend_blocked_streak           False                  False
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

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261223094506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261223094506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261223094506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261223094506)

</details>
