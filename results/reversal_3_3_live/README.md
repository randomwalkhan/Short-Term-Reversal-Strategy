# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-16 10:40:04 EST`
Last processed slot: `manage_1030`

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
  CHTR           94.44               36            1.25              1.52        172.82                66.50         0.559          pass              0.728             37.9                           0.371               12.47              1.598                                 ok            True                  False
  VRSK           92.00               25            0.97              1.41        206.71                31.43         0.501          pass              0.628             52.7                           0.607                0.31              0.413                                 ok            True                  False
  INSM           86.96               46            0.00              0.00        170.20                82.18         0.708          pass              0.756            100.0                           0.652               -0.23             -0.024                                 ok           False                  False
  DXCM           88.10               42            0.35              0.19         76.68                72.06         0.612          pass              0.733             85.3                           0.759              -10.11             -0.036                                 ok           False                  False
   KHC           88.89                9            1.02              0.17         23.57                34.31         0.602          pass              0.446             49.5                           0.609               -6.95             -0.755 downtrend_blocked_slope_and_streak           False                  False
  COST           66.67                6            0.14              0.97       1011.39                18.23         0.600          pass              0.332             90.6                           0.863               -7.33             -0.906 downtrend_blocked_slope_and_streak           False                  False
   PEP           83.33                6            1.26              1.21        136.84                22.90         0.571          pass              0.270             41.2                           0.665               -3.03             -0.214           downtrend_blocked_streak           False                  False
   EXC           80.00               10            0.50              0.15         42.74                14.45         0.562          pass              0.213             52.3                           0.548               -6.82             -0.850 downtrend_blocked_slope_and_streak           False                  False
  SHOP           88.10               42            0.40              0.47        168.32                70.33         0.558          pass              0.718             82.0                           0.733               17.74              1.935                                 ok           False                  False
   ADP           93.33               15            0.76              1.61        300.02                21.95         0.553          pass              0.633             62.9                           0.766               -5.34             -0.541 downtrend_blocked_slope_and_streak           False                  False
  TTWO          100.00                8            3.69              5.36        205.38                62.85         0.551          pass              0.467              4.1                           0.169              -16.76             -1.512            downtrend_blocked_slope           False                  False
  SBUX           84.62               13            1.42              1.02        102.46                27.29         0.535          pass              0.307             36.8                           0.634               -7.79             -0.866 downtrend_blocked_slope_and_streak           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           detail
2026-12-16T10:40:04.985597-05:00 early_entry_1040 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T10:35:06.654898-05:00 early_entry_1035 early_entry_shadow {"contract_symbol": "DXCM270122C00076000", "current_drop_pct": 0.51, "early_entry_score": 0.712, "early_reclaim_pct": 78.7, "entry_ask": 5.3, "entry_bid": 3.7, "entry_mode": "early", "entry_option_price": 4.5, "hypothetical_budget": 36575.58, "hypothetical_contracts": 81, "matched_signals": 42, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 0.0, "option_spread_pct": 35.56, "option_volume": 0.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.706, "shadow_only": true, "success_rate": 88.1, "ticker": "DXCM", "timing_score": 0.603, "top_candidates": [{"current_drop_pct": 0.51, "early_entry_score": 0.712, "early_reclaim_pct": 78.7, "matched_signals": 42, "recovery_stability_score": 0.706, "success_rate": 88.1, "ticker": "DXCM", "timing_score": 0.603, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-16T10:30:06.906712-05:00 early_entry_1030 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T10:25:05.093895-05:00 early_entry_1025 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T10:20:05.044880-05:00 early_entry_1020 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T10:15:06.630071-05:00 early_entry_1015 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T10:10:06.767117-05:00 early_entry_1010 early_entry_shadow                                                                                                                                                                                                                                                        {"current_drop_pct": 0.55, "early_entry_score": 0.722, "early_reclaim_pct": 76.6, "entry_mode": "early", "error": "CPRT: no call expiries found in the 21-40 trading-day window.", "matched_signals": 38, "reason": "shadow_option_unavailable", "recovery_stability_score": 0.731, "shadow_only": true, "success_rate": 89.47, "ticker": "CPRT", "timing_score": 0.526, "top_candidates": [{"current_drop_pct": 0.55, "early_entry_score": 0.722, "early_reclaim_pct": 76.6, "matched_signals": 38, "recovery_stability_score": 0.731, "success_rate": 89.47, "ticker": "CPRT", "timing_score": 0.526, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-16T10:05:05.027733-05:00 early_entry_1005 early_entry_shadow                                                                                                                                                                                                                                                          {"current_drop_pct": 0.57, "early_entry_score": 0.72, "early_reclaim_pct": 76.0, "entry_mode": "early", "error": "CPRT: no call expiries found in the 21-40 trading-day window.", "matched_signals": 38, "reason": "shadow_option_unavailable", "recovery_stability_score": 0.745, "shadow_only": true, "success_rate": 89.47, "ticker": "CPRT", "timing_score": 0.525, "top_candidates": [{"current_drop_pct": 0.57, "early_entry_score": 0.72, "early_reclaim_pct": 76.0, "matched_signals": 38, "recovery_stability_score": 0.745, "success_rate": 89.47, "ticker": "CPRT", "timing_score": 0.525, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-16T10:00:04.886401-05:00 early_entry_1000 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T09:50:05.083037-05:00      manage_1000               exit                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"asset_type": "option", "contract_symbol": "PEP270115C00140000", "fill_price": 2.682, "pnl": -3844.2, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "PEP"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261216104004)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261216104004)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261216104004)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261216104004)

</details>
