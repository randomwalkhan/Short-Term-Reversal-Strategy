# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-28 10:10:04 EST`
Last processed slot: `manage_1000`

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
  MCHP           80.00               30            1.02              0.48         67.09                67.55         0.623          pass              0.324             42.9                           0.452               11.96              1.803                  ok            True                  False
   WDC           80.00               40            0.64              1.61        359.08                82.52         0.620          pass              0.514             84.1                           0.828               17.63              1.603                  ok            True                  False
  QCOM           84.38               32            0.87              1.00        164.43                61.61         0.592          pass              0.467             48.2                           0.607                5.00              0.963                  ok            True                  False
  CPRT           94.44               36            0.57              0.14         34.08                45.82         0.569          pass              0.757             47.3                           0.351                6.01              0.574                  ok            True                  False
   APP           94.29               35            1.19              4.21        503.85                61.43         0.557          pass              0.771             56.0                           0.684               11.40              1.718                  ok            True                  False
  MSFT           86.11               36            0.54              1.77        465.87                38.24         0.535          pass              0.554             54.7                           0.532                5.50              0.981                  ok            True                  False
  GOOG           80.95               21            1.77              3.58        287.67                39.47         0.520          pass              0.202             17.0                           0.308                7.28              1.125                  ok            True                  False
  PYPL           93.55               31            0.61              0.25         57.06                26.37         0.505          pass              0.695             47.8                           0.391                2.40              0.541                  ok            True                  False
  SOXL           64.71               34            2.05              0.56         38.53               198.16         0.841          pass              0.472             75.8                           0.926               12.59              2.252                  ok           False                  False
  PCAR          100.00               14            0.06              0.04        107.51                29.92         0.683          pass              0.770             91.8                           0.641                2.16              0.406                  ok           False                  False
  DXCM           88.64               44            0.10              0.06         81.60                70.16         0.654          pass              0.748             84.0                           0.750                5.02              0.607                  ok           False                  False
  MPWR           73.68               38            0.35              3.51       1433.77                87.22         0.642          pass              0.516             88.4                           0.846                5.07              0.998                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  detail
2026-12-28T10:10:04.419529-05:00 early_entry_1010 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T10:05:05.397709-05:00 early_entry_1005 early_entry_shadow {"contract_symbol": "TXN270219C00290000", "current_drop_pct": 0.66, "early_entry_score": 0.718, "early_reclaim_pct": 63.2, "entry_ask": 22.1, "entry_bid": 19.75, "entry_mode": "early", "entry_option_price": 20.925, "hypothetical_budget": 34584.45, "hypothetical_contracts": 16, "matched_signals": 35, "option_liquidity_status": "ok", "option_open_interest": 309.0, "option_spread_pct": 11.23, "option_volume": 62.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.609, "shadow_only": true, "success_rate": 91.43, "ticker": "TXN", "timing_score": 0.569, "top_candidates": [{"current_drop_pct": 0.66, "early_entry_score": 0.718, "early_reclaim_pct": 63.2, "matched_signals": 35, "recovery_stability_score": 0.609, "success_rate": 91.43, "ticker": "TXN", "timing_score": 0.569, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-28T10:00:05.372928-05:00 early_entry_1000 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T09:20:04.352619-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {'saved': 91, 'empty': 2}
2026-12-25T14:25:04.271107-05:00      manage_1430       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         {"reason": "already_processed"}
2026-12-25T14:20:05.352649-05:00      manage_1430      market_closed                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"holiday_name": "Christmas Day", "reason": "nyse_holiday"}
2026-12-25T14:15:06.426214-05:00           manual      market_closed                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"holiday_name": "Christmas Day", "reason": "nyse_holiday"}
2026-12-25T14:10:05.847124-05:00      manage_1400       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         {"reason": "already_processed"}
2026-12-25T14:05:06.293850-05:00      manage_1400       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         {"reason": "already_processed"}
2026-12-25T14:00:04.417880-05:00      manage_1400       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         {"reason": "already_processed"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261228101004)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261228101004)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261228101004)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261228101004)

</details>
