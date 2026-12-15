# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-15 15:25:06 EST`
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

- Cash: `$38,553.35`
- Equity: `$77,253.35`
- Realized PnL: `$66,995.35`
- Unrealized PnL: `$258.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode         instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
   PEP     option         option PEP270115C00140000       2026-12-15                   0    129     38442.0                 38700.0         2.98            3.0       137.9        138.13          bid_ask_mid                        3.0                bid_ask_mid                    True           258.0                   0.67         90.91               11              0.66         25.15           24.28                  22.93                8290.0          487.0               0.11                      ok
```

## Today's Closed Trades (2026-12-15)

```text
ticker asset_type execution_mode         instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct           exit_reason
   KHC     option         option KHC270115C00025000    658          2026-12-14         2026-12-15        0.615      0.5535 -4046.7       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
  CHTR           92.50               40            0.65              0.79        174.21                66.25         0.562          pass              0.757             55.7                           0.594               18.09              2.056                                 ok            True                  False
  REGN          100.00               10            2.03             14.72       1028.16                27.85         0.548          pass              0.505             16.7                           0.377                3.64              0.441                                 ok            True                  False
  CTAS           91.67               12            1.36              2.10        219.66                19.02         0.533          pass              0.493             38.4                           0.301               -2.94             -0.129                                 ok            True                  False
 CMCSA           95.83               24            1.13              0.21         26.02                39.13         0.524          pass              0.635             29.8                           0.345                1.83              0.556                                 ok            True                  False
  VRTX           94.29               35            0.79              2.92        528.25                41.25         0.521          pass              0.706             35.6                           0.326                1.08             -0.166                                 ok            True                  False
  NVDA           54.55               22            2.55              2.21        122.67               126.11         0.749          pass              0.215             19.9                           0.354              -22.99             -2.554 downtrend_blocked_slope_and_streak           False                  False
  INSM           85.37               41            0.10              0.12        170.42                81.91         0.737          pass              0.474             19.1                           0.259               -0.35             -0.027                                 ok           False                  False
  DRAM           63.64               33            1.55              0.43         39.21               114.99         0.697          pass              0.237              4.7                           0.192               -9.56             -1.018            downtrend_blocked_slope           False                  False
  KLAC           73.53               34            0.70              0.66        135.02                92.00         0.651          pass              0.290             21.5                           0.269              -11.99             -1.205            downtrend_blocked_slope           False                  False
  DXCM           84.85               33            1.04              0.56         77.30                72.30         0.628          pass              0.479             44.6                           0.436               -9.53             -0.464            downtrend_blocked_slope           False                  False
  LRCX           71.05               38            0.68              0.83        174.14                91.98         0.614          pass              0.423             58.3                           0.407              -16.20             -1.858            downtrend_blocked_slope           False                  False
  AMAT           66.67               30            1.65              3.44        295.80                93.43         0.612          pass              0.293             32.9                           0.350              -15.40             -1.544            downtrend_blocked_slope           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                detail
2026-12-15T15:10:06.104014-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                       {"reason": "already_processed"}
2026-12-15T15:05:05.571120-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                       {"reason": "already_processed"}
2026-12-15T15:00:05.979398-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                       {"reason": "already_processed"}
2026-12-15T14:55:04.534363-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                       {"reason": "already_processed"}
2026-12-15T14:50:04.722652-05:00       entry_1500              entry {"allocated_cash": 38442.0, "asset_type": "option", "contract_symbol": "PEP270115C00140000", "contracts": 129, "early_entry_score": 0.54, "entry_mode": "regular", "entry_option_price": 2.98, "execution_mode": "option", "matched_signals": 11, "option_liquidity_status": "ok", "option_open_interest": 8290.0, "option_spread_pct": 11.41, "option_volume": 487.0, "success_rate": 90.91, "ticker": "PEP", "timing_score": 0.597}
2026-12-15T14:50:04.722652-05:00       entry_1500     timing_overlay                                                                                                                                                                                                                                                                                                                          {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-15", "training_samples": 6080, "window": 5}
2026-12-15T12:00:05.726867-05:00 early_entry_1200 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T11:55:05.606514-05:00 early_entry_1155 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T11:50:05.497321-05:00 early_entry_1150 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T11:45:01.406551-05:00 early_entry_1145 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261215152506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261215152506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261215152506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261215152506)

</details>
