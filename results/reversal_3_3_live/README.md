# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-31 15:25:05 EST`
Last processed slot: `manage_1530`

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

- Cash: `$1,080.90`
- Equity: `$69,770.90`
- Realized PnL: `$60,770.90`
- Unrealized PnL: `$-1,000.00`
- Open positions: `2`

## Open Positions

```text
ticker asset_type execution_mode           instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  DXCM     option         option  DXCM270219C00085000       2026-12-31                   0     82     34440.0                 34440.0         4.20           4.20       81.36         81.57          bid_ask_mid                       4.20                bid_ask_mid                    True             0.0                   0.00         88.89               36              0.79         47.99           47.19                  68.51                 328.0           31.0               0.05                      ok
 CMCSA     option         option CMCSA270219C00027000       2026-12-30                   1    250     35250.0                 34250.0         1.41           1.37       27.34         27.24          bid_ask_mid                       1.37                bid_ask_mid                    True         -1000.0                  -2.84         94.12               34              0.62         30.96           31.69                  40.28                 630.0          257.0               0.04                      ok
```

## Today's Closed Trades (2026-12-31)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  DXCM           90.00               40            0.53              0.30         81.88                68.51         0.637          pass              0.708             59.2                           0.717                4.76              0.472                  ok            True                  False
  NXPI           85.71               21            2.13              3.97        264.60                61.18         0.574          pass              0.347             21.1                           0.475                3.15              0.015                  ok            True                  False
    ZS           80.00               40            0.89              1.90        303.58                70.44         0.562          pass              0.456             66.5                           0.777               15.08              1.221                  ok            True                  False
 CMCSA           94.29               35            0.53              0.10         27.33                40.10         0.542          pass              0.768             55.4                           0.683                6.39              0.725                  ok            True                  False
   ADI           92.86               28            1.42              3.53        353.05                52.68         0.541          pass              0.617             33.2                           0.549                3.03             -0.034                  ok            True                  False
  ORLY           83.33               12            1.56              0.98         89.36                25.25         0.538          pass              0.210             17.9                           0.487                2.85              0.478                  ok            True                  False
   TXN           89.29               28            1.47              2.95        285.81                52.57         0.537          pass              0.525             34.5                           0.554                3.51              0.019                  ok            True                  False
  CHTR          100.00               34            1.33              1.67        178.49                58.31         0.536          pass              0.781             55.7                           0.653                2.59              0.378                  ok            True                  False
   ADP           88.89               18            0.95              2.14        320.59                18.84         0.534          pass              0.418             24.8                           0.386                4.45              0.543                  ok            True                  False
   TRI           83.33               24            0.77              0.55        101.92                32.97         0.522          pass              0.376             47.3                           0.677                2.45              0.337                  ok            True                  False
  MSFT           82.14               28            1.10              3.56        460.64                37.14         0.515          pass              0.363             44.7                           0.689                8.24              0.638                  ok            True                  False
  FAST           80.00               10            1.82              0.66         51.57                20.68         0.507          pass              0.111             20.3                           0.493               -0.65              0.042                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               detail
2026-12-31T15:10:05.917920-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "already_processed"}
2026-12-31T15:05:05.424626-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "already_processed"}
2026-12-31T15:00:05.321291-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "already_processed"}
2026-12-31T14:55:04.321715-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "already_processed"}
2026-12-31T14:50:05.431626-05:00       entry_1500              entry                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"allocated_cash": 34440.0, "asset_type": "option", "contract_symbol": "DXCM270219C00085000", "contracts": 82, "early_entry_score": 0.591, "entry_mode": "regular", "entry_option_price": 4.2, "execution_mode": "option", "matched_signals": 36, "option_liquidity_status": "ok", "option_open_interest": 328.0, "option_spread_pct": 4.76, "option_volume": 31.0, "success_rate": 88.89, "ticker": "DXCM", "timing_score": 0.641}
2026-12-31T14:50:05.431626-05:00       entry_1500     timing_overlay                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-31", "training_samples": 6104, "window": 5}
2026-12-31T12:00:06.489359-05:00 early_entry_1200 early_entry_shadow {"contract_symbol": "CHTR270219C00175000", "current_drop_pct": 1.1, "early_entry_score": 0.811, "early_reclaim_pct": 63.3, "entry_ask": 18.2, "entry_bid": 15.6, "entry_mode": "early", "entry_option_price": 16.9, "hypothetical_budget": 17760.45, "hypothetical_contracts": 10, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 56.0, "option_spread_pct": 15.38, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.688, "shadow_only": true, "success_rate": 100.0, "ticker": "CHTR", "timing_score": 0.545, "top_candidates": [{"current_drop_pct": 1.1, "early_entry_score": 0.811, "early_reclaim_pct": 63.3, "matched_signals": 35, "recovery_stability_score": 0.688, "success_rate": 100.0, "ticker": "CHTR", "timing_score": 0.545, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-31T11:55:06.476569-05:00 early_entry_1155 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:50:06.738700-05:00 early_entry_1150 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:45:06.142611-05:00 early_entry_1145 early_entry_shadow {"contract_symbol": "CHTR270219C00175000", "current_drop_pct": 1.14, "early_entry_score": 0.807, "early_reclaim_pct": 62.0, "entry_ask": 18.2, "entry_bid": 15.6, "entry_mode": "early", "entry_option_price": 16.9, "hypothetical_budget": 17760.45, "hypothetical_contracts": 10, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 56.0, "option_spread_pct": 15.38, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.71, "shadow_only": true, "success_rate": 100.0, "ticker": "CHTR", "timing_score": 0.542, "top_candidates": [{"current_drop_pct": 1.14, "early_entry_score": 0.807, "early_reclaim_pct": 62.0, "matched_signals": 35, "recovery_stability_score": 0.71, "success_rate": 100.0, "ticker": "CHTR", "timing_score": 0.542, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261231152505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261231152505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261231152505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261231152505)

</details>
