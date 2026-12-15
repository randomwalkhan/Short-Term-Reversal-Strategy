# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-15 15:40:05 EST`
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
- Equity: `$79,252.85`
- Realized PnL: `$66,995.35`
- Unrealized PnL: `$2,257.50`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode         instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
   PEP     option         option PEP270115C00140000       2026-12-15                   0    129     38442.0                 40699.5         2.98           3.16       137.9        138.07          bid_ask_mid                       3.16                bid_ask_mid                    True          2257.5                   5.87         90.91               11              0.66         25.15           25.86                  22.93                8290.0          487.0               0.11                      ok
```

## Today's Closed Trades (2026-12-15)

```text
ticker asset_type execution_mode         instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct           exit_reason
   KHC     option         option KHC270115C00025000    658          2026-12-14         2026-12-15        0.615      0.5535 -4046.7       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
   PEP           92.86               14            0.53              0.52        138.59                22.93         0.588          pass              0.633             68.1                           0.674               -1.22             -0.226                                 ok            True                  False
  CHTR           92.86               42            0.55              0.67        174.26                66.25         0.555          pass              0.786             62.5                           0.596               18.20              2.060                                 ok            True                   True
  REGN          100.00               11            1.83             13.23       1028.80                27.85         0.553          pass              0.537             25.1                           0.454                3.86              0.451                                 ok            True                  False
  VRTX           93.55               31            0.89              3.30        528.08                41.25         0.539          pass              0.637             27.2                           0.226                0.97             -0.171                                 ok            True                  False
 CMCSA           96.15               26            0.99              0.18         26.03                39.13         0.519          pass              0.673             38.3                           0.386                1.98              0.562                                 ok            True                  False
  CTAS           84.62               13            1.32              2.04        219.69                19.02         0.519          pass              0.315             40.1                           0.369               -2.90             -0.128                                 ok            True                  False
  NVDA           54.55               22            2.60              2.25        122.65               126.11         0.746          pass              0.209             18.3                           0.250              -23.03             -2.556 downtrend_blocked_slope_and_streak           False                  False
  INSM           85.37               41            0.10              0.12        170.42                81.91         0.737          pass              0.467             16.7                           0.238               -0.35             -0.028                                 ok           False                  False
  DRAM           65.71               35            1.37              0.38         39.23               114.99         0.697          pass              0.302             21.7                           0.260               -9.40             -1.010            downtrend_blocked_slope           False                  False
  KLAC           71.43               35            0.58              0.55        135.06                92.00         0.648          pass              0.346             38.2                           0.346              -11.89             -1.200            downtrend_blocked_slope           False                  False
  LRCX           71.79               39            0.34              0.42        174.31                91.98         0.629          pass              0.493             78.8                           0.543              -15.92             -1.843            downtrend_blocked_slope           False                  False
  AMAT           67.74               31            1.43              2.97        296.00                93.43         0.620          pass              0.328             42.0                           0.402              -15.20             -1.534            downtrend_blocked_slope           False                  False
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

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261215154005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261215154005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261215154005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261215154005)

</details>
