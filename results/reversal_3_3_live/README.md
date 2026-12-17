# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-17 10:00:06 EST`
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
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score   timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
  CHTR           96.97               33            1.64              1.98        171.50                66.60         0.563            pass              0.678             22.9                           0.225               12.29              1.173                                 ok            True                  False
   APP           86.36               22            2.43              7.62        444.94                70.64         0.539            pass              0.323              6.5                           0.146                9.10              1.232                                 ok            True                  False
  DXCM           88.10               42            0.42              0.23         77.77                72.27         0.608            pass              0.601             41.6                           0.299                8.39              0.629                                 ok           False                  False
   KHC           90.00               10            1.01              0.16         23.24                34.54         0.605            pass              0.420             30.9                           0.301               -7.88             -1.002 downtrend_blocked_slope_and_streak           False                  False
   TRI           94.74               19            1.14              0.79         98.61                42.10         0.578            pass              0.561             16.6                           0.220               -8.98             -1.270 downtrend_blocked_slope_and_streak           False                  False
 CMCSA           88.89                9            2.09              0.37         25.43                38.86         0.561            pass              0.321              9.3                           0.138                0.58              0.151                                 ok           False                  False
  CPRT           88.64               44            0.11              0.02         32.83                46.33         0.514            pass              0.763             93.9                           0.873               18.13              1.874                                 ok           False                  False
  IDXX          100.00               20            1.33              6.52        696.27                23.99         0.512            pass              0.525              2.3                           0.056               -3.13             -0.453            downtrend_blocked_slope           False                  False
  SHOP           78.26               23            2.53              2.98        166.98                68.17         0.506            pass              0.334             65.7                           0.844               16.39              1.883                                 ok           False                  False
  ABNB           94.44               36            0.42              0.54        181.98                35.97         0.491 below_threshold              0.717             36.4                           0.317               -0.41             -0.044                                 ok           False                  False
  VRSK           92.59               27            0.93              1.34        206.29                28.69         0.490 below_threshold              0.601             34.4                           0.573                4.41              0.371                                 ok           False                  False
  GILD           96.77               31            0.59              0.64        154.96                28.96         0.480 below_threshold              0.766             59.3                           0.499               -9.71             -1.342 downtrend_blocked_slope_and_streak           False                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                  detail
2026-12-17T10:00:06.459180-05:00 early_entry_1000      early_entry_shadow                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T09:20:05.410993-05:00     data_refresh            data_refresh                                                                                                                                                                                                                                               {'saved': 91, 'empty': 2}
2026-12-16T15:10:05.059828-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                         {"reason": "already_processed"}
2026-12-16T15:05:05.087233-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                         {"reason": "already_processed"}
2026-12-16T15:00:06.375699-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                         {"reason": "already_processed"}
2026-12-16T14:55:04.963528-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                         {"reason": "already_processed"}
2026-12-16T14:50:05.923359-05:00       entry_1500           entry_skipped                                                                                                                                                                                                                  {"reason": "no_trade_after_option_and_timing_filters"}
2026-12-16T14:50:05.923359-05:00       entry_1500 entry_candidate_skipped {"early_entry_score": 0.709, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 22.0, "option_spread_pct": 20.77, "option_volume": 2.0, "reason": "no_trade_low_option_liquidity", "ticker": "CMCSA", "timing_score": 0.53}
2026-12-16T14:50:05.923359-05:00       entry_1500 entry_candidate_skipped              {"early_entry_score": 0.287, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 7.0, "option_spread_pct": 13.04, "option_volume": 2.0, "reason": "no_trade_low_option_liquidity", "ticker": "SHOP", "timing_score": 0.569}
2026-12-16T14:50:05.923359-05:00       entry_1500 entry_candidate_skipped           {"early_entry_score": 0.833, "option_liquidity_status": "low_open_interest,wide_spread", "option_open_interest": 23.0, "option_spread_pct": 23.08, "option_volume": 20.0, "reason": "no_trade_low_option_liquidity", "ticker": "CHTR", "timing_score": 0.579}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261217100006)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261217100006)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261217100006)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261217100006)

</details>
