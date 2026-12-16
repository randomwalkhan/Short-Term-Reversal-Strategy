# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-16 10:45:06 EST`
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

## Today's Closed Trades (2026-12-16)

```text
ticker asset_type execution_mode         instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct           exit_reason
   PEP     option         option PEP270115C00140000    129          2026-12-15         2026-12-16         2.98       2.682 -3844.2       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
  CHTR           94.59               37            0.87              1.06        173.02                66.50         0.576          pass              0.797             56.9                           0.552               12.91              1.616                                 ok            True                  False
  VRSK           92.86               28            0.57              0.82        206.96                31.43         0.507          pass              0.731             72.4                           0.733                0.72              0.431                                 ok            True                  False
  INSM           86.96               46            0.02              0.02        170.19                82.18         0.707          pass              0.704             82.5                           0.466               -0.25             -0.025                                 ok           False                  False
  DXCM           86.05               43            0.19              0.10         76.72                72.06         0.613          pass              0.699             92.1                           0.814               -9.96             -0.028                                 ok           False                  False
  COST           66.67                6            0.12              0.86       1011.44                18.23         0.601          pass              0.335             91.7                           0.841               -7.31             -0.905 downtrend_blocked_slope_and_streak           False                  False
   KHC           87.50                8            1.12              0.19         23.56                34.31         0.600          pass              0.393             44.2                           0.623               -7.05             -0.760 downtrend_blocked_slope_and_streak           False                  False
   PEP           75.00                4            1.36              1.31        136.80                22.90         0.565          pass              0.166             36.5                           0.656               -3.13             -0.218           downtrend_blocked_streak           False                  False
  SHOP           88.10               42            0.31              0.36        168.37                70.33         0.564          pass              0.731             86.3                           0.692               17.85              1.940                                 ok           False                  False
   EXC           80.00               10            0.50              0.15         42.74                14.45         0.562          pass              0.214             52.5                           0.545               -6.82             -0.850 downtrend_blocked_slope_and_streak           False                  False
  TTWO          100.00                8            3.60              5.23        205.44                62.85         0.556          pass              0.479              7.9                           0.179              -16.68             -1.508            downtrend_blocked_slope           False                  False
   TRI           90.00               10            2.28              1.59         99.06                44.03         0.548          pass              0.398             25.7                           0.449              -11.35             -1.101 downtrend_blocked_slope_and_streak           False                  False
   ADP           94.74               19            0.61              1.28        300.16                21.95         0.538          pass              0.719             70.6                           0.789               -5.19             -0.534 downtrend_blocked_slope_and_streak           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           detail
2026-12-16T10:45:06.965708-05:00 early_entry_1045 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T10:40:04.985597-05:00 early_entry_1040 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T10:35:06.654898-05:00 early_entry_1035 early_entry_shadow {"contract_symbol": "DXCM270122C00076000", "current_drop_pct": 0.51, "early_entry_score": 0.712, "early_reclaim_pct": 78.7, "entry_ask": 5.3, "entry_bid": 3.7, "entry_mode": "early", "entry_option_price": 4.5, "hypothetical_budget": 36575.58, "hypothetical_contracts": 81, "matched_signals": 42, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 0.0, "option_spread_pct": 35.56, "option_volume": 0.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.706, "shadow_only": true, "success_rate": 88.1, "ticker": "DXCM", "timing_score": 0.603, "top_candidates": [{"current_drop_pct": 0.51, "early_entry_score": 0.712, "early_reclaim_pct": 78.7, "matched_signals": 42, "recovery_stability_score": 0.706, "success_rate": 88.1, "ticker": "DXCM", "timing_score": 0.603, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-16T10:30:06.906712-05:00 early_entry_1030 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T10:25:05.093895-05:00 early_entry_1025 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T10:20:05.044880-05:00 early_entry_1020 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T10:15:06.630071-05:00 early_entry_1015 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T10:10:06.767117-05:00 early_entry_1010 early_entry_shadow                                                                                                                                                                                                                                                        {"current_drop_pct": 0.55, "early_entry_score": 0.722, "early_reclaim_pct": 76.6, "entry_mode": "early", "error": "CPRT: no call expiries found in the 21-40 trading-day window.", "matched_signals": 38, "reason": "shadow_option_unavailable", "recovery_stability_score": 0.731, "shadow_only": true, "success_rate": 89.47, "ticker": "CPRT", "timing_score": 0.526, "top_candidates": [{"current_drop_pct": 0.55, "early_entry_score": 0.722, "early_reclaim_pct": 76.6, "matched_signals": 38, "recovery_stability_score": 0.731, "success_rate": 89.47, "ticker": "CPRT", "timing_score": 0.526, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-16T10:05:05.027733-05:00 early_entry_1005 early_entry_shadow                                                                                                                                                                                                                                                          {"current_drop_pct": 0.57, "early_entry_score": 0.72, "early_reclaim_pct": 76.0, "entry_mode": "early", "error": "CPRT: no call expiries found in the 21-40 trading-day window.", "matched_signals": 38, "reason": "shadow_option_unavailable", "recovery_stability_score": 0.745, "shadow_only": true, "success_rate": 89.47, "ticker": "CPRT", "timing_score": 0.525, "top_candidates": [{"current_drop_pct": 0.57, "early_entry_score": 0.72, "early_reclaim_pct": 76.0, "matched_signals": 38, "recovery_stability_score": 0.745, "success_rate": 89.47, "ticker": "CPRT", "timing_score": 0.525, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-16T10:00:04.886401-05:00 early_entry_1000 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261216104506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261216104506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261216104506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261216104506)

</details>
