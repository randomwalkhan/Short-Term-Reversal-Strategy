# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-16 11:05:06 EST`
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
  CHTR           94.59               37            0.88              1.06        173.01                66.50         0.575          pass              0.796             56.6                           0.665               12.90              1.616                                 ok            True                  False
  SHOP           86.84               38            0.78              0.92        168.13                70.33         0.560          pass              0.621             65.2                           0.388               17.29              1.918                                 ok            True                  False
  NVDA           64.10               39            0.33              0.27        119.10               125.95         0.769          pass              0.285              4.9                           0.185              -21.68             -2.353 downtrend_blocked_slope_and_streak           False                  False
  INSM           85.37               41            0.06              0.07        170.17                82.18         0.728          pass              0.566             50.0                           0.291               -0.29             -0.027                                 ok           False                  False
    ZS           81.82               44            0.02              0.04        258.46                98.44         0.655          pass              0.607             97.5                           0.513               -2.46             -1.309 downtrend_blocked_slope_and_streak           False                  False
  CRWD           85.11               47            0.01              0.02        231.74                88.19         0.600          pass              0.692             98.6                           0.509               -3.15             -1.355 downtrend_blocked_slope_and_streak           False                  False
   KHC           87.50                8            1.12              0.19         23.56                34.31         0.600          pass              0.393             44.2                           0.576               -7.05             -0.760 downtrend_blocked_slope_and_streak           False                  False
   PEP           83.33                6            1.20              1.15        136.87                22.90         0.574          pass              0.278             43.8                           0.652               -2.97             -0.211           downtrend_blocked_streak           False                  False
   HON          100.00               15            1.58              2.40        216.25                32.21         0.554          pass              0.548             19.9                           0.258               -9.49             -0.914            downtrend_blocked_slope           False                  False
   EXC           76.92               13            0.30              0.09         42.76                14.45         0.550          pass              0.289             71.3                           0.660               -6.63             -0.841 downtrend_blocked_slope_and_streak           False                  False
 CMCSA          100.00                5            2.89              0.52         25.57                38.99         0.548          pass              0.490             11.8                           0.338               -0.97              0.312                                 ok           False                  False
   TRI           90.91               11            2.20              1.53         99.08                44.03         0.547          pass              0.438             28.4                           0.607              -11.27             -1.097 downtrend_blocked_slope_and_streak           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           detail
2026-12-16T11:05:06.601211-05:00 early_entry_1105 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T11:00:05.871031-05:00 early_entry_1100 early_entry_shadow    {"contract_symbol": "CHTR270122C00170000", "current_drop_pct": 0.61, "early_entry_score": 0.857, "early_reclaim_pct": 69.7, "entry_ask": 15.6, "entry_bid": 10.9, "entry_mode": "early", "entry_option_price": 13.25, "hypothetical_budget": 36575.58, "hypothetical_contracts": 27, "matched_signals": 39, "option_liquidity_status": "low_open_interest,wide_spread", "option_open_interest": 23.0, "option_spread_pct": 35.47, "option_volume": 20.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.759, "shadow_only": true, "success_rate": 94.87, "ticker": "CHTR", "timing_score": 0.579, "top_candidates": [{"current_drop_pct": 0.61, "early_entry_score": 0.857, "early_reclaim_pct": 69.7, "matched_signals": 39, "recovery_stability_score": 0.759, "success_rate": 94.87, "ticker": "CHTR", "timing_score": 0.579, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-16T10:55:05.099348-05:00 early_entry_1055 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T10:50:06.423678-05:00 early_entry_1050 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T10:45:06.965708-05:00 early_entry_1045 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T10:40:04.985597-05:00 early_entry_1040 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T10:35:06.654898-05:00 early_entry_1035 early_entry_shadow {"contract_symbol": "DXCM270122C00076000", "current_drop_pct": 0.51, "early_entry_score": 0.712, "early_reclaim_pct": 78.7, "entry_ask": 5.3, "entry_bid": 3.7, "entry_mode": "early", "entry_option_price": 4.5, "hypothetical_budget": 36575.58, "hypothetical_contracts": 81, "matched_signals": 42, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 0.0, "option_spread_pct": 35.56, "option_volume": 0.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.706, "shadow_only": true, "success_rate": 88.1, "ticker": "DXCM", "timing_score": 0.603, "top_candidates": [{"current_drop_pct": 0.51, "early_entry_score": 0.712, "early_reclaim_pct": 78.7, "matched_signals": 42, "recovery_stability_score": 0.706, "success_rate": 88.1, "ticker": "DXCM", "timing_score": 0.603, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-16T10:30:06.906712-05:00 early_entry_1030 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T10:25:05.093895-05:00 early_entry_1025 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-16T10:20:05.044880-05:00 early_entry_1020 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261216110506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261216110506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261216110506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261216110506)

</details>
