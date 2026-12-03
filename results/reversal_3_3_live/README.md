# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-03 11:15:04 EST`
Last processed slot: `early_entry_1115`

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

- Cash: `$89,541.80`
- Equity: `$89,541.80`
- Realized PnL: `$79,541.80`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-03)

```text
ticker asset_type execution_mode         instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct           exit_reason
   APP     option         option APP270115C00420000     12          2026-12-02         2026-12-03         36.7       33.03 -4404.0       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  AMGN          100.00               16            0.85              2.87        481.17                35.54         0.607          pass              0.596             31.6                           0.358                8.38              0.988                  ok            True                  False
  ABNB           88.46               26            1.41              1.81        183.54                56.95         0.585          pass              0.539             49.4                           0.628                0.84              0.564                  ok            True                  False
  SHOP           86.11               36            0.92              0.92        142.17                67.83         0.548          pass              0.613             74.0                           0.850                1.31              0.791                  ok            True                  False
  PYPL          100.00               16            1.70              0.70         58.69                36.83         0.546          pass              0.618             41.2                           0.597                0.16              0.651                  ok            True                  False
   MAR          100.00               23            0.54              1.60        426.47                21.78         0.542          pass              0.724             61.1                           0.418               -0.07              0.281                  ok            True                  False
   PEP           83.33               12            1.59              1.58        140.69                24.31         0.524          pass              0.187             10.7                           0.191               -1.94              0.024                  ok            True                  False
   ADP           81.82               11            1.67              3.71        315.57                20.96         0.518          pass              0.175             22.6                           0.460                2.06              0.477                  ok            True                  False
   KHC           94.12               17            1.84              0.33         25.41                34.42         0.514          pass              0.543             22.9                           0.322               -1.42              0.013                  ok            True                  False
  ODFL           88.46               26            1.05              1.35        183.49                37.39         0.510          pass              0.594             70.3                           0.764                4.18              0.714                  ok            True                  False
   ROP           80.00               15            1.44              4.93        486.39                26.92         0.508          pass              0.257             57.7                           0.501                2.25              0.537                  ok            True                  False
  AMZN           82.14               28            1.20              2.20        261.53                45.41         0.503          pass              0.398             56.8                           0.745               -3.14              0.124                  ok            True                  False
  MDLZ          100.00               20            1.00              0.47         66.76                18.27         0.501          pass              0.598             27.2                           0.259               -0.42              0.090                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        detail
2026-12-03T11:15:04.704317-05:00 early_entry_1115 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-03T11:10:05.746829-05:00 early_entry_1110 early_entry_shadow {"contract_symbol": "SHOP270115C00145000", "current_drop_pct": 0.54, "early_entry_score": 0.724, "early_reclaim_pct": 84.7, "entry_ask": 8.4, "entry_bid": 7.95, "entry_mode": "early", "entry_option_price": 8.175, "hypothetical_budget": 44770.9, "hypothetical_contracts": 54, "matched_signals": 42, "option_liquidity_status": "ok", "option_open_interest": 3611.0, "option_spread_pct": 5.5, "option_volume": 48.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.944, "shadow_only": true, "success_rate": 88.1, "ticker": "SHOP", "timing_score": 0.536, "top_candidates": [{"current_drop_pct": 0.54, "early_entry_score": 0.724, "early_reclaim_pct": 84.7, "matched_signals": 42, "recovery_stability_score": 0.944, "success_rate": 88.1, "ticker": "SHOP", "timing_score": 0.536, "trend_health_status": "ok"}, {"current_drop_pct": 0.84, "early_entry_score": 0.693, "early_reclaim_pct": 71.3, "matched_signals": 44, "recovery_stability_score": 0.747, "success_rate": 88.64, "ticker": "DASH", "timing_score": 0.487, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-03T11:05:04.807000-05:00 early_entry_1105 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-03T11:00:06.663536-05:00 early_entry_1100 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-03T10:55:05.812041-05:00 early_entry_1055 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-03T10:50:05.617247-05:00 early_entry_1050 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-03T10:45:06.711354-05:00 early_entry_1045 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-03T10:40:05.954537-05:00 early_entry_1040 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-03T10:35:05.605152-05:00 early_entry_1035 early_entry_shadow                                                                                                                                                                                                         {"contract_symbol": "REGN270115C00990000", "current_drop_pct": 0.54, "early_entry_score": 0.798, "early_reclaim_pct": 60.0, "entry_ask": 53.0, "entry_bid": 46.4, "entry_mode": "early", "entry_option_price": 49.7, "hypothetical_budget": 44770.9, "hypothetical_contracts": 9, "matched_signals": 37, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 6.0, "option_spread_pct": 13.28, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.58, "shadow_only": true, "success_rate": 94.59, "ticker": "REGN", "timing_score": 0.487, "top_candidates": [{"current_drop_pct": 0.54, "early_entry_score": 0.798, "early_reclaim_pct": 60.0, "matched_signals": 37, "recovery_stability_score": 0.58, "success_rate": 94.59, "ticker": "REGN", "timing_score": 0.487, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-03T10:30:04.554641-05:00 early_entry_1030 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261203111504)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261203111504)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261203111504)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261203111504)

</details>
