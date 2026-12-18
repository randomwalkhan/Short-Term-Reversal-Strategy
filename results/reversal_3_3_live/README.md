# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-18 15:40:05 EST`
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

- Cash: `$40,438.65`
- Equity: `$73,576.15`
- Realized PnL: `$63,151.15`
- Unrealized PnL: `$425.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode        instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
    MU     option         option MU270129C00800000       2026-12-18                   0      5     32712.5                 33137.5        65.42          66.28      801.24        802.88          bid_ask_mid                      66.28                bid_ask_mid                    True           425.0                    1.3         81.82               11              6.81         59.03           59.18                 125.49                 126.0          349.0               0.05                      ok
```

## Today's Closed Trades (2026-12-18)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
    MU           81.82               11            6.57             39.55        842.86               125.49         0.558          pass              0.233             40.8                           0.476               10.48              1.874                                 ok            True                  False
  SOXL           65.79               38            0.47              0.15         45.04               286.31         0.970          pass              0.570             95.6                           0.668               17.51              1.772                                 ok           False                  False
  AMAT           66.67               39            0.31              0.70        326.27                98.03         0.684          pass              0.543             93.6                           0.722                1.23             -0.090                                 ok           False                  False
  MRVL           74.29               35            1.68              2.08        175.79               110.35         0.667          pass              0.410             58.8                           0.579               14.35              1.464                                 ok           False                  False
  LRCX           73.33               30            2.11              2.94        198.39                99.21         0.648          pass              0.377             59.5                           0.486               -0.54             -0.135                                 ok           False                  False
  MSTR           70.83               48            0.26              0.11         58.75               112.33         0.647          pass              0.553             96.0                           0.810               -8.94             -1.755 downtrend_blocked_slope_and_streak           False                  False
  INTC           64.29               42            0.59              0.24         58.49               100.12         0.637          pass              0.527             87.6                           0.623               -0.45             -0.151                                 ok           False                  False
   STX           68.00               25            3.72             16.44        623.74               113.39         0.626          pass              0.283             40.2                           0.354               11.82              1.498                                 ok           False                  False
  DXCM           90.48               42            0.35              0.20         79.42                72.69         0.616          pass              0.757             72.0                           0.395                9.24              0.540                                 ok           False                  False
  INSM           86.36               44            0.03              0.04        170.28                81.18         0.586          pass              0.646             72.5                           0.616               -0.15             -0.025                                 ok           False                  False
   WDC           78.26               23            4.44             11.82        374.97               107.88         0.580          pass              0.259             38.1                           0.491               15.05              1.972                                 ok           False                  False
  DRAM           61.11               18            5.69              1.77         43.64               117.38         0.544          pass              0.214             35.4                           0.482               -0.84              0.321                                 ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                             detail
2026-12-18T15:10:06.154997-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                    {"reason": "already_processed"}
2026-12-18T15:05:04.875388-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                    {"reason": "already_processed"}
2026-12-18T15:00:05.676509-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                    {"reason": "already_processed"}
2026-12-18T14:55:04.754111-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                    {"reason": "already_processed"}
2026-12-18T14:50:05.861464-05:00       entry_1500              entry {"allocated_cash": 32712.5, "asset_type": "option", "contract_symbol": "MU270129C00800000", "contracts": 5, "early_entry_score": 0.225, "entry_mode": "regular", "entry_option_price": 65.425, "execution_mode": "option", "matched_signals": 11, "option_liquidity_status": "ok", "option_open_interest": 126.0, "option_spread_pct": 5.12, "option_volume": 349.0, "success_rate": 81.82, "ticker": "MU", "timing_score": 0.545}
2026-12-18T14:50:05.861464-05:00       entry_1500     timing_overlay                                                                                                                                                                                                                                                                                                                       {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-18", "training_samples": 6095, "window": 5}
2026-12-18T12:00:05.578057-05:00 early_entry_1200 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:55:04.573546-05:00 early_entry_1155 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:50:05.529625-05:00 early_entry_1150 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:45:04.428203-05:00 early_entry_1145 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261218154005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261218154005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261218154005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261218154005)

</details>
