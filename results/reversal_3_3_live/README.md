# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-17 09:45:05 EST`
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

- Cash: `$73,151.15`
- Equity: `$73,151.15`
- Realized PnL: `$63,151.15`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-17)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score   timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
  CHTR           97.30               37            1.09              1.32        171.79                66.60         0.573            pass              0.737             33.3                           0.385               12.92              1.199                                 ok            True                  False
 CMCSA           91.67               12            1.80              0.32         25.45                38.86         0.564            pass              0.439             19.3                           0.155                0.88              0.165                                 ok            True                  False
  CPRT           85.71               28            1.46              0.34         32.70                46.33         0.526            pass              0.372             15.7                           0.213               16.53              1.812                                 ok            True                  False
  VRSK           90.48               21            1.22              1.77        206.10                28.69         0.508            pass              0.444             13.4                           0.263                4.09              0.358                                 ok            True                  False
   KHC           90.91               11            0.92              0.15         23.25                34.54         0.606            pass              0.466             35.8                           0.407               -7.80             -0.998 downtrend_blocked_slope_and_streak           False                  False
  COST           71.43                7            0.29              2.07       1012.62                18.32         0.590            pass              0.266             68.9                           0.543               -7.73             -1.012 downtrend_blocked_slope_and_streak           False                  False
   TRI           91.67               24            0.72              0.50         98.74                42.10         0.567            pass              0.588             42.3                           0.362               -8.59             -1.251 downtrend_blocked_slope_and_streak           False                  False
   ADP           95.65               23            0.23              0.48        304.68                21.88         0.540            pass              0.794             84.6                           0.694               -2.91             -0.538 downtrend_blocked_slope_and_streak           False                  False
  TTWO           94.59               37            0.60              0.84        201.22                61.61         0.536            pass              0.732             36.3                           0.216              -12.57             -1.684 downtrend_blocked_slope_and_streak           False                  False
   PEP           96.30               27            0.12              0.12        136.05                20.58         0.525            pass              0.830             88.2                           0.791               -1.52             -0.125           downtrend_blocked_streak           False                  False
   EXC           77.78               18            0.25              0.07         42.76                14.06         0.506            pass              0.295             63.8                           0.434               -6.88             -0.896 downtrend_blocked_slope_and_streak           False                  False
  SHOP           80.00               15            3.61              4.25        166.44                68.17         0.498 below_threshold              0.236             51.0                           0.490               15.09              1.833                                 ok           False                  False
```

## Recent Events

```text
                    timestamp_et         slot              event_type                                                                                                                                                                                                                                                                  detail
2026-12-17T09:20:05.410993-05:00 data_refresh            data_refresh                                                                                                                                                                                                                                               {'saved': 91, 'empty': 2}
2026-12-16T15:10:05.059828-05:00   entry_1500            slot_skipped                                                                                                                                                                                                                                         {"reason": "already_processed"}
2026-12-16T15:05:05.087233-05:00   entry_1500            slot_skipped                                                                                                                                                                                                                                         {"reason": "already_processed"}
2026-12-16T15:00:06.375699-05:00   entry_1500            slot_skipped                                                                                                                                                                                                                                         {"reason": "already_processed"}
2026-12-16T14:55:04.963528-05:00   entry_1500            slot_skipped                                                                                                                                                                                                                                         {"reason": "already_processed"}
2026-12-16T14:50:05.923359-05:00   entry_1500           entry_skipped                                                                                                                                                                                                                  {"reason": "no_trade_after_option_and_timing_filters"}
2026-12-16T14:50:05.923359-05:00   entry_1500 entry_candidate_skipped {"early_entry_score": 0.709, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 22.0, "option_spread_pct": 20.77, "option_volume": 2.0, "reason": "no_trade_low_option_liquidity", "ticker": "CMCSA", "timing_score": 0.53}
2026-12-16T14:50:05.923359-05:00   entry_1500 entry_candidate_skipped              {"early_entry_score": 0.287, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 7.0, "option_spread_pct": 13.04, "option_volume": 2.0, "reason": "no_trade_low_option_liquidity", "ticker": "SHOP", "timing_score": 0.569}
2026-12-16T14:50:05.923359-05:00   entry_1500 entry_candidate_skipped           {"early_entry_score": 0.833, "option_liquidity_status": "low_open_interest,wide_spread", "option_open_interest": 23.0, "option_spread_pct": 23.08, "option_volume": 20.0, "reason": "no_trade_low_option_liquidity", "ticker": "CHTR", "timing_score": 0.579}
2026-12-16T14:50:05.923359-05:00   entry_1500          timing_overlay                                                                                                                                                            {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-16", "training_samples": 6075, "window": 5}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261217094505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261217094505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261217094505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261217094505)

</details>
