# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-17 14:05:04 EST`
Last processed slot: `manage_1400`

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
  SHOP           80.77               26            1.61              1.90        167.45                68.17         0.544            pass              0.416             78.1                           0.694               17.47              1.926                                 ok            True                  False
 CMCSA           90.00               30            0.68              0.12         25.54                38.86         0.512            pass              0.666             71.5                           0.632                2.03              0.216                                 ok            True                  False
   KHC           92.31               13            0.66              0.11         23.26                34.54         0.609            pass              0.583             58.1                           0.566               -7.56             -0.986 downtrend_blocked_slope_and_streak           False                  False
  GILD           95.45               22            0.91              0.99        154.81                28.96         0.517            pass              0.643             37.2                           0.293              -10.00             -1.357 downtrend_blocked_slope_and_streak           False                  False
  CPRT           90.48               42            0.26              0.06         32.81                46.33         0.514            pass              0.786             85.1                           0.588               17.95              1.867                                 ok           False                  False
   APP           91.49               47            0.26              0.81        447.86                70.64         0.513            pass              0.833             91.7                           0.778               11.53              1.332                                 ok           False                  False
  VRSK           93.75               32            0.22              0.32        206.72                28.69         0.502            pass              0.816             84.2                           0.666                5.15              0.404                                 ok           False                  False
  ABNB           94.87               39            0.21              0.27        182.10                35.97         0.486 below_threshold              0.844             68.6                           0.410               -0.19             -0.034                                 ok           False                  False
  ROST           86.67               45            0.02              0.03        197.98                37.09         0.464 below_threshold              0.712             96.1                           0.516               -4.07             -0.399                                 ok           False                  False
  MDLZ           96.55               29            0.56              0.24         62.49                16.33         0.455 below_threshold              0.754             60.7                           0.346               -6.35             -0.789 downtrend_blocked_slope_and_streak           False                  False
  GEHC           90.62               32            0.86              0.47         76.98                27.00         0.445 below_threshold              0.499              8.3                           0.140               -7.50             -1.116            downtrend_blocked_slope           False                  False
   WMT           85.71               35            0.20              0.16        119.36                18.96         0.444 below_threshold              0.612             82.7                           0.612               -5.24             -0.631 downtrend_blocked_slope_and_streak           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             detail
2026-12-17T12:00:04.431867-05:00 early_entry_1200 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T11:55:05.308936-05:00 early_entry_1155 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T11:50:05.235061-05:00 early_entry_1150 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T11:45:05.296939-05:00 early_entry_1145 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T11:40:05.370435-05:00 early_entry_1140 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T11:35:05.231274-05:00 early_entry_1135 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T11:30:05.040220-05:00 early_entry_1130 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T11:25:06.153642-05:00 early_entry_1125 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-17T11:20:06.186215-05:00 early_entry_1120 early_entry_shadow {"contract_symbol": "APP270122C00445000", "current_drop_pct": 0.64, "early_entry_score": 0.775, "early_reclaim_pct": 79.5, "entry_ask": 38.4, "entry_bid": 30.1, "entry_mode": "early", "entry_option_price": 34.25, "hypothetical_budget": 36575.58, "hypothetical_contracts": 10, "matched_signals": 43, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 11.0, "option_spread_pct": 24.23, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.794, "shadow_only": true, "success_rate": 90.7, "ticker": "APP", "timing_score": 0.514, "top_candidates": [{"current_drop_pct": 0.64, "early_entry_score": 0.775, "early_reclaim_pct": 79.5, "matched_signals": 43, "recovery_stability_score": 0.794, "success_rate": 90.7, "ticker": "APP", "timing_score": 0.514, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-17T11:15:05.676568-05:00 early_entry_1115 early_entry_shadow   {"contract_symbol": "APP270122C00445000", "current_drop_pct": 0.6, "early_entry_score": 0.784, "early_reclaim_pct": 80.6, "entry_ask": 38.4, "entry_bid": 30.1, "entry_mode": "early", "entry_option_price": 34.25, "hypothetical_budget": 36575.58, "hypothetical_contracts": 10, "matched_signals": 44, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 11.0, "option_spread_pct": 24.23, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.828, "shadow_only": true, "success_rate": 90.91, "ticker": "APP", "timing_score": 0.51, "top_candidates": [{"current_drop_pct": 0.6, "early_entry_score": 0.784, "early_reclaim_pct": 80.6, "matched_signals": 44, "recovery_stability_score": 0.828, "success_rate": 90.91, "ticker": "APP", "timing_score": 0.51, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261217140504)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261217140504)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261217140504)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261217140504)

</details>
