# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-17 09:40:06 EST`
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
  CHTR           97.44               39            0.66              0.80        172.01                66.60         0.588            pass              0.803             50.4                           0.597               13.41              1.218                                 ok            True                  False
 CMCSA           90.00               20            1.33              0.24         25.49                38.86         0.538            pass              0.508             40.4                           0.396                1.36              0.186                                 ok            True                  False
  CPRT           87.88               33            0.97              0.22         32.74                46.33         0.528            pass              0.548             43.8                           0.579               17.10              1.835                                 ok            True                  False
   KHC           92.31               13            0.79              0.13         23.25                34.54         0.603            pass              0.543             44.8                           0.449               -7.68             -0.992 downtrend_blocked_slope_and_streak           False                  False
  COST           71.43                7            0.25              1.79       1012.74                18.32         0.593            pass              0.278             73.1                           0.576               -7.70             -1.010 downtrend_blocked_slope_and_streak           False                  False
  PANW           81.58               38            0.37              1.17        454.77                76.28         0.581            pass              0.445             52.8                           0.268               -1.80             -0.465                                 ok           False                  False
  TTWO           95.24               42            0.07              0.10        201.54                61.61         0.536            pass              0.931             92.6                           0.587              -12.11             -1.660 downtrend_blocked_slope_and_streak           False                  False
   ADP           96.00               25            0.15              0.33        304.75                21.88         0.533            pass              0.822             89.6                           0.746               -2.84             -0.534 downtrend_blocked_slope_and_streak           False                  False
   TRI           88.89               36            0.24              0.17         98.88                42.10         0.516            pass              0.704             80.6                           0.702               -8.15             -1.229 downtrend_blocked_slope_and_streak           False                  False
  AMGN          100.00               37            0.09              0.31        466.78                32.51         0.510            pass              0.895             87.8                           0.728               -2.31             -0.389            downtrend_blocked_slope           False                  False
   EXC           78.95               19            0.16              0.05         42.77                14.06         0.507            pass              0.338             75.9                           0.489               -6.81             -0.892 downtrend_blocked_slope_and_streak           False                  False
  VRSK           92.00               25            1.04              1.51        206.21                28.69         0.495 below_threshold              0.548             26.2                           0.446                4.28              0.366                                 ok           False                  False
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

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261217094006)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261217094006)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261217094006)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261217094006)

</details>
