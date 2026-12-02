# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-02 14:30:05 EST`
Last processed slot: `manage_1430`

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
   APP           88.64               44            0.84              2.52        426.74               118.00         0.725          pass              0.698             65.2                           0.557                6.34              1.075                  ok            True                   True
  NXPI           87.50               24            1.76              3.32        268.85                65.51         0.595          pass              0.494             47.2                           0.325                5.15              0.627                  ok            True                  False
  CDNS           81.82               22            2.03              4.43        310.23                56.99         0.565          pass              0.300             38.4                           0.598               -0.38              0.186                  ok            True                  False
  SOXL           62.96               27            5.11              1.63         44.97               318.02         0.963          pass              0.379             56.5                           0.638              -11.69             -1.172                  ok           False                  False
  DRAM           62.50               32            1.11              0.33         42.74               137.77         0.814          pass              0.443             71.6                           0.468                8.93              0.992                  ok           False                  False
  NVDA           68.42               19            2.21              2.41        155.39               128.46         0.809          pass              0.297             52.1                           0.625               -1.60              0.420                  ok           False                  False
    MU           70.73               41            0.07              0.36        731.43               141.08         0.804          pass              0.575             98.2                           0.506                2.62              0.256                  ok           False                  False
  MRVL           80.49               41            0.32              0.34        153.52               131.74         0.767          pass              0.579             96.4                           0.749                2.99              0.618                  ok           False                  False
   ADI           77.78                9            3.44              8.89        365.38               106.65         0.741          pass              0.100              8.6                           0.121               -7.08             -0.773                  ok           False                  False
  MPWR           63.16               19            3.07             30.67       1412.63               126.99         0.737          pass              0.254             40.2                           0.318                4.90              0.650                  ok           False                  False
   STX           69.23               39            0.99              4.12        591.88               126.69         0.729          pass              0.505             79.4                           0.381               16.53              1.529                  ok           False                  False
  LRCX           69.23               26            2.33              3.37        205.36               116.40         0.721          pass              0.352             57.9                           0.688               -4.13             -0.369                  ok           False                  False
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

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261202143005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261202143005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261202143005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261202143005)

</details>
