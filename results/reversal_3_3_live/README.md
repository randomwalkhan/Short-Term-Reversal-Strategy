# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-23 10:15:05 EST`
Last processed slot: `early_entry_1015`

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

- Cash: `$34,008.90`
- Equity: `$68,728.90`
- Realized PnL: `$56,648.90`
- Unrealized PnL: `$2,080.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  QCOM     option         option QCOM270219C00150000       2026-12-22                   1     16     32640.0                 34720.0         20.4           21.7      162.15        162.87          bid_ask_mid                       21.7                bid_ask_mid                    True          2080.0                   6.37         80.77               26              1.82          53.8           57.48                  70.59                1040.0           21.0               0.04                      ok
```

## Today's Closed Trades (2026-12-23)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
   TXN           90.91               33            0.75              1.53        291.20                73.33         0.655          pass              0.647             45.8                           0.564                1.81              0.896                  ok            True                  False
  MCHP           81.82               33            0.64              0.30         66.01                74.89         0.654          pass              0.447             59.9                           0.376                7.89              1.399                  ok            True                  False
  NXPI           92.31               39            0.52              0.96        264.63                70.32         0.614          pass              0.800             72.3                           0.641                0.61              0.727                  ok            True                   True
  CHTR          100.00               40            0.54              0.66        175.41                66.92         0.567          pass              0.754             32.4                           0.297               -4.02             -0.071                  ok            True                  False
   APP           89.74               39            0.93              3.23        496.22                61.70         0.541          pass              0.547             13.3                           0.179               12.81              1.540                  ok            True                  False
  MSFT           85.71               35            0.62              2.00        458.05                38.01         0.520          pass              0.457             28.6                           0.268               -0.40              0.356                  ok            True                  False
  SOXL           67.57               37            0.73              0.20         38.07               226.38         0.916          pass              0.531             86.3                           0.729                5.05              2.696                  ok           False                  False
   ADI           94.87               39            0.42              1.05        356.14                93.30         0.718          pass              0.894             77.3                           0.671                2.77              0.927                  ok           False                  False
  MPWR           72.97               37            0.57              5.61       1415.85               100.04         0.690          pass              0.477             75.9                           0.654                3.86              1.248                  ok           False                  False
    MU           71.05               38            0.23              1.25        773.38                98.83         0.680          pass              0.525             90.3                           0.738                4.47              0.902                  ok           False                  False
  DXCM           90.24               41            0.47              0.27         80.23                70.72         0.621          pass              0.543              2.6                           0.099                2.70              0.490                  ok           False                  False
  MRVL           77.50               40            0.65              0.74        161.21                87.20         0.615          pass              0.490             76.0                           0.676                4.29              1.405                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  detail
2026-12-23T10:15:05.611445-05:00 early_entry_1015 early_entry_shadow      {"contract_symbol": "NXPI270219C00270000", "current_drop_pct": 0.52, "early_entry_score": 0.8, "early_reclaim_pct": 72.3, "entry_ask": 19.1, "entry_bid": 16.0, "entry_mode": "early", "entry_option_price": 17.55, "hypothetical_budget": 17004.45, "hypothetical_contracts": 9, "matched_signals": 39, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 7.0, "option_spread_pct": 17.66, "option_volume": 12.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.641, "shadow_only": true, "success_rate": 92.31, "ticker": "NXPI", "timing_score": 0.614, "top_candidates": [{"current_drop_pct": 0.52, "early_entry_score": 0.8, "early_reclaim_pct": 72.3, "matched_signals": 39, "recovery_stability_score": 0.641, "success_rate": 92.31, "ticker": "NXPI", "timing_score": 0.614, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-23T10:10:06.764403-05:00 early_entry_1010 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-23T10:05:06.972184-05:00 early_entry_1005 early_entry_shadow                    {"contract_symbol": "ADI270219C00350000", "current_drop_pct": 0.62, "early_entry_score": 0.86, "early_reclaim_pct": 66.6, "entry_ask": 29.8, "entry_bid": 26.5, "entry_mode": "early", "entry_option_price": 28.15, "hypothetical_budget": 17004.45, "hypothetical_contracts": 6, "matched_signals": 39, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 1.0, "option_spread_pct": 11.72, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.707, "shadow_only": true, "success_rate": 94.87, "ticker": "ADI", "timing_score": 0.708, "top_candidates": [{"current_drop_pct": 0.62, "early_entry_score": 0.86, "early_reclaim_pct": 66.6, "matched_signals": 39, "recovery_stability_score": 0.707, "success_rate": 94.87, "ticker": "ADI", "timing_score": 0.708, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-23T10:00:06.140810-05:00 early_entry_1000 early_entry_shadow {"contract_symbol": "NXPI270219C00270000", "current_drop_pct": 0.59, "early_entry_score": 0.764, "early_reclaim_pct": 68.2, "entry_ask": 18.7, "entry_bid": 15.2, "entry_mode": "early", "entry_option_price": 16.95, "hypothetical_budget": 17004.45, "hypothetical_contracts": 10, "matched_signals": 37, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 7.0, "option_spread_pct": 20.65, "option_volume": 12.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.683, "shadow_only": true, "success_rate": 91.89, "ticker": "NXPI", "timing_score": 0.622, "top_candidates": [{"current_drop_pct": 0.59, "early_entry_score": 0.764, "early_reclaim_pct": 68.2, "matched_signals": 37, "recovery_stability_score": 0.683, "success_rate": 91.89, "ticker": "NXPI", "timing_score": 0.622, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-23T09:35:06.557977-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {'saved': 91, 'empty': 2}
2026-12-23T09:30:05.171534-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {'saved': 91, 'empty': 2}
2026-12-23T09:25:05.542020-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {'saved': 91, 'empty': 2}
2026-12-23T09:20:06.006655-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {'saved': 91, 'empty': 2}
2026-12-23T09:15:06.363018-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {'saved': 91, 'empty': 2}
2026-12-23T09:10:04.962871-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {'saved': 91, 'empty': 2}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261223101505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261223101505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261223101505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261223101505)

</details>
