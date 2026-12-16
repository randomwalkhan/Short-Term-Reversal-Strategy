# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-16 11:35:06 EST`
Last processed slot: `manage_1130`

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
  CHTR           95.00               40            0.59              0.72        173.16                66.50         0.573          pass              0.869             70.6                           0.655               13.22              1.629                                 ok            True                   True
  SHOP           83.33               30            1.37              1.62        167.83                70.33         0.572          pass              0.395             38.6                           0.292               16.59              1.891                                 ok            True                  False
  SNPS           83.78               37            0.50              1.57        446.55                65.35         0.565          pass              0.440             34.3                           0.205                4.13              0.861                                 ok            True                  False
  NVDA           64.10               39            0.39              0.33        119.08               125.95         0.763          pass              0.424             51.5                           0.314              -21.73             -2.356 downtrend_blocked_slope_and_streak           False                  False
  INSM           86.36               44            0.04              0.05        170.18                82.18         0.715          pass              0.636             65.0                           0.438               -0.28             -0.026                                 ok           False                  False
    ZS           80.49               41            0.45              0.81        258.13                98.44         0.643          pass              0.488             70.4                           0.560               -2.88             -1.328 downtrend_blocked_slope_and_streak           False                  False
   KHC           91.67               12            0.73              0.12         23.59                34.31         0.604          pass              0.576             63.9                           0.751               -6.68             -0.742 downtrend_blocked_slope_and_streak           False                  False
  CRWD           83.72               43            0.43              0.69        231.45                88.19         0.591          pass              0.579             73.6                           0.574               -3.55             -1.374 downtrend_blocked_slope_and_streak           False                  False
   PEP           90.00               10            0.96              0.92        136.97                22.90         0.573          pass              0.490             55.2                           0.709               -2.73             -0.200           downtrend_blocked_streak           False                  False
  FTNT           85.71               42            0.10              0.13        171.55                73.05         0.562          pass              0.679             90.2                           0.606               15.95              0.652                                 ok           False                  False
   TRI           93.33               15            1.61              1.12         99.26                44.03         0.559          pass              0.587             47.5                           0.686              -10.74             -1.070 downtrend_blocked_slope_and_streak           False                  False
  SBUX           88.89                9            1.60              1.16        102.41                27.29         0.557          pass              0.378             28.6                           0.228               -7.96             -0.874 downtrend_blocked_slope_and_streak           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               detail
2026-12-16T11:35:06.009495-05:00 early_entry_1135 early_entry_shadow          {"contract_symbol": "CHTR270122C00170000", "current_drop_pct": 0.59, "early_entry_score": 0.869, "early_reclaim_pct": 70.6, "entry_ask": 15.6, "entry_bid": 10.9, "entry_mode": "early", "entry_option_price": 13.25, "hypothetical_budget": 36575.58, "hypothetical_contracts": 27, "matched_signals": 40, "option_liquidity_status": "low_open_interest,wide_spread", "option_open_interest": 23.0, "option_spread_pct": 35.47, "option_volume": 20.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.655, "shadow_only": true, "success_rate": 95.0, "ticker": "CHTR", "timing_score": 0.573, "top_candidates": [{"current_drop_pct": 0.59, "early_entry_score": 0.869, "early_reclaim_pct": 70.6, "matched_signals": 40, "recovery_stability_score": 0.655, "success_rate": 95.0, "ticker": "CHTR", "timing_score": 0.573, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-16T11:30:05.751236-05:00 early_entry_1130 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T11:25:05.655769-05:00 early_entry_1125 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T11:20:06.977553-05:00 early_entry_1120 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T11:15:06.025396-05:00 early_entry_1115 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T11:10:05.915246-05:00 early_entry_1110 early_entry_shadow {"contract_symbol": "CHTR270122C00175000", "current_drop_pct": 0.51, "early_entry_score": 0.882, "early_reclaim_pct": 74.9, "entry_ask": 12.7, "entry_bid": 8.7, "entry_mode": "early", "entry_option_price": 10.7, "hypothetical_budget": 36575.58, "hypothetical_contracts": 34, "matched_signals": 41, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 2.0, "option_spread_pct": 37.38, "option_volume": 0.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.758, "shadow_only": true, "success_rate": 95.12, "ticker": "CHTR", "timing_score": 0.572, "top_candidates": [{"current_drop_pct": 0.51, "early_entry_score": 0.882, "early_reclaim_pct": 74.9, "matched_signals": 41, "recovery_stability_score": 0.758, "success_rate": 95.12, "ticker": "CHTR", "timing_score": 0.572, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-16T11:05:06.601211-05:00 early_entry_1105 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T11:00:05.871031-05:00 early_entry_1100 early_entry_shadow        {"contract_symbol": "CHTR270122C00170000", "current_drop_pct": 0.61, "early_entry_score": 0.857, "early_reclaim_pct": 69.7, "entry_ask": 15.6, "entry_bid": 10.9, "entry_mode": "early", "entry_option_price": 13.25, "hypothetical_budget": 36575.58, "hypothetical_contracts": 27, "matched_signals": 39, "option_liquidity_status": "low_open_interest,wide_spread", "option_open_interest": 23.0, "option_spread_pct": 35.47, "option_volume": 20.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.759, "shadow_only": true, "success_rate": 94.87, "ticker": "CHTR", "timing_score": 0.579, "top_candidates": [{"current_drop_pct": 0.61, "early_entry_score": 0.857, "early_reclaim_pct": 69.7, "matched_signals": 39, "recovery_stability_score": 0.759, "success_rate": 94.87, "ticker": "CHTR", "timing_score": 0.579, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-16T10:55:05.099348-05:00 early_entry_1055 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T10:50:06.423678-05:00 early_entry_1050 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261216113506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261216113506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261216113506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261216113506)

</details>
