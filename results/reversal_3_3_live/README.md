# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-16 09:55:01 EST`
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

- Cash: `$73,151.15`
- Equity: `$73,151.15`
- Realized PnL: `$63,151.15`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-16)

```text
ticker asset_type execution_mode         instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct           exit_reason
   PEP     option         option PEP270115C00140000    129          2026-12-15         2026-12-16         2.98       2.682 -3844.2       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
  DXCM           83.33               30            1.19              0.64         76.49                72.06         0.630          pass              0.436             50.4                           0.557              -10.86             -0.074                                 ok            True                  False
  SHOP           84.38               32            1.22              1.43        167.91                70.33         0.573          pass              0.415             31.4                           0.306               16.77              1.898                                 ok            True                  False
 CMCSA           91.67               12            1.88              0.34         25.64                38.99         0.552          pass              0.470             30.2                           0.365                0.06              0.359                                 ok            True                  False
  CPRT           89.47               38            0.58              0.13         32.67                46.97         0.524          pass              0.718             75.3                           0.767                9.71              1.679                                 ok            True                   True
  CTAS           88.89               18            1.00              1.51        215.88                19.79         0.512          pass              0.398             18.8                           0.234               -4.15             -0.228                                 ok            True                  False
  INSM           86.96               46            0.03              0.03        170.19                82.18         0.706          pass              0.689             77.5                           0.591               -0.26             -0.025                                 ok           False                  False
  UPRO           76.92               39            0.15              0.10        102.37                80.54         0.603          pass              0.254              0.0                           0.163              -19.89             -2.396            downtrend_blocked_slope           False                  False
   KHC           87.50                8            1.12              0.19         23.56                34.31         0.600          pass              0.393             44.2                           0.472               -7.05             -0.760 downtrend_blocked_slope_and_streak           False                  False
  TTWO          100.00               16            2.40              3.49        206.19                62.85         0.583          pass              0.521              7.4                           0.099              -15.64             -1.452            downtrend_blocked_slope           False                  False
  GILD          100.00                6            1.70              1.84        153.64                29.67         0.574          pass              0.521             21.3                           0.207              -12.41             -1.310 downtrend_blocked_slope_and_streak           False                  False
   ADP          100.00                5            1.89              3.97        299.01                21.95         0.563          pass              0.482              8.5                           0.186               -6.41             -0.593 downtrend_blocked_slope_and_streak           False                  False
   LIN           90.91               11            1.08              3.68        486.30                21.38         0.557          pass              0.402             16.3                           0.173               -7.47             -0.870 downtrend_blocked_slope_and_streak           False                  False
```

## Recent Events

```text
                    timestamp_et         slot   event_type                                                                                                                                                                          detail
2026-12-16T09:50:05.083037-05:00  manage_1000         exit {"asset_type": "option", "contract_symbol": "PEP270115C00140000", "fill_price": 2.682, "pnl": -3844.2, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "PEP"}
2026-12-16T08:25:06.016804-05:00 data_refresh data_refresh                                                                                                                                                       {'saved': 91, 'empty': 2}
2026-12-16T08:20:06.113240-05:00 data_refresh data_refresh                                                                                                                                                       {'saved': 91, 'empty': 2}
2026-12-16T08:15:04.957035-05:00 data_refresh data_refresh                                                                                                                                                       {'saved': 91, 'empty': 2}
2026-12-16T08:10:05.930076-05:00 data_refresh data_refresh                                                                                                                                                       {'saved': 91, 'empty': 2}
2026-12-16T08:05:06.398636-05:00 data_refresh data_refresh                                                                                                                                                       {'saved': 91, 'empty': 2}
2026-12-16T08:00:05.060510-05:00 data_refresh data_refresh                                                                                                                                                       {'saved': 91, 'empty': 2}
2026-12-16T07:55:05.973753-05:00 data_refresh data_refresh                                                                                                                                                       {'saved': 91, 'empty': 2}
2026-12-16T07:50:06.535597-05:00 data_refresh data_refresh                                                                                                                                                       {'saved': 91, 'empty': 2}
2026-12-16T07:45:05.962889-05:00 data_refresh data_refresh                                                                                                                                                       {'saved': 91, 'empty': 2}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261216095501)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261216095501)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261216095501)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261216095501)

</details>
