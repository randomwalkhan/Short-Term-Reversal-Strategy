# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-16 10:00:04 EST`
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
  DXCM           86.49               37            0.82              0.44         76.57                72.06         0.613          pass              0.611             65.7                           0.672              -10.53             -0.057                                 ok            True                  False
  SHOP           83.33               30            1.37              1.62        167.83                70.33         0.572          pass              0.395             38.6                           0.314               16.59              1.891                                 ok            True                  False
 CMCSA           90.91               11            1.98              0.36         25.64                38.99         0.551          pass              0.433             26.6                           0.386               -0.04              0.355                                 ok            True                  False
  CTAS           90.48               21            0.78              1.18        216.02                19.79         0.508          pass              0.513             36.5                           0.457               -3.94             -0.218                                 ok            True                  False
   KHC           87.50                8            1.10              0.18         23.56                34.31         0.601          pass              0.396             45.3                           0.509               -7.03             -0.759 downtrend_blocked_slope_and_streak           False                  False
   ADP          100.00                5            1.82              3.83        299.07                21.95         0.567          pass              0.492             11.8                           0.178               -6.35             -0.590 downtrend_blocked_slope_and_streak           False                  False
  TTWO          100.00               16            2.67              3.88        206.02                62.85         0.566          pass              0.512              5.3                           0.190              -15.88             -1.464            downtrend_blocked_slope           False                  False
   LIN           92.31               13            0.80              2.72        486.72                21.38         0.563          pass              0.519             38.2                           0.438               -7.20             -0.857 downtrend_blocked_slope_and_streak           False                  False
  FAST           81.82               11            1.45              0.52         51.09                28.04         0.556          pass              0.165             18.0                           0.189               -5.05             -0.565            downtrend_blocked_slope           False                  False
   PEP           75.00                4            1.58              1.52        136.71                22.90         0.552          pass              0.133             26.1                           0.431               -3.35             -0.229           downtrend_blocked_streak           False                  False
  GILD          100.00               15            1.13              1.22        153.91                29.67         0.549          pass              0.632             47.8                           0.514              -11.90             -1.283 downtrend_blocked_slope_and_streak           False                  False
   EXC           72.73               11            0.42              0.13         42.75                14.45         0.549          pass              0.242             60.3                           0.609               -6.74             -0.846 downtrend_blocked_slope_and_streak           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                          detail
2026-12-16T10:00:04.886401-05:00 early_entry_1000 early_entry_shadow                                                                                                           {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T09:50:05.083037-05:00      manage_1000               exit {"asset_type": "option", "contract_symbol": "PEP270115C00140000", "fill_price": 2.682, "pnl": -3844.2, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "PEP"}
2026-12-16T08:25:06.016804-05:00     data_refresh       data_refresh                                                                                                                                                       {'saved': 91, 'empty': 2}
2026-12-16T08:20:06.113240-05:00     data_refresh       data_refresh                                                                                                                                                       {'saved': 91, 'empty': 2}
2026-12-16T08:15:04.957035-05:00     data_refresh       data_refresh                                                                                                                                                       {'saved': 91, 'empty': 2}
2026-12-16T08:10:05.930076-05:00     data_refresh       data_refresh                                                                                                                                                       {'saved': 91, 'empty': 2}
2026-12-16T08:05:06.398636-05:00     data_refresh       data_refresh                                                                                                                                                       {'saved': 91, 'empty': 2}
2026-12-16T08:00:05.060510-05:00     data_refresh       data_refresh                                                                                                                                                       {'saved': 91, 'empty': 2}
2026-12-16T07:55:05.973753-05:00     data_refresh       data_refresh                                                                                                                                                       {'saved': 91, 'empty': 2}
2026-12-16T07:50:06.535597-05:00     data_refresh       data_refresh                                                                                                                                                       {'saved': 91, 'empty': 2}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261216100004)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261216100004)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261216100004)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261216100004)

</details>
