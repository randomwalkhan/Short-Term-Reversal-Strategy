# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-17 09:55:04 EST`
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

## Today's Closed Trades (2026-12-17)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
  CHTR           96.88               32            1.74              2.10        171.45                66.60         0.563          pass              0.658             18.3                           0.297               12.17              1.169                                 ok            True                  False
   APP           91.67               36            1.17              3.66        446.64                70.64         0.543          pass              0.586             15.8                           0.246               10.52              1.290                                 ok            True                  False
  DXCM           86.67               45            0.12              0.07         77.84                72.27         0.606          pass              0.688             83.2                           0.516                8.72              0.643                                 ok           False                  False
   KHC           88.89                9            1.12              0.18         23.23                34.54         0.604          pass              0.368             23.5                           0.265               -7.98             -1.007 downtrend_blocked_slope_and_streak           False                  False
  COST           71.43                7            0.18              1.31       1012.95                18.32         0.597          pass              0.301             80.3                           0.713               -7.63             -1.007 downtrend_blocked_slope_and_streak           False                  False
   TRI           94.44               18            1.16              0.80         98.61                42.10         0.582          pass              0.542             15.1                           0.247               -9.00             -1.271 downtrend_blocked_slope_and_streak           False                  False
 CMCSA           87.50                8            2.13              0.38         25.43                38.86         0.563          pass              0.279              7.4                           0.150                0.54              0.149                                 ok           False                  False
   ADP           96.00               25            0.11              0.23        304.79                21.88         0.534          pass              0.831             92.6                           0.752               -2.79             -0.532 downtrend_blocked_slope_and_streak           False                  False
   PEP           96.30               27            0.03              0.03        136.09                20.58         0.532          pass              0.858             97.2                           0.819               -1.43             -0.120                                 ok           False                  False
  GILD           95.24               21            0.95              1.03        154.80                28.96         0.521          pass              0.630             34.7                           0.269              -10.04             -1.359 downtrend_blocked_slope_and_streak           False                  False
  CPRT           88.37               43            0.18              0.04         32.82                46.33         0.515          pass              0.743             89.5                           0.797               18.04              1.871                                 ok           False                  False
  IDXX          100.00               21            1.26              6.17        696.42                23.99         0.510          pass              0.545              7.0                           0.182               -3.06             -0.449            downtrend_blocked_slope           False                  False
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

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261217095504)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261217095504)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261217095504)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261217095504)

</details>
