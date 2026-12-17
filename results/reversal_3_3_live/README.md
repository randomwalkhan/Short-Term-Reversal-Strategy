# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-17 10:45:05 EST`
Last processed slot: `early_entry_1045`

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
  CHTR           97.37               38            0.74              0.89        171.97                66.60         0.582            pass              0.865             73.4                           0.733               13.32              1.215                                 ok            True                   True
   APP           89.66               29            1.78              5.59        445.81                70.64         0.533            pass              0.566             42.7                           0.501                9.83              1.262                                 ok            True                  False
 CMCSA           92.86               28            0.84              0.15         25.53                38.86         0.519            pass              0.710             65.0                           0.814                1.87              0.209                                 ok            True                  False
  SHOP           80.00               25            2.18              2.57        167.16                68.17         0.516            pass              0.363             70.3                           0.648               16.80              1.899                                 ok            True                  False
   KHC           90.91               11            0.95              0.16         23.24                34.54         0.603            pass              0.478             40.0                           0.639               -7.83             -1.000 downtrend_blocked_slope_and_streak           False                  False
  DXCM           87.23               47            0.02              0.01         77.87                72.27         0.600            pass              0.745             97.3                           0.545                8.83              0.648                                 ok           False                  False
  GILD           95.83               24            0.77              0.84        154.88                28.96         0.513            pass              0.685             46.9                           0.325               -9.87             -1.351 downtrend_blocked_slope_and_streak           False                  False
  VRSK           93.10               29            0.60              0.87        206.49                28.69         0.498 below_threshold              0.697             57.2                           0.653                4.75              0.386                                 ok           False                  False
  ROST           86.67               45            0.05              0.07        197.96                37.09         0.465 below_threshold              0.698             91.2                           0.676               -4.10             -0.400                                 ok           False                  False
   WMT           84.85               33            0.36              0.30        119.30                18.96         0.446 below_threshold              0.533             68.7                           0.597               -5.39             -0.638 downtrend_blocked_slope_and_streak           False                  False
  ADBE           85.00               40            0.59              0.83        200.92                39.98         0.435 below_threshold              0.543             55.4                           0.446               -8.14             -1.042            downtrend_blocked_slope           False                  False
  MNST           80.95               42            0.08              0.02         43.93                26.81         0.433 below_threshold              0.545             92.1                           0.678                0.33             -0.263                                 ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 detail
2026-12-17T10:45:05.239139-05:00 early_entry_1045 early_entry_shadow {"contract_symbol": "CHTR270129C00170000", "current_drop_pct": 0.74, "early_entry_score": 0.865, "early_reclaim_pct": 73.4, "entry_ask": 18.3, "entry_bid": 13.8, "entry_mode": "early", "entry_option_price": 16.05, "hypothetical_budget": 36575.58, "hypothetical_contracts": 22, "matched_signals": 38, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 8.0, "option_spread_pct": 28.04, "option_volume": 7.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.733, "shadow_only": true, "success_rate": 97.37, "ticker": "CHTR", "timing_score": 0.582, "top_candidates": [{"current_drop_pct": 0.74, "early_entry_score": 0.865, "early_reclaim_pct": 73.4, "matched_signals": 38, "recovery_stability_score": 0.733, "success_rate": 97.37, "ticker": "CHTR", "timing_score": 0.582, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-17T10:40:05.533651-05:00 early_entry_1040 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:35:05.309969-05:00 early_entry_1035 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:30:06.858095-05:00 early_entry_1030 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:25:05.885378-05:00 early_entry_1025 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:20:05.148151-05:00 early_entry_1020 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:15:04.301588-05:00 early_entry_1015 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:10:06.306965-05:00 early_entry_1010 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:05:04.268360-05:00 early_entry_1005 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T10:00:06.459180-05:00 early_entry_1000 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261217104505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261217104505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261217104505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261217104505)

</details>
