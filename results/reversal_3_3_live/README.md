# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-16 11:00:05 EST`
Last processed slot: `manage_1100`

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
  CHTR           94.87               39            0.61              0.74        173.15                66.50         0.579          pass              0.857             69.7                           0.759               13.20              1.628                                 ok            True                   True
  INSM           86.67               45            0.03              0.04        170.18                82.18         0.711          pass              0.666             72.5                           0.384               -0.27             -0.025                                 ok           False                  False
    ZS           81.82               44            0.05              0.10        258.44                98.44         0.659          pass              0.557             80.8                           0.464               -2.49             -1.310 downtrend_blocked_slope_and_streak           False                  False
   KHC           88.89                9            1.02              0.17         23.57                34.31         0.602          pass              0.446             49.5                           0.603               -6.95             -0.755 downtrend_blocked_slope_and_streak           False                  False
  FTNT           85.71               42            0.03              0.04        171.58                73.05         0.576          pass              0.410              0.0                           0.190               16.03              0.655                                 ok           False                  False
   PEP           87.50                8            1.12              1.08        136.90                22.90         0.573          pass              0.400             47.5                           0.672               -2.90             -0.208           downtrend_blocked_streak           False                  False
  SHOP           88.10               42            0.47              0.56        168.28                70.33         0.554          pass              0.707             78.7                           0.591               17.65              1.932                                 ok           False                  False
   TRI           90.91               11            2.15              1.50         99.10                44.03         0.550          pass              0.443             30.1                           0.632              -11.22             -1.095 downtrend_blocked_slope_and_streak           False                  False
   EXC           72.73               11            0.41              0.12         42.75                14.45         0.550          pass              0.246             61.4                           0.580               -6.73             -0.846 downtrend_blocked_slope_and_streak           False                  False
  TTWO          100.00                6            3.97              5.78        205.20                62.85         0.546          pass              0.460              1.9                           0.141              -17.00             -1.525            downtrend_blocked_slope           False                  False
   HON           94.12               17            1.48              2.26        216.31                32.21         0.538          pass              0.551             24.6                           0.316               -9.41             -0.910            downtrend_blocked_slope           False                  False
  SBUX           87.50               16            1.14              0.82        102.55                27.29         0.537          pass              0.442             49.4                           0.721               -7.53             -0.853 downtrend_blocked_slope_and_streak           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           detail
2026-12-16T11:00:05.871031-05:00 early_entry_1100 early_entry_shadow    {"contract_symbol": "CHTR270122C00170000", "current_drop_pct": 0.61, "early_entry_score": 0.857, "early_reclaim_pct": 69.7, "entry_ask": 15.6, "entry_bid": 10.9, "entry_mode": "early", "entry_option_price": 13.25, "hypothetical_budget": 36575.58, "hypothetical_contracts": 27, "matched_signals": 39, "option_liquidity_status": "low_open_interest,wide_spread", "option_open_interest": 23.0, "option_spread_pct": 35.47, "option_volume": 20.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.759, "shadow_only": true, "success_rate": 94.87, "ticker": "CHTR", "timing_score": 0.579, "top_candidates": [{"current_drop_pct": 0.61, "early_entry_score": 0.857, "early_reclaim_pct": 69.7, "matched_signals": 39, "recovery_stability_score": 0.759, "success_rate": 94.87, "ticker": "CHTR", "timing_score": 0.579, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-16T10:55:05.099348-05:00 early_entry_1055 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T10:50:06.423678-05:00 early_entry_1050 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T10:45:06.965708-05:00 early_entry_1045 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T10:40:04.985597-05:00 early_entry_1040 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T10:35:06.654898-05:00 early_entry_1035 early_entry_shadow {"contract_symbol": "DXCM270122C00076000", "current_drop_pct": 0.51, "early_entry_score": 0.712, "early_reclaim_pct": 78.7, "entry_ask": 5.3, "entry_bid": 3.7, "entry_mode": "early", "entry_option_price": 4.5, "hypothetical_budget": 36575.58, "hypothetical_contracts": 81, "matched_signals": 42, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 0.0, "option_spread_pct": 35.56, "option_volume": 0.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.706, "shadow_only": true, "success_rate": 88.1, "ticker": "DXCM", "timing_score": 0.603, "top_candidates": [{"current_drop_pct": 0.51, "early_entry_score": 0.712, "early_reclaim_pct": 78.7, "matched_signals": 42, "recovery_stability_score": 0.706, "success_rate": 88.1, "ticker": "DXCM", "timing_score": 0.603, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-16T10:30:06.906712-05:00 early_entry_1030 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T10:25:05.093895-05:00 early_entry_1025 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T10:20:05.044880-05:00 early_entry_1020 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T10:15:06.630071-05:00 early_entry_1015 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261216110005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261216110005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261216110005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261216110005)

</details>
