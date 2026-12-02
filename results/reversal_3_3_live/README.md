# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-02 11:10:02 EST`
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
   ADI           82.35               17            2.19              5.66        366.77               106.65         0.764          pass              0.311             41.8                           0.602               -5.88             -0.715                  ok            True                  False
   APP           88.24               34            1.59              4.77        425.77               118.00         0.739          pass              0.556             34.2                           0.388                5.53              1.040                  ok            True                  False
   TXN           86.67               15            2.11              4.36        293.13                87.32         0.715          pass              0.414             43.8                           0.691               -2.40             -0.038                  ok            True                  False
  PANW           85.00               40            0.52              1.44        396.95                74.71         0.578          pass              0.635             81.5                           0.687               27.88              2.116                  ok            True                  False
  CRWD           83.87               31            1.53              2.50        231.90                74.39         0.577          pass              0.500             66.4                           0.838                4.47             -0.056                  ok            True                  False
  NXPI           90.32               31            1.45              2.74        269.09                65.51         0.572          pass              0.642             56.4                           0.761                5.48              0.641                  ok            True                  False
  CDNS           80.00               20            2.37              5.18        309.91                56.99         0.555          pass              0.206             27.9                           0.487               -0.73              0.170                  ok            True                  False
  META           80.65               31            1.04              4.69        645.96                49.43         0.533          pass              0.314             34.7                           0.390                3.62              0.736                  ok            True                  False
  SOXL           60.00               25            6.39              2.04         44.79               318.02         0.952          pass              0.332             45.6                           0.810              -12.88             -1.234                  ok           False                  False
  DRAM           62.50               32            0.93              0.28         42.76               137.77         0.820          pass              0.457             76.0                           0.689                9.12              1.000                  ok           False                  False
  NVDA           72.22               18            2.77              3.03        155.12               128.46         0.793          pass              0.252             39.9                           0.693               -2.17              0.394                  ok           False                  False
   WDC           73.17               41            0.62              1.47        336.59               126.23         0.748          pass              0.536             87.0                           0.567               18.28              1.678                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               detail
2026-12-02T11:10:02.428230-05:00 early_entry_1110 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T11:05:05.630553-05:00 early_entry_1105 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T11:00:04.428677-05:00 early_entry_1100 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T10:55:05.488738-05:00 early_entry_1055 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T10:50:05.339982-05:00 early_entry_1050 early_entry_shadow {"contract_symbol": "TTWO270115C00240000", "current_drop_pct": 0.51, "early_entry_score": 0.797, "early_reclaim_pct": 70.0, "entry_ask": 14.8, "entry_bid": 14.0, "entry_mode": "early", "entry_option_price": 14.4, "hypothetical_budget": 46972.9, "hypothetical_contracts": 32, "matched_signals": 40, "option_liquidity_status": "ok", "option_open_interest": 2058.0, "option_spread_pct": 5.56, "option_volume": 68.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.622, "shadow_only": true, "success_rate": 92.5, "ticker": "TTWO", "timing_score": 0.539, "top_candidates": [{"current_drop_pct": 0.51, "early_entry_score": 0.797, "early_reclaim_pct": 70.0, "matched_signals": 40, "recovery_stability_score": 0.622, "success_rate": 92.5, "ticker": "TTWO", "timing_score": 0.539, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-02T10:45:05.505298-05:00 early_entry_1045 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T10:40:04.396125-05:00 early_entry_1040 early_entry_shadow  {"contract_symbol": "TTWO270115C00240000", "current_drop_pct": 0.54, "early_entry_score": 0.794, "early_reclaim_pct": 68.8, "entry_ask": 13.7, "entry_bid": 12.8, "entry_mode": "early", "entry_option_price": 13.25, "hypothetical_budget": 46972.9, "hypothetical_contracts": 35, "matched_signals": 40, "option_liquidity_status": "ok", "option_open_interest": 2058.0, "option_spread_pct": 6.79, "option_volume": 67.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.65, "shadow_only": true, "success_rate": 92.5, "ticker": "TTWO", "timing_score": 0.538, "top_candidates": [{"current_drop_pct": 0.54, "early_entry_score": 0.794, "early_reclaim_pct": 68.8, "matched_signals": 40, "recovery_stability_score": 0.65, "success_rate": 92.5, "ticker": "TTWO", "timing_score": 0.538, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-02T10:35:04.222199-05:00 early_entry_1035 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T10:30:06.467677-05:00 early_entry_1030 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T10:25:05.884955-05:00 early_entry_1025 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261202111002)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261202111002)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261202111002)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261202111002)

</details>
