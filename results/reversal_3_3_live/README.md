# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-28 14:50:05 EST`
Last processed slot: `entry_1500`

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

- Cash: `$35,128.90`
- Equity: `$69,168.90`
- Realized PnL: `$59,168.90`
- Unrealized PnL: `$0.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  CRWD     option         option CRWD270219C00260000       2026-12-28                   0     16     34040.0                 34040.0        21.28          21.28      258.27        258.28          bid_ask_mid                      21.28                bid_ask_mid                    True             0.0                    0.0          80.0               40              0.53         55.74           55.74                  74.31                1499.0          146.0               0.04                      ok
```

## Today's Closed Trades (2026-12-28)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
   WDC           80.00               40            0.52              1.30        359.21                82.52         0.628          pass              0.524             87.1                           0.756               17.78              1.609                  ok            True                  False
  CRWD           80.00               40            0.53              0.96        259.23                74.31         0.620          pass              0.502             80.1                           0.665               11.61              1.457                  ok            True                  False
  QCOM           84.38               32            0.95              1.09        164.39                61.61         0.584          pass              0.482             53.6                           0.645                4.91              0.959                  ok            True                  False
   APP           93.10               29            1.59              5.62        503.24                61.43         0.566          pass              0.656             41.2                           0.319               10.94              1.700                  ok            True                  False
  TMUS           87.50               24            0.67              0.81        172.54                30.67         0.549          pass              0.406             19.2                           0.250                8.51              1.171                  ok            True                  False
  CSCO           80.00               35            0.61              0.57        132.99                39.42         0.519          pass              0.330             37.3                           0.331               12.62              1.424                  ok            True                  False
  PYPL           93.55               31            0.63              0.25         57.06                26.37         0.503          pass              0.690             46.3                           0.376                2.38              0.540                  ok            True                  False
  PCAR          100.00               14            0.07              0.05        107.51                29.92         0.681          pass              0.765             90.2                           0.693                2.15              0.405                  ok           False                  False
  MPWR           74.36               39            0.25              2.51       1434.20                87.22         0.643          pass              0.533             91.7                           0.753                5.18              1.003                  ok           False                  False
  UPRO           72.41               29            0.59              0.52        126.60                63.71         0.643          pass              0.409             72.7                           0.726               14.90              2.132                  ok           False                  False
    ZS           81.40               43            0.22              0.45        289.23                75.75         0.631          pass              0.571             90.2                           0.675               11.94              1.473                  ok           False                  False
  PANW           82.05               39            0.33              1.17        500.45                65.08         0.610          pass              0.558             83.1                           0.670               13.52              1.659                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            detail
2026-12-28T14:50:05.511263-05:00       entry_1500                   entry                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"allocated_cash": 34040.0, "asset_type": "option", "contract_symbol": "CRWD270219C00260000", "contracts": 16, "early_entry_score": 0.502, "entry_mode": "regular", "entry_option_price": 21.275, "execution_mode": "option", "matched_signals": 40, "option_liquidity_status": "ok", "option_open_interest": 1499.0, "option_spread_pct": 4.0, "option_volume": 146.0, "success_rate": 80.0, "ticker": "CRWD", "timing_score": 0.62}
2026-12-28T14:50:05.511263-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          {"early_entry_score": 0.524, "option_liquidity_status": "low_volume", "option_open_interest": 110.0, "option_spread_pct": 7.54, "option_volume": 3.0, "reason": "no_trade_low_option_liquidity", "ticker": "WDC", "timing_score": 0.628}
2026-12-28T14:50:05.511263-05:00       entry_1500          timing_overlay                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-28", "training_samples": 6101, "window": 5}
2026-12-28T12:00:05.366292-05:00 early_entry_1200      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T11:55:06.371538-05:00 early_entry_1155      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T11:50:04.392383-05:00 early_entry_1150      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T11:45:01.361799-05:00 early_entry_1145      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T11:40:05.915456-05:00 early_entry_1140      early_entry_shadow {"contract_symbol": "TXN270129C00280000", "current_drop_pct": 0.6, "early_entry_score": 0.729, "early_reclaim_pct": 66.6, "entry_ask": 24.2, "entry_bid": 21.5, "entry_mode": "early", "entry_option_price": 22.85, "hypothetical_budget": 34584.45, "hypothetical_contracts": 15, "matched_signals": 35, "option_liquidity_status": "ok", "option_open_interest": 282.0, "option_spread_pct": 11.82, "option_volume": 38.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.59, "shadow_only": true, "success_rate": 91.43, "ticker": "TXN", "timing_score": 0.573, "top_candidates": [{"current_drop_pct": 0.6, "early_entry_score": 0.729, "early_reclaim_pct": 66.6, "matched_signals": 35, "recovery_stability_score": 0.59, "success_rate": 91.43, "ticker": "TXN", "timing_score": 0.573, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-28T11:35:06.366656-05:00 early_entry_1135      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T11:30:03.403950-05:00 early_entry_1130      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261228145005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261228145005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261228145005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261228145005)

</details>
