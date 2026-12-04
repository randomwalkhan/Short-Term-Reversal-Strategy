# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-04 09:30:05 EST`
Last processed slot: `manage_0930`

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

- Cash: `$45,266.80`
- Equity: `$90,001.80`
- Realized PnL: `$79,541.80`
- Unrealized PnL: `$460.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  AMGN     option         option AMGN270115C00480000       2026-12-03                   1     23     44275.0                 44735.0        19.25          19.45      477.92        483.46     last_price_stale                        NaN                unavailable                   False           460.0                   1.04         100.0               14              0.93         31.53             0.0                  35.54                 927.0           68.0               0.08                      ok
```

## Today's Closed Trades (2026-12-04)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day     trend_health_status  call_candidate  early_entry_candidate
   TXN           80.00               10            3.16              6.52        291.83                88.12         0.636          pass              0.157             31.0                           0.333               -0.15              0.623                      ok            True                  False
   CEG           80.00               20            2.54              4.69        261.49                64.67         0.567          pass              0.172             16.1                           0.447                1.89              0.644                      ok            True                  False
  GOOG           80.00               30            0.71              1.43        287.13                43.32         0.537          pass              0.404             72.3                           0.429                5.41              0.833                      ok            True                  False
  NXPI           83.33               12            3.57              7.16        283.75                72.35         0.527          pass              0.235             26.8                           0.429                9.86              1.503                      ok            True                  False
   APP           88.10               42            0.96              2.68        399.68               117.82         0.507          pass              0.688             73.9                           0.516                4.74              1.333                      ok            True                  False
  AMZN           82.76               29            1.07              1.94        257.95                40.37         0.507          pass              0.410             53.0                           0.320               -0.53              0.346                      ok            True                  False
   BKR           84.85               33            0.71              0.24         49.30                43.55         0.503          pass              0.341              2.8                           0.135                5.12              0.931                      ok            True                  False
  UPRO           79.17               24            2.12              1.90        127.00                93.65         0.635          pass              0.295             45.9                           0.444                6.11              1.345                      ok           False                  False
  MPWR           72.73               11            5.84             59.56       1432.56               126.00         0.615          pass              0.109             13.7                           0.267                5.95              1.644                      ok           False                  False
  DRAM           75.00               12            5.98              1.86         43.63               138.07         0.605          pass              0.136             20.7                           0.227                8.70              2.062                      ok           False                  False
  MCHP           76.92               13            3.68              1.72         66.10                99.08         0.602          pass              0.137             18.9                           0.382               11.01              1.520                      ok           False                  False
  DXCM           91.30               46            0.04              0.02         71.53                73.35         0.601          pass              0.814             84.2                           0.470              -10.82             -0.831 downtrend_blocked_slope           False                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           detail
2026-12-04T00:00:05.804720-05:00     data_refresh            data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        {'saved': 91, 'empty': 2}
2026-12-03T15:10:04.725813-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "already_processed"}
2026-12-03T15:05:06.512504-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "already_processed"}
2026-12-03T15:00:05.002086-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "already_processed"}
2026-12-03T14:55:05.741920-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "already_processed"}
2026-12-03T14:50:04.681630-05:00       entry_1500                   entry                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"allocated_cash": 44275.0, "asset_type": "option", "contract_symbol": "AMGN270115C00480000", "contracts": 23, "early_entry_score": 0.61, "entry_mode": "regular", "entry_option_price": 19.25, "execution_mode": "option", "matched_signals": 14, "option_liquidity_status": "ok", "option_open_interest": 927.0, "option_spread_pct": 7.79, "option_volume": 68.0, "success_rate": 100.0, "ticker": "AMGN", "timing_score": 0.611}
2026-12-03T14:50:04.681630-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           {"early_entry_score": 0.548, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 2.0, "option_spread_pct": 28.17, "option_volume": 1.0, "reason": "no_trade_low_option_liquidity", "ticker": "UPRO", "timing_score": 0.721}
2026-12-03T14:50:04.681630-05:00       entry_1500          timing_overlay                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-03", "training_samples": 6196, "window": 5}
2026-12-03T12:00:04.593328-05:00 early_entry_1200      early_entry_shadow    {"contract_symbol": "GEHC270115C00085000", "current_drop_pct": 0.74, "early_entry_score": 0.787, "early_reclaim_pct": 68.5, "entry_ask": 2.3, "entry_bid": 2.1, "entry_mode": "early", "entry_option_price": 2.2, "hypothetical_budget": 44770.9, "hypothetical_contracts": 203, "matched_signals": 34, "option_liquidity_status": "ok", "option_open_interest": 1066.0, "option_spread_pct": 9.09, "option_volume": 21.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.705, "shadow_only": true, "success_rate": 94.12, "ticker": "GEHC", "timing_score": 0.447, "top_candidates": [{"current_drop_pct": 0.74, "early_entry_score": 0.787, "early_reclaim_pct": 68.5, "matched_signals": 34, "recovery_stability_score": 0.705, "success_rate": 94.12, "ticker": "GEHC", "timing_score": 0.447, "trend_health_status": "ok"}, {"current_drop_pct": 0.8, "early_entry_score": 0.697, "early_reclaim_pct": 72.5, "matched_signals": 44, "recovery_stability_score": 0.637, "success_rate": 88.64, "ticker": "DASH", "timing_score": 0.489, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-03T11:55:05.570087-05:00 early_entry_1155      early_entry_shadow {"contract_symbol": "GEHC270115C00085000", "current_drop_pct": 0.89, "early_entry_score": 0.723, "early_reclaim_pct": 62.4, "entry_ask": 2.25, "entry_bid": 2.05, "entry_mode": "early", "entry_option_price": 2.15, "hypothetical_budget": 44770.9, "hypothetical_contracts": 208, "matched_signals": 30, "option_liquidity_status": "ok", "option_open_interest": 1066.0, "option_spread_pct": 9.3, "option_volume": 21.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.664, "shadow_only": true, "success_rate": 93.33, "ticker": "GEHC", "timing_score": 0.463, "top_candidates": [{"current_drop_pct": 0.89, "early_entry_score": 0.723, "early_reclaim_pct": 62.4, "matched_signals": 30, "recovery_stability_score": 0.664, "success_rate": 93.33, "ticker": "GEHC", "timing_score": 0.463, "trend_health_status": "ok"}, {"current_drop_pct": 0.81, "early_entry_score": 0.696, "early_reclaim_pct": 72.2, "matched_signals": 44, "recovery_stability_score": 0.655, "success_rate": 88.64, "ticker": "DASH", "timing_score": 0.488, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261204093005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261204093005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261204093005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261204093005)

</details>
