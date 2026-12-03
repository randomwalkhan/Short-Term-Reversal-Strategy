# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-03 09:45:06 EST`
Last processed slot: `manual`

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

- Cash: `$49,905.80`
- Equity: `$93,825.80`
- Realized PnL: `$83,945.80`
- Unrealized PnL: `$-120.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode         instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
   APP     option         option APP270115C00420000       2026-12-02                   1     12     44040.0                 43920.0         36.7           36.6      422.98        408.03     last_price_stale                        NaN                unavailable                   False          -120.0                  -0.27          90.0               40              1.13         60.39            1.56                  118.0                1454.0           30.0               0.07                      ok
```

## Today's Closed Trades (2026-12-03)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
   APP           84.62               13            3.53             10.44        417.90               118.05         0.747          pass              0.253             11.6                           0.211                4.23              1.348                  ok            True                  False
  UPRO           80.77               26            1.73              1.55        126.96                95.64         0.707          pass              0.366             56.0                           0.716                0.01              0.918                  ok            True                  False
  ABNB           86.96               23            1.54              1.98        183.47                56.95         0.595          pass              0.466             44.6                           0.401                0.71              0.558                  ok            True                  False
   KDP           83.33               24            0.84              0.21         35.03                43.78         0.565          pass              0.414             58.5                           0.484               -0.53             -0.062                  ok            True                  False
  CDNS           82.86               35            0.61              1.30        306.54                56.95         0.563          pass              0.539             79.8                           0.803               -0.19              0.337                  ok            True                  False
  TTWO           92.31               13            3.02              5.07        238.12                61.24         0.555          pass              0.488             28.2                           0.315                7.59              1.489                  ok            True                  False
   HON           92.31               26            0.83              1.37        235.69                37.44         0.552          pass              0.653             54.2                           0.491                5.22              0.851                  ok            True                  False
  PYPL          100.00               11            2.24              0.92         58.59                36.83         0.546          pass              0.530             22.8                           0.437               -0.38              0.626                  ok            True                  False
   BKR           85.29               34            0.56              0.19         49.12                47.91         0.544          pass              0.587             77.1                           0.821                3.44              0.720                  ok            True                  False
   MAR          100.00               23            0.56              1.67        426.45                21.78         0.541          pass              0.719             59.5                           0.651               -0.09              0.280                  ok            True                  False
  ODFL           90.48               21            1.45              1.87        183.27                37.39         0.535          pass              0.478             24.1                           0.238                3.76              0.696                  ok            True                  False
  AMZN           80.00               15            2.12              3.90        260.80                45.41         0.529          pass              0.157             23.7                           0.233               -4.05              0.082                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    detail
2026-12-03T00:00:05.629144-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 {'saved': 91, 'empty': 2}
2026-12-02T15:10:05.412600-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           {"reason": "already_processed"}
2026-12-02T15:05:05.443249-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           {"reason": "already_processed"}
2026-12-02T15:00:06.290104-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           {"reason": "already_processed"}
2026-12-02T14:55:06.379048-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           {"reason": "already_processed"}
2026-12-02T14:50:04.567341-05:00       entry_1500              entry                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          {"allocated_cash": 44040.0, "asset_type": "option", "contract_symbol": "APP270115C00420000", "contracts": 12, "early_entry_score": 0.7, "entry_mode": "regular", "entry_option_price": 36.7, "execution_mode": "option", "matched_signals": 40, "option_liquidity_status": "ok", "option_open_interest": 1454.0, "option_spread_pct": 6.54, "option_volume": 30.0, "success_rate": 90.0, "ticker": "APP", "timing_score": 0.732}
2026-12-02T14:50:04.567341-05:00       entry_1500     timing_overlay                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-02", "training_samples": 6218, "window": 5}
2026-12-02T12:00:04.445864-05:00 early_entry_1200 early_entry_shadow                                                                                                                                                                                                                                       {"contract_symbol": "APP270115C00430000", "current_drop_pct": 0.82, "early_entry_score": 0.701, "early_reclaim_pct": 66.1, "entry_ask": 33.4, "entry_bid": 31.6, "entry_mode": "early", "entry_option_price": 32.5, "hypothetical_budget": 46972.9, "hypothetical_contracts": 14, "matched_signals": 44, "option_liquidity_status": "ok", "option_open_interest": 1167.0, "option_spread_pct": 5.54, "option_volume": 31.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.743, "shadow_only": true, "success_rate": 88.64, "ticker": "APP", "timing_score": 0.726, "top_candidates": [{"current_drop_pct": 0.82, "early_entry_score": 0.701, "early_reclaim_pct": 66.1, "matched_signals": 44, "recovery_stability_score": 0.743, "success_rate": 88.64, "ticker": "APP", "timing_score": 0.726, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-02T11:55:05.348663-05:00 early_entry_1155 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T11:50:04.358354-05:00 early_entry_1150 early_entry_shadow {"contract_symbol": "APP270115C00440000", "current_drop_pct": 0.72, "early_entry_score": 0.714, "early_reclaim_pct": 70.2, "entry_ask": 28.5, "entry_bid": 27.1, "entry_mode": "early", "entry_option_price": 27.8, "hypothetical_budget": 46972.9, "hypothetical_contracts": 16, "matched_signals": 44, "option_liquidity_status": "ok", "option_open_interest": 561.0, "option_spread_pct": 5.04, "option_volume": 21.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.778, "shadow_only": true, "success_rate": 88.64, "ticker": "APP", "timing_score": 0.73, "top_candidates": [{"current_drop_pct": 0.72, "early_entry_score": 0.714, "early_reclaim_pct": 70.2, "matched_signals": 44, "recovery_stability_score": 0.778, "success_rate": 88.64, "ticker": "APP", "timing_score": 0.73, "trend_health_status": "ok"}, {"current_drop_pct": 1.31, "early_entry_score": 0.67, "early_reclaim_pct": 60.7, "matched_signals": 32, "recovery_stability_score": 0.643, "success_rate": 90.62, "ticker": "NXPI", "timing_score": 0.575, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261203094506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261203094506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261203094506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261203094506)

</details>
