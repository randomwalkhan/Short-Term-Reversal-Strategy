# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-17 09:30:05 EST`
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
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
 CMCSA           91.67               12            1.82              0.33         25.45                38.86         0.565          pass              0.407              8.8                           0.183                0.86              0.164                                 ok            True                  False
  CPRT           86.67               30            1.32              0.30         32.71                46.33         0.527          pass              0.368              1.4                           0.254               16.69              1.819                                 ok            True                  False
   KHC           83.33                6            1.31              0.21         23.22                34.54         0.604          pass              0.149              0.0                           0.223               -8.16             -1.016 downtrend_blocked_slope_and_streak           False                  False
  CHTR           97.56               41            0.34              0.41        172.17                66.60         0.599          pass              0.883             74.3                           0.534               13.77              1.233                                 ok           False                  False
  COST           71.43                7            0.29              2.06       1012.63                18.32         0.592          pass              0.266             69.1                           0.536               -7.73             -1.012 downtrend_blocked_slope_and_streak           False                  False
   PEP           94.74               19            0.48              0.46        135.90                20.58         0.554          pass              0.672             54.5                           0.472               -1.87             -0.141           downtrend_blocked_streak           False                  False
  GILD          100.00               16            1.06              1.15        154.75                28.96         0.554          pass              0.576             26.8                           0.466              -10.13             -1.364 downtrend_blocked_slope_and_streak           False                  False
   ADP           92.86               14            1.00              2.14        303.97                21.88         0.548          pass              0.519             31.7                           0.315               -3.67             -0.573 downtrend_blocked_slope_and_streak           False                  False
  TTWO           94.29               35            0.66              0.94        201.18                61.61         0.544          pass              0.688             28.7                           0.341              -12.64             -1.687 downtrend_blocked_slope_and_streak           False                  False
   TRI           86.67               30            0.52              0.36         98.80                42.10         0.540          pass              0.365              0.0                           0.350               -8.41             -1.241 downtrend_blocked_slope_and_streak           False                  False
  AMGN          100.00               32            0.34              1.12        466.43                32.51         0.527          pass              0.758             52.9                           0.462               -2.56             -0.400            downtrend_blocked_slope           False                  False
   EXC           72.73               11            0.53              0.16         42.72                14.06         0.527          pass              0.059              0.0                           0.283               -7.14             -0.909 downtrend_blocked_slope_and_streak           False                  False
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

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261217093005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261217093005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261217093005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261217093005)

</details>
