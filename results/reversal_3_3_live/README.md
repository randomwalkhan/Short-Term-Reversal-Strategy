# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-11-30 09:30:06 EST`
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

- Cash: `$103,969.80`
- Equity: `$103,969.80`
- Realized PnL: `$93,969.80`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-11-30)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score   timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
   TRI           84.21               19            1.57              1.22        111.20                58.28         0.635            pass              0.236              0.0                           0.350                1.25              0.417                                 ok            True                  False
  TTWO           88.46               26            1.18              1.90        229.41                61.34         0.598            pass              0.474             27.2                           0.456               -0.14              0.600                                 ok            True                  False
  TMUS           81.82               22            0.69              0.83        169.84                35.00         0.557            pass              0.245             20.3                           0.277                0.15              0.085                                 ok            True                  False
  MDLZ          100.00               19            1.02              0.48         67.56                23.81         0.543            pass              0.514              0.0                           0.250               -0.68              0.044                                 ok            True                  False
  DASH           82.61               46            0.74              0.88        167.52                65.61         0.530            pass              0.323              0.0                           0.200               -2.83             -0.197                                 ok            True                  False
   WMT           88.89               27            0.64              0.60        132.87                24.19         0.523            pass              0.403              0.0                           0.345                3.27              0.465                                 ok            True                  False
 CMCSA           92.59               27            0.82              0.15         26.02                29.45         0.514            pass              0.621             40.3                           0.284                2.80              0.243                                 ok            True                  False
   PEP           83.87               31            0.71              0.71        144.29                27.17         0.500 below_threshold              0.293              0.0                           0.168               -1.28             -0.050                                 ok            True                  False
  NVDA           66.67               18            2.23              2.35        149.48               127.54         0.783            pass              0.195             21.0                           0.456               -9.65             -0.541 downtrend_blocked_slope_and_streak           False                  False
  NXPI           91.11               45            0.01              0.02        253.18                63.57         0.564            pass              0.553              0.0                           0.283               -4.50             -0.410           downtrend_blocked_streak           False                  False
  TEAM           78.57               42            0.64              0.66        145.67                75.06         0.557            pass              0.256              0.0                           0.200               -3.32             -0.067           downtrend_blocked_streak           False                  False
  SBUX           87.10               31            0.46              0.35        108.65                35.74         0.549            pass              0.384              0.0                           0.283                1.74              0.058                                 ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                detail
2026-11-30T09:20:05.805510-05:00     data_refresh            data_refresh                                                                                                                                                                                                                                             {'saved': 91, 'empty': 2}
2026-11-27T15:10:05.760522-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                       {"reason": "already_processed"}
2026-11-27T15:05:06.271487-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                       {"reason": "already_processed"}
2026-11-27T15:00:04.764303-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                       {"reason": "already_processed"}
2026-11-27T14:55:06.245500-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                       {"reason": "already_processed"}
2026-11-27T14:50:03.601572-05:00       entry_1500           entry_skipped                                                                                                                                                                                                                {"reason": "no_trade_after_option_and_timing_filters"}
2026-11-27T14:50:03.601572-05:00       entry_1500 entry_candidate_skipped                            {"early_entry_score": 0.554, "option_liquidity_status": "low_volume", "option_open_interest": 1396.0, "option_spread_pct": 6.74, "option_volume": 2.0, "reason": "no_trade_low_option_liquidity", "ticker": "MDLZ", "timing_score": 0.557}
2026-11-27T14:50:03.601572-05:00       entry_1500 entry_candidate_skipped {"early_entry_score": 0.552, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 0.0, "option_spread_pct": 17.65, "option_volume": 1.0, "reason": "no_trade_low_option_liquidity", "ticker": "KDP", "timing_score": 0.578}
2026-11-27T14:50:03.601572-05:00       entry_1500          timing_overlay                                                                                                                                                          {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-11-27", "training_samples": 6212, "window": 5}
2026-11-27T11:50:45.862448-05:00 early_entry_1150      early_entry_shadow                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261130093006)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261130093006)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261130093006)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261130093006)

</details>
