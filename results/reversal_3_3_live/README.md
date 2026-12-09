# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-09 05:25:15 EST`
Last processed slot: `share_ext_0525`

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

- Cash: `$219.30`
- Equity: `$101,304.30`
- Realized PnL: `$84,654.30`
- Unrealized PnL: `$6,650.00`
- Open positions: `2`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  AMGN     option         option AMGN270115C00490000       2026-12-07                   2     31     47275.0                 50685.0        15.25          16.35      480.35        483.07     last_price_stale                        NaN                unavailable                   False          3410.0                   7.21        100.00               13              1.03         31.83            1.56                  30.47                1596.0           46.0               0.09                      ok
  NXPI     option         option NXPI270115C00250000       2026-12-08                   1     24     47160.0                 50400.0        19.65          21.00      256.10        255.08     last_price_stale                        NaN                unavailable                   False          3240.0                   6.87         91.89               37              0.84         50.09            0.00                  71.71                 579.0           20.0               0.10                      ok
```

## Today's Closed Trades (2026-12-09)

_None_

## Current Screener Snapshot

_None_

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     detail
2026-12-09T00:00:05.940724-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {'saved': 91, 'empty': 2}
2026-12-08T15:10:04.471114-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "already_processed"}
2026-12-08T15:05:05.758425-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "already_processed"}
2026-12-08T15:00:06.418140-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "already_processed"}
2026-12-08T14:55:05.713477-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "already_processed"}
2026-12-08T14:50:04.397194-05:00       entry_1500              entry                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      {"allocated_cash": 47160.0, "asset_type": "option", "contract_symbol": "NXPI270115C00250000", "contracts": 24, "early_entry_score": 0.678, "entry_mode": "regular", "entry_option_price": 19.65, "execution_mode": "option", "matched_signals": 37, "option_liquidity_status": "ok", "option_open_interest": 579.0, "option_spread_pct": 9.67, "option_volume": 20.0, "success_rate": 91.89, "ticker": "NXPI", "timing_score": 0.568}
2026-12-08T14:50:04.397194-05:00       entry_1500     timing_overlay                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-08", "training_samples": 6110, "window": 5}
2026-12-08T12:00:06.395130-05:00 early_entry_1200 early_entry_shadow {"contract_symbol": "ODFL270115C00175000", "current_drop_pct": 0.6, "early_entry_score": 0.763, "early_reclaim_pct": 67.9, "entry_ask": 9.1, "entry_bid": 7.5, "entry_mode": "early", "entry_option_price": 8.3, "hypothetical_budget": 23689.65, "hypothetical_contracts": 28, "matched_signals": 32, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 27.0, "option_spread_pct": 19.28, "option_volume": 4.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.753, "shadow_only": true, "success_rate": 93.75, "ticker": "ODFL", "timing_score": 0.461, "top_candidates": [{"current_drop_pct": 0.6, "early_entry_score": 0.763, "early_reclaim_pct": 67.9, "matched_signals": 32, "recovery_stability_score": 0.753, "success_rate": 93.75, "ticker": "ODFL", "timing_score": 0.461, "trend_health_status": "ok"}, {"current_drop_pct": 0.68, "early_entry_score": 0.75, "early_reclaim_pct": 71.5, "matched_signals": 36, "recovery_stability_score": 0.601, "success_rate": 91.67, "ticker": "VRTX", "timing_score": 0.508, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-08T11:55:05.405641-05:00 early_entry_1155 early_entry_shadow             {"contract_symbol": "VRTX270115C00540000", "current_drop_pct": 0.71, "early_entry_score": 0.747, "early_reclaim_pct": 70.5, "entry_ask": 27.0, "entry_bid": 21.8, "entry_mode": "early", "entry_option_price": 24.4, "hypothetical_budget": 23689.65, "hypothetical_contracts": 9, "matched_signals": 36, "option_liquidity_status": "low_volume,wide_spread", "option_open_interest": 513.0, "option_spread_pct": 21.31, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.572, "shadow_only": true, "success_rate": 91.67, "ticker": "VRTX", "timing_score": 0.507, "top_candidates": [{"current_drop_pct": 0.71, "early_entry_score": 0.747, "early_reclaim_pct": 70.5, "matched_signals": 36, "recovery_stability_score": 0.572, "success_rate": 91.67, "ticker": "VRTX", "timing_score": 0.507, "trend_health_status": "ok"}, {"current_drop_pct": 0.74, "early_entry_score": 0.728, "early_reclaim_pct": 60.3, "matched_signals": 31, "recovery_stability_score": 0.738, "success_rate": 93.55, "ticker": "ODFL", "timing_score": 0.459, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-08T11:50:04.440972-05:00 early_entry_1150 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261209052515)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261209052515)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261209052515)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261209052515)

</details>
