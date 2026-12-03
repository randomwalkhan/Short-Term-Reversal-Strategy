# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-03 10:55:05 EST`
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
  UPRO           84.38               32            0.88              0.79        127.31                95.64         0.722          pass              0.568             77.6                           0.650                0.89              0.958                  ok            True                  False
  AMGN          100.00               14            0.97              3.28        480.99                35.54         0.613          pass              0.514              8.7                           0.160                8.24              0.982                  ok            True                  False
  ABNB           86.36               22            1.57              2.03        183.45                56.95         0.598          pass              0.440             43.4                           0.530                0.67              0.556                  ok            True                  False
   KDP           80.00               20            1.01              0.25         35.01                43.78         0.574          pass              0.274             50.0                           0.269               -0.70             -0.070                  ok            True                  False
  VRTX           90.91               11            1.96              7.41        536.69                40.09         0.568          pass              0.380              8.6                           0.158               -1.34             -0.025                  ok            True                  False
  PYPL          100.00               13            2.03              0.84         58.63                36.83         0.546          pass              0.565             30.1                           0.278               -0.16              0.636                  ok            True                  False
  SHOP           84.85               33            1.27              1.26        142.02                67.83         0.544          pass              0.529             64.1                           0.800                0.96              0.775                  ok            True                  False
   MAR          100.00               23            0.53              1.58        426.48                21.78         0.543          pass              0.726             61.6                           0.375               -0.06              0.281                  ok            True                  False
   KHC           90.00               10            2.15              0.39         25.39                34.42         0.537          pass              0.336              5.2                           0.216               -1.73             -0.001                  ok            True                  False
   CSX           96.43               28            0.52              0.19         52.50                28.22         0.535          pass              0.745             57.0                           0.618                2.18              0.537                  ok            True                  False
  ORLY          100.00               10            1.62              1.06         92.63                19.76         0.535          pass              0.455              0.7                           0.093               -1.93             -0.043                  ok            True                  False
  ODFL           88.89               18            1.57              2.02        183.21                37.39         0.530          pass              0.510             55.6                           0.693                3.63              0.690                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      detail
2026-12-03T10:55:05.812041-05:00 early_entry_1055 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-03T10:50:05.617247-05:00 early_entry_1050 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-03T10:45:06.711354-05:00 early_entry_1045 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-03T10:40:05.954537-05:00 early_entry_1040 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-03T10:35:05.605152-05:00 early_entry_1035 early_entry_shadow                                                                                                                                                                                                                                       {"contract_symbol": "REGN270115C00990000", "current_drop_pct": 0.54, "early_entry_score": 0.798, "early_reclaim_pct": 60.0, "entry_ask": 53.0, "entry_bid": 46.4, "entry_mode": "early", "entry_option_price": 49.7, "hypothetical_budget": 44770.9, "hypothetical_contracts": 9, "matched_signals": 37, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 6.0, "option_spread_pct": 13.28, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.58, "shadow_only": true, "success_rate": 94.59, "ticker": "REGN", "timing_score": 0.487, "top_candidates": [{"current_drop_pct": 0.54, "early_entry_score": 0.798, "early_reclaim_pct": 60.0, "matched_signals": 37, "recovery_stability_score": 0.58, "success_rate": 94.59, "ticker": "REGN", "timing_score": 0.487, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-03T10:30:04.554641-05:00 early_entry_1030 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-03T10:25:06.132603-05:00 early_entry_1025 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-03T10:20:05.634426-05:00 early_entry_1020 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-03T10:15:05.631293-05:00 early_entry_1015 early_entry_shadow                                                                                                                                                                                                                                                       {"contract_symbol": "HON270115C00230000", "current_drop_pct": 0.68, "early_entry_score": 0.731, "early_reclaim_pct": 62.6, "entry_ask": 13.2, "entry_bid": 11.6, "entry_mode": "early", "entry_option_price": 12.4, "hypothetical_budget": 44770.9, "hypothetical_contracts": 36, "matched_signals": 30, "option_liquidity_status": "low_volume", "option_open_interest": 1316.0, "option_spread_pct": 12.9, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.666, "shadow_only": true, "success_rate": 93.33, "ticker": "HON", "timing_score": 0.537, "top_candidates": [{"current_drop_pct": 0.68, "early_entry_score": 0.731, "early_reclaim_pct": 62.6, "matched_signals": 30, "recovery_stability_score": 0.666, "success_rate": 93.33, "ticker": "HON", "timing_score": 0.537, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-03T10:10:05.937607-05:00 early_entry_1010 early_entry_shadow {"contract_symbol": "GEHC270115C00082500", "current_drop_pct": 0.78, "early_entry_score": 0.76, "early_reclaim_pct": 67.0, "entry_ask": 3.6, "entry_bid": 2.65, "entry_mode": "early", "entry_option_price": 3.125, "hypothetical_budget": 44770.9, "hypothetical_contracts": 143, "matched_signals": 32, "option_liquidity_status": "low_volume,wide_spread", "option_open_interest": 430.0, "option_spread_pct": 30.4, "option_volume": 3.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.789, "shadow_only": true, "success_rate": 93.75, "ticker": "GEHC", "timing_score": 0.458, "top_candidates": [{"current_drop_pct": 0.78, "early_entry_score": 0.76, "early_reclaim_pct": 67.0, "matched_signals": 32, "recovery_stability_score": 0.789, "success_rate": 93.75, "ticker": "GEHC", "timing_score": 0.458, "trend_health_status": "ok"}, {"current_drop_pct": 0.54, "early_entry_score": 0.675, "early_reclaim_pct": 66.7, "matched_signals": 32, "recovery_stability_score": 0.684, "success_rate": 90.62, "ticker": "WMT", "timing_score": 0.451, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261203105505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261203105505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261203105505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261203105505)

</details>
