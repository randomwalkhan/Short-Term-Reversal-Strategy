# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-04 09:40:06 EST`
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
  AMGN     option         option AMGN270115C00480000       2026-12-03                   1     23     44275.0                 44735.0        19.25          19.45      477.92        486.64     last_price_stale                        NaN                unavailable                   False           460.0                   1.04         100.0               14              0.93         31.53             0.0                  35.54                 927.0           68.0               0.08                      ok
```

## Today's Closed Trades (2026-12-04)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day     trend_health_status  call_candidate  early_entry_candidate
   TXN           83.33               12            2.64              5.45        292.29                88.12         0.657          pass              0.295             42.3                           0.653                0.38              0.647                      ok            True                  False
    ZS           81.08               37            0.99              2.11        301.85                96.13         0.624          pass              0.464             64.3                           0.535               45.71              4.014                      ok            True                  False
  CRWD           85.71               42            0.57              1.08        271.16                87.35         0.570          pass              0.663             84.7                           0.527               10.93              1.742                      ok            True                  False
  ABNB           92.31               39            0.61              0.78        181.84                54.05         0.559          pass              0.615             12.5                           0.148                4.79              0.758                      ok            True                  False
  NXPI           84.21               19            2.32              4.65        284.83                72.35         0.556          pass              0.385             52.4                           0.725               11.28              1.561                      ok            True                  False
  AMZN           83.87               31            0.69              1.25        258.25                40.37         0.518          pass              0.504             69.8                           0.516               -0.14              0.364                      ok            True                  False
   WDC           81.25               16            5.83             13.46        323.84               124.44         0.507          pass              0.163             13.1                           0.293                4.58              1.810                      ok            True                  False
   BKR           80.00               25            1.30              0.45         49.22                43.55         0.505          pass              0.216             22.0                           0.244                4.50              0.904                      ok            True                  False
   APP           88.89               45            0.60              1.67        400.11               117.82         0.500          pass              0.738             83.7                           0.594                5.12              1.350                      ok            True                   True
   ADI           75.00               12            3.06              7.85        362.53               108.26         0.708          pass              0.188             34.6                           0.598               -6.03              0.068                      ok           False                  False
  UPRO           76.19               21            2.19              1.96        126.97                93.65         0.646          pass              0.270             44.1                           0.313                6.03              1.342                      ok           False                  False
  DXCM           89.19               37            0.68              0.34         71.39                73.35         0.602          pass              0.682             65.5                           0.495              -11.40             -0.860 downtrend_blocked_slope           False                  False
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

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261204094006)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261204094006)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261204094006)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261204094006)

</details>
