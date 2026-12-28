# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-28 10:15:05 EST`
Last processed slot: `early_entry_1015`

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

- Cash: `$69,168.90`
- Equity: `$69,168.90`
- Realized PnL: `$59,168.90`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-28)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  MCHP           81.82               33            0.56              0.27         67.19                67.55         0.634          pass              0.470             68.3                           0.708               12.47              1.824                  ok            True                  False
    ZS           80.00               40            0.50              1.02        288.98                75.75         0.629          pass              0.496             77.7                           0.829               11.62              1.460                  ok            True                  False
  QCOM           86.49               37            0.50              0.58        164.61                61.61         0.588          pass              0.622             69.9                           0.715                5.38              0.979                  ok            True                  False
   APP           94.74               38            0.94              3.33        504.22                61.43         0.556          pass              0.831             65.2                           0.749               11.68              1.730                  ok            True                   True
  SOXL           66.67               36            1.13              0.31         38.64               198.16         0.865          pass              0.520             86.6                           0.953               13.64              2.294                  ok           False                  False
  PCAR          100.00               14            0.01              0.01        107.53                29.92         0.686          pass              0.791             98.7                           0.683                2.21              0.408                  ok           False                  False
  DXCM           88.37               43            0.17              0.09         81.58                70.16         0.655          pass              0.708             73.0                           0.703                4.95              0.604                  ok           False                  False
   WDC           80.00               40            0.21              0.54        359.54                82.52         0.646          pass              0.549             94.7                           0.883               18.13              1.623                  ok           False                  False
  MPWR           74.36               39            0.23              2.27       1434.30                87.22         0.644          pass              0.535             92.5                           0.874                5.20              1.004                  ok           False                  False
  FTNT           85.71               42            0.00              0.01        202.14                66.82         0.629          pass              0.714             99.7                           0.828               16.76              2.077                  ok           False                  False
  AVGO           79.41               34            0.02              0.06        398.36                57.93         0.627          pass              0.519             98.8                           0.841               13.75              1.617                  ok           False                  False
  PANW           82.93               41            0.08              0.28        500.83                65.08         0.615          pass              0.627             96.0                           0.841               13.81              1.670                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               detail
2026-12-28T10:15:05.430201-05:00 early_entry_1015 early_entry_shadow {"contract_symbol": "APP270219C00500000", "current_drop_pct": 0.94, "early_entry_score": 0.831, "early_reclaim_pct": 65.2, "entry_ask": 52.1, "entry_bid": 49.3, "entry_mode": "early", "entry_option_price": 50.7, "hypothetical_budget": 34584.45, "hypothetical_contracts": 6, "matched_signals": 38, "option_liquidity_status": "low_volume", "option_open_interest": 908.0, "option_spread_pct": 5.52, "option_volume": 2.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.749, "shadow_only": true, "success_rate": 94.74, "ticker": "APP", "timing_score": 0.556, "top_candidates": [{"current_drop_pct": 0.94, "early_entry_score": 0.831, "early_reclaim_pct": 65.2, "matched_signals": 38, "recovery_stability_score": 0.749, "success_rate": 94.74, "ticker": "APP", "timing_score": 0.556, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-28T10:10:04.419529-05:00 early_entry_1010 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T10:05:05.397709-05:00 early_entry_1005 early_entry_shadow              {"contract_symbol": "TXN270219C00290000", "current_drop_pct": 0.66, "early_entry_score": 0.718, "early_reclaim_pct": 63.2, "entry_ask": 22.1, "entry_bid": 19.75, "entry_mode": "early", "entry_option_price": 20.925, "hypothetical_budget": 34584.45, "hypothetical_contracts": 16, "matched_signals": 35, "option_liquidity_status": "ok", "option_open_interest": 309.0, "option_spread_pct": 11.23, "option_volume": 62.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.609, "shadow_only": true, "success_rate": 91.43, "ticker": "TXN", "timing_score": 0.569, "top_candidates": [{"current_drop_pct": 0.66, "early_entry_score": 0.718, "early_reclaim_pct": 63.2, "matched_signals": 35, "recovery_stability_score": 0.609, "success_rate": 91.43, "ticker": "TXN", "timing_score": 0.569, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-28T10:00:05.372928-05:00 early_entry_1000 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T09:20:04.352619-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {'saved': 91, 'empty': 2}
2026-12-25T14:25:04.271107-05:00      manage_1430       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "already_processed"}
2026-12-25T14:20:05.352649-05:00      manage_1430      market_closed                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          {"holiday_name": "Christmas Day", "reason": "nyse_holiday"}
2026-12-25T14:15:06.426214-05:00           manual      market_closed                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          {"holiday_name": "Christmas Day", "reason": "nyse_holiday"}
2026-12-25T14:10:05.847124-05:00      manage_1400       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "already_processed"}
2026-12-25T14:05:06.293850-05:00      manage_1400       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "already_processed"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261228101505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261228101505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261228101505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261228101505)

</details>
