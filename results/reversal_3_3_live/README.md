# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-16 10:05:05 EST`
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
  DXCM           87.18               39            0.67              0.36         76.61                72.06         0.610          pass              0.662             71.9                           0.774              -10.39             -0.050                                 ok            True                  False
  CHTR           94.59               37            0.88              1.07        173.01                66.50         0.579          pass              0.738             37.0                           0.391               12.90              1.615                                 ok            True                  False
  SHOP           86.84               38            0.72              0.85        168.15                70.33         0.563          pass              0.628             67.6                           0.429               17.35              1.921                                 ok            True                  False
  CPRT           89.47               38            0.57              0.13         32.67                46.97         0.525          pass              0.720             76.0                           0.745                9.73              1.679                                 ok            True                   True
  CTAS           89.47               19            0.87              1.32        215.96                19.79         0.514          pass              0.451             28.9                           0.407               -4.03             -0.222                                 ok            True                  False
  TTWO          100.00               16            2.13              3.10        206.35                62.85         0.597          pass              0.573             24.4                           0.268              -15.41             -1.439            downtrend_blocked_slope           False                  False
   KHC           80.00                5            1.48              0.24         23.54                34.31         0.587          pass              0.138             26.3                           0.258               -7.39             -0.777 downtrend_blocked_slope_and_streak           False                  False
   ADP          100.00                8            1.51              3.18        299.35                21.95         0.565          pass              0.536             26.6                           0.416               -6.06             -0.576 downtrend_blocked_slope_and_streak           False                  False
  FAST           84.62               13            1.25              0.45         51.12                28.04         0.559          pass              0.287             29.3                           0.263               -4.85             -0.556            downtrend_blocked_slope           False                  False
  GILD          100.00               12            1.30              1.41        153.83                29.67         0.558          pass              0.588             39.6                           0.543              -12.06             -1.291 downtrend_blocked_slope_and_streak           False                  False
   EXC           71.43                7            0.67              0.20         42.71                14.45         0.558          pass              0.167             37.1                           0.490               -6.97             -0.857 downtrend_blocked_slope_and_streak           False                  False
   LIN           92.31               13            0.92              3.15        486.53                21.38         0.556          pass              0.488             28.2                           0.428               -7.32             -0.863 downtrend_blocked_slope_and_streak           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  detail
2026-12-16T10:05:05.027733-05:00 early_entry_1005 early_entry_shadow {"current_drop_pct": 0.57, "early_entry_score": 0.72, "early_reclaim_pct": 76.0, "entry_mode": "early", "error": "CPRT: no call expiries found in the 21-40 trading-day window.", "matched_signals": 38, "reason": "shadow_option_unavailable", "recovery_stability_score": 0.745, "shadow_only": true, "success_rate": 89.47, "ticker": "CPRT", "timing_score": 0.525, "top_candidates": [{"current_drop_pct": 0.57, "early_entry_score": 0.72, "early_reclaim_pct": 76.0, "matched_signals": 38, "recovery_stability_score": 0.745, "success_rate": 89.47, "ticker": "CPRT", "timing_score": 0.525, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-16T10:00:04.886401-05:00 early_entry_1000 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T09:50:05.083037-05:00      manage_1000               exit                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         {"asset_type": "option", "contract_symbol": "PEP270115C00140000", "fill_price": 2.682, "pnl": -3844.2, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "PEP"}
2026-12-16T08:25:06.016804-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {'saved': 91, 'empty': 2}
2026-12-16T08:20:06.113240-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {'saved': 91, 'empty': 2}
2026-12-16T08:15:04.957035-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {'saved': 91, 'empty': 2}
2026-12-16T08:10:05.930076-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {'saved': 91, 'empty': 2}
2026-12-16T08:05:06.398636-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {'saved': 91, 'empty': 2}
2026-12-16T08:00:05.060510-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {'saved': 91, 'empty': 2}
2026-12-16T07:55:05.973753-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {'saved': 91, 'empty': 2}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261216100505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261216100505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261216100505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261216100505)

</details>
