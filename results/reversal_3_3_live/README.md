# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-31 12:00:06 EST`
Last processed slot: `manage_1200`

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

- Cash: `$35,520.90`
- Equity: `$68,770.90`
- Realized PnL: `$60,770.90`
- Unrealized PnL: `$-2,000.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode           instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
 CMCSA     option         option CMCSA270219C00027000       2026-12-30                   1    250     35250.0                 33250.0         1.41           1.33       27.34         27.16          bid_ask_mid                       1.33                bid_ask_mid                    True         -2000.0                  -5.67         94.12               34              0.62         30.96           31.74                  40.28                 630.0          257.0               0.04                      ok
```

## Today's Closed Trades (2026-12-31)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  DXCM           88.57               35            0.88              0.50         81.79                68.51         0.641          pass              0.557             32.4                           0.503                4.39              0.457                  ok            True                  False
  NXPI           87.50               24            1.84              3.44        264.83                61.18         0.577          pass              0.378              8.9                           0.169                3.46              0.028                  ok            True                  False
   APP           92.31               26            1.73              5.99        492.57                59.28         0.573          pass              0.604             37.3                           0.525                8.56              0.758                  ok            True                  False
  CTAS          100.00               10            1.40              2.24        227.99                22.72         0.566          pass              0.484              9.2                           0.232                3.75              0.380                  ok            True                  False
  CHTR          100.00               35            1.10              1.38        178.61                58.31         0.545          pass              0.811             63.3                           0.688                2.83              0.389                  ok            True                   True
   ADI           93.10               29            1.37              3.40        353.10                52.68         0.540          pass              0.564             11.3                           0.266                3.09             -0.032                  ok            True                  False
   TXN           88.89               27            1.54              3.10        285.75                52.57         0.539          pass              0.443             12.8                           0.255                3.44              0.015                  ok            True                  False
   LIN           83.33               12            1.09              3.86        504.62                17.08         0.538          pass              0.178              7.3                           0.185                2.63              0.362                  ok            True                  False
  ORLY           85.71               14            1.41              0.89         89.40                25.25         0.537          pass              0.248              5.2                           0.203                3.00              0.484                  ok            True                  False
  TTWO           89.19               37            0.58              0.83        205.42                49.69         0.536          pass              0.567             29.5                           0.338                1.50              0.055                  ok            True                  False
 CMCSA           93.94               33            0.79              0.15         27.31                40.10         0.535          pass              0.677             32.8                           0.470                6.12              0.714                  ok            True                  False
  VRSK           92.59               27            0.58              0.87        213.93                27.85         0.532          pass              0.597             31.7                           0.299                2.99              0.492                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               detail
2026-12-31T12:00:06.489359-05:00 early_entry_1200 early_entry_shadow {"contract_symbol": "CHTR270219C00175000", "current_drop_pct": 1.1, "early_entry_score": 0.811, "early_reclaim_pct": 63.3, "entry_ask": 18.2, "entry_bid": 15.6, "entry_mode": "early", "entry_option_price": 16.9, "hypothetical_budget": 17760.45, "hypothetical_contracts": 10, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 56.0, "option_spread_pct": 15.38, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.688, "shadow_only": true, "success_rate": 100.0, "ticker": "CHTR", "timing_score": 0.545, "top_candidates": [{"current_drop_pct": 1.1, "early_entry_score": 0.811, "early_reclaim_pct": 63.3, "matched_signals": 35, "recovery_stability_score": 0.688, "success_rate": 100.0, "ticker": "CHTR", "timing_score": 0.545, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-31T11:55:06.476569-05:00 early_entry_1155 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:50:06.738700-05:00 early_entry_1150 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:45:06.142611-05:00 early_entry_1145 early_entry_shadow {"contract_symbol": "CHTR270219C00175000", "current_drop_pct": 1.14, "early_entry_score": 0.807, "early_reclaim_pct": 62.0, "entry_ask": 18.2, "entry_bid": 15.6, "entry_mode": "early", "entry_option_price": 16.9, "hypothetical_budget": 17760.45, "hypothetical_contracts": 10, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 56.0, "option_spread_pct": 15.38, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.71, "shadow_only": true, "success_rate": 100.0, "ticker": "CHTR", "timing_score": 0.542, "top_candidates": [{"current_drop_pct": 1.14, "early_entry_score": 0.807, "early_reclaim_pct": 62.0, "matched_signals": 35, "recovery_stability_score": 0.71, "success_rate": 100.0, "ticker": "CHTR", "timing_score": 0.542, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-31T11:40:05.485100-05:00 early_entry_1140 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:35:06.486427-05:00 early_entry_1135 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:30:04.408906-05:00 early_entry_1130 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:25:05.877798-05:00 early_entry_1125 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:20:02.215951-05:00 early_entry_1120 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:15:05.482387-05:00 early_entry_1115 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261231120006)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261231120006)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261231120006)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261231120006)

</details>
