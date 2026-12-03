# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-03 10:05:05 EST`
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
   APP           81.82               11            4.11             12.16        417.16               118.05         0.719          pass              0.186             19.8                           0.213                3.60              1.320                  ok            True                  False
  UPRO           82.76               29            1.30              1.16        127.15                95.64         0.715          pass              0.473             67.1                           0.762                0.47              0.939                  ok            True                  False
  ABNB           85.71               21            1.72              2.22        183.37                56.95         0.595          pass              0.399             38.1                           0.382                0.52              0.549                  ok            True                  False
   CSX           95.65               23            0.66              0.24         52.48                28.22         0.558          pass              0.680             46.0                           0.358                2.04              0.531                  ok            True                  False
  PYPL          100.00               14            1.97              0.81         58.64                36.83         0.543          pass              0.577             32.2                           0.533               -0.10              0.639                  ok            True                  False
  ODFL           83.33               12            2.20              2.83        182.86                37.39         0.537          pass              0.156              0.0                           0.170                2.97              0.661                  ok            True                  False
  AMZN           80.00               15            2.12              3.89        260.80                45.41         0.529          pass              0.158             23.8                           0.367               -4.04              0.082                  ok            True                  False
  GOOG           80.00               30            0.81              1.64        287.79                44.75         0.526          pass              0.374             62.7                           0.511                2.49              0.721                  ok            True                  False
   HON           94.29               35            0.51              0.85        235.92                37.44         0.517          pass              0.815             71.7                           0.775                5.55              0.865                  ok            True                   True
  VRTX           92.86               28            1.09              4.14        538.10                40.09         0.514          pass              0.661             49.0                           0.351               -0.46              0.015                  ok            True                  False
  MDLZ          100.00               18            1.08              0.50         66.74                18.27         0.509          pass              0.569             21.7                           0.304               -0.50              0.086                  ok            True                  False
  NVDA           73.91               23            1.72              1.82        150.94               127.91         0.813          pass              0.350             60.6                           0.737               -1.06              0.530                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        detail
2026-12-03T10:05:05.609224-05:00 early_entry_1005 early_entry_shadow                                                                                                                                                                                                                               {"contract_symbol": "HON270115C00240000", "current_drop_pct": 0.51, "early_entry_score": 0.815, "early_reclaim_pct": 71.7, "entry_ask": 7.4, "entry_bid": 6.3, "entry_mode": "early", "entry_option_price": 6.85, "hypothetical_budget": 44770.9, "hypothetical_contracts": 65, "matched_signals": 35, "option_liquidity_status": "low_volume,wide_spread", "option_open_interest": 643.0, "option_spread_pct": 16.06, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.775, "shadow_only": true, "success_rate": 94.29, "ticker": "HON", "timing_score": 0.517, "top_candidates": [{"current_drop_pct": 0.51, "early_entry_score": 0.815, "early_reclaim_pct": 71.7, "matched_signals": 35, "recovery_stability_score": 0.775, "success_rate": 94.29, "ticker": "HON", "timing_score": 0.517, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-03T10:00:04.712726-05:00 early_entry_1000 early_entry_shadow {"contract_symbol": "HON270115C00230000", "current_drop_pct": 0.55, "early_entry_score": 0.775, "early_reclaim_pct": 69.5, "entry_ask": 12.8, "entry_bid": 11.6, "entry_mode": "early", "entry_option_price": 12.2, "hypothetical_budget": 44770.9, "hypothetical_contracts": 36, "matched_signals": 32, "option_liquidity_status": "low_volume", "option_open_interest": 1316.0, "option_spread_pct": 9.84, "option_volume": 3.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.727, "shadow_only": true, "success_rate": 93.75, "ticker": "HON", "timing_score": 0.533, "top_candidates": [{"current_drop_pct": 0.55, "early_entry_score": 0.775, "early_reclaim_pct": 69.5, "matched_signals": 32, "recovery_stability_score": 0.727, "success_rate": 93.75, "ticker": "HON", "timing_score": 0.533, "trend_health_status": "ok"}, {"current_drop_pct": 0.8, "early_entry_score": 0.697, "early_reclaim_pct": 72.5, "matched_signals": 44, "recovery_stability_score": 0.82, "success_rate": 88.64, "ticker": "DASH", "timing_score": 0.489, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-03T09:50:05.684627-05:00      manage_1000               exit                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"asset_type": "option", "contract_symbol": "APP270115C00420000", "fill_price": 33.03, "pnl": -4404.0, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "APP"}
2026-12-03T00:00:05.629144-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {'saved': 91, 'empty': 2}
2026-12-02T15:10:05.412600-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "already_processed"}
2026-12-02T15:05:05.443249-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "already_processed"}
2026-12-02T15:00:06.290104-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "already_processed"}
2026-12-02T14:55:06.379048-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "already_processed"}
2026-12-02T14:50:04.567341-05:00       entry_1500              entry                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              {"allocated_cash": 44040.0, "asset_type": "option", "contract_symbol": "APP270115C00420000", "contracts": 12, "early_entry_score": 0.7, "entry_mode": "regular", "entry_option_price": 36.7, "execution_mode": "option", "matched_signals": 40, "option_liquidity_status": "ok", "option_open_interest": 1454.0, "option_spread_pct": 6.54, "option_volume": 30.0, "success_rate": 90.0, "ticker": "APP", "timing_score": 0.732}
2026-12-02T14:50:04.567341-05:00       entry_1500     timing_overlay                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-02", "training_samples": 6218, "window": 5}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261203100505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261203100505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261203100505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261203100505)

</details>
