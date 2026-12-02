# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-02 12:20:06 EST`
Last processed slot: `manage_1230`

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

- Cash: `$93,945.80`
- Equity: `$93,945.80`
- Realized PnL: `$83,945.80`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-02)

```text
ticker asset_type execution_mode          instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct           exit_reason
  PANW     option         option PANW270115C00400000     16          2026-12-01         2026-12-02       30.525     27.4725 -4884.0       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
   APP           90.00               40            1.12              3.35        426.39               118.00         0.733          pass              0.702             53.9                           0.460                6.04              1.062                  ok            True                  False
    ZS           82.50               40            0.83              1.49        257.25                85.15         0.610          pass              0.573             81.7                           0.760               38.11              3.457                  ok            True                  False
  NXPI           88.89               27            1.56              2.95        269.01                65.51         0.590          pass              0.569             53.1                           0.586                5.37              0.636                  ok            True                  False
   MAR          100.00               17            0.78              2.35        426.63                21.77         0.568          pass              0.617             37.8                           0.280                0.54              0.154                  ok            True                  False
   BKR           85.29               34            0.51              0.18         49.44                47.90         0.568          pass              0.436             25.9                           0.285                3.81              0.518                  ok            True                  False
  CDNS           81.82               22            2.11              4.60        310.16                56.99         0.560          pass              0.292             35.9                           0.609               -0.46              0.182                  ok            True                  False
  CRWD           85.00               40            0.93              1.51        232.32                74.39         0.558          pass              0.628             79.6                           0.761                5.11             -0.028                  ok            True                  False
  FAST           93.10               29            0.55              0.21         53.40                26.05         0.511          pass              0.597             23.4                           0.169               -2.13             -0.007                  ok            True                  False
  SOXL           60.00               25            6.78              2.17         44.74               318.02         0.947          pass              0.322             42.4                           0.655              -13.24             -1.252                  ok           False                  False
  DRAM           62.50               32            1.21              0.36         42.72               137.77         0.810          pass              0.434             68.9                           0.547                8.81              0.987                  ok           False                  False
  NVDA           75.00               16            3.21              3.52        154.91               128.46         0.785          pass              0.209             30.2                           0.466               -2.62              0.373                  ok           False                  False
   ADI           78.57               14            2.37              6.12        366.57               106.65         0.767          pass              0.214             37.0                           0.409               -6.05             -0.723                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    detail
2026-12-02T12:00:04.445864-05:00 early_entry_1200 early_entry_shadow                                                                                                                                                                                                                                       {"contract_symbol": "APP270115C00430000", "current_drop_pct": 0.82, "early_entry_score": 0.701, "early_reclaim_pct": 66.1, "entry_ask": 33.4, "entry_bid": 31.6, "entry_mode": "early", "entry_option_price": 32.5, "hypothetical_budget": 46972.9, "hypothetical_contracts": 14, "matched_signals": 44, "option_liquidity_status": "ok", "option_open_interest": 1167.0, "option_spread_pct": 5.54, "option_volume": 31.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.743, "shadow_only": true, "success_rate": 88.64, "ticker": "APP", "timing_score": 0.726, "top_candidates": [{"current_drop_pct": 0.82, "early_entry_score": 0.701, "early_reclaim_pct": 66.1, "matched_signals": 44, "recovery_stability_score": 0.743, "success_rate": 88.64, "ticker": "APP", "timing_score": 0.726, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-02T11:55:05.348663-05:00 early_entry_1155 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T11:50:04.358354-05:00 early_entry_1150 early_entry_shadow {"contract_symbol": "APP270115C00440000", "current_drop_pct": 0.72, "early_entry_score": 0.714, "early_reclaim_pct": 70.2, "entry_ask": 28.5, "entry_bid": 27.1, "entry_mode": "early", "entry_option_price": 27.8, "hypothetical_budget": 46972.9, "hypothetical_contracts": 16, "matched_signals": 44, "option_liquidity_status": "ok", "option_open_interest": 561.0, "option_spread_pct": 5.04, "option_volume": 21.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.778, "shadow_only": true, "success_rate": 88.64, "ticker": "APP", "timing_score": 0.73, "top_candidates": [{"current_drop_pct": 0.72, "early_entry_score": 0.714, "early_reclaim_pct": 70.2, "matched_signals": 44, "recovery_stability_score": 0.778, "success_rate": 88.64, "ticker": "APP", "timing_score": 0.73, "trend_health_status": "ok"}, {"current_drop_pct": 1.31, "early_entry_score": 0.67, "early_reclaim_pct": 60.7, "matched_signals": 32, "recovery_stability_score": 0.643, "success_rate": 90.62, "ticker": "NXPI", "timing_score": 0.575, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-02T11:45:01.420655-05:00 early_entry_1145 early_entry_shadow                                                                                                                                                                                                                                            {"contract_symbol": "APP270115C00440000", "current_drop_pct": 0.8, "early_entry_score": 0.704, "early_reclaim_pct": 66.9, "entry_ask": 28.6, "entry_bid": 27.7, "entry_mode": "early", "entry_option_price": 28.15, "hypothetical_budget": 46972.9, "hypothetical_contracts": 16, "matched_signals": 44, "option_liquidity_status": "ok", "option_open_interest": 561.0, "option_spread_pct": 3.2, "option_volume": 21.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.75, "shadow_only": true, "success_rate": 88.64, "ticker": "APP", "timing_score": 0.727, "top_candidates": [{"current_drop_pct": 0.8, "early_entry_score": 0.704, "early_reclaim_pct": 66.9, "matched_signals": 44, "recovery_stability_score": 0.75, "success_rate": 88.64, "ticker": "APP", "timing_score": 0.727, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-02T11:40:06.270965-05:00 early_entry_1140 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T11:35:01.353771-05:00 early_entry_1135 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T11:30:04.428164-05:00 early_entry_1130 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T11:25:06.226804-05:00 early_entry_1125 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T11:20:05.331290-05:00 early_entry_1120 early_entry_shadow                                                                                                                                                                                                                                        {"contract_symbol": "TTWO270115C00240000", "current_drop_pct": 0.51, "early_entry_score": 0.797, "early_reclaim_pct": 70.0, "entry_ask": 14.8, "entry_bid": 13.8, "entry_mode": "early", "entry_option_price": 14.3, "hypothetical_budget": 46972.9, "hypothetical_contracts": 32, "matched_signals": 40, "option_liquidity_status": "ok", "option_open_interest": 2058.0, "option_spread_pct": 6.99, "option_volume": 71.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.57, "shadow_only": true, "success_rate": 92.5, "ticker": "TTWO", "timing_score": 0.539, "top_candidates": [{"current_drop_pct": 0.51, "early_entry_score": 0.797, "early_reclaim_pct": 70.0, "matched_signals": 40, "recovery_stability_score": 0.57, "success_rate": 92.5, "ticker": "TTWO", "timing_score": 0.539, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-02T11:15:04.425992-05:00 early_entry_1115 early_entry_shadow                                                                                                                                                                                                                       {"contract_symbol": "NXPI270115C00270000", "current_drop_pct": 1.3, "early_entry_score": 0.67, "early_reclaim_pct": 60.9, "entry_ask": 14.7, "entry_bid": 13.3, "entry_mode": "early", "entry_option_price": 14.0, "hypothetical_budget": 46972.9, "hypothetical_contracts": 33, "matched_signals": 32, "option_liquidity_status": "low_volume", "option_open_interest": 483.0, "option_spread_pct": 10.0, "option_volume": 9.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.799, "shadow_only": true, "success_rate": 90.62, "ticker": "NXPI", "timing_score": 0.575, "top_candidates": [{"current_drop_pct": 1.3, "early_entry_score": 0.67, "early_reclaim_pct": 60.9, "matched_signals": 32, "recovery_stability_score": 0.799, "success_rate": 90.62, "ticker": "NXPI", "timing_score": 0.575, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261202122006)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261202122006)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261202122006)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261202122006)

</details>
