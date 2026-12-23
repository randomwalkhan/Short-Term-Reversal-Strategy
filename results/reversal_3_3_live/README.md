# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-23 09:50:05 EST`
Last processed slot: `manage_1000`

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
- Equity: `$66,368.90`
- Realized PnL: `$56,648.90`
- Unrealized PnL: `$-280.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  QCOM     option         option QCOM270219C00150000       2026-12-22                   1     16     32640.0                 32360.0         20.4          20.23      162.15        163.91          bid_ask_mid                      20.23                bid_ask_mid                    True          -280.0                  -0.86         80.77               26              1.82          53.8           51.79                  70.59                1040.0           21.0               0.04                      ok
```

## Today's Closed Trades (2026-12-23)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day      trend_health_status  call_candidate  early_entry_candidate
   TXN           91.43               35            0.60              1.22        291.34                73.33         0.652          pass              0.707             56.9                           0.593                1.97              0.903                       ok            True                  False
   ADI           95.00               40            0.38              0.94        356.19                93.30         0.715          pass              0.910             79.6                           0.802                2.82              0.929                       ok           False                  False
  MPWR           75.00               40            0.16              1.58       1417.58               100.04         0.696          pass              0.549             93.2                           0.817                4.29              1.267                       ok           False                  False
  MRVL           78.05               41            0.29              0.33        161.39                87.20         0.628          pass              0.531             89.4                           0.882                4.67              1.422                       ok           False                  False
  NXPI           92.68               41            0.32              0.59        264.79                70.32         0.614          pass              0.849             83.0                           0.845                0.82              0.736                       ok           False                  False
  CDNS           86.05               43            0.08              0.16        277.64                72.18         0.586          pass              0.708             96.1                           0.653              -11.03             -0.471  downtrend_blocked_slope           False                  False
  KLAC           74.29               35            0.97              0.94        137.99                78.88         0.583          pass              0.402             59.1                           0.615               -4.56              0.194                       ok           False                  False
  LRCX           74.29               35            1.31              1.65        179.37                81.58         0.581          pass              0.377             50.6                           0.564               -7.30              0.104                       ok           False                  False
  INTC           67.44               43            0.40              0.16         56.80                81.10         0.578          pass              0.512             84.8                           0.747               -1.58              0.643                       ok           False                  False
  MSTR           63.64               33            2.72              1.17         61.01               102.30         0.576          pass              0.346             45.1                           0.433              -14.64             -1.131 downtrend_blocked_streak           False                  False
  AMAT           67.74               31            1.56              3.27        298.54                78.13         0.566          pass              0.313             38.8                           0.449               -9.42             -0.139                       ok           False                  False
   APP           91.11               45            0.29              1.01        497.17                61.70         0.545          pass              0.743             64.2                           0.394               13.54              1.569                       ok           False                  False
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

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261223095005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261223095005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261223095005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261223095005)

</details>
