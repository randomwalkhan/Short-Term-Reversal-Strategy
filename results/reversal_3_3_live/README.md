# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-18 10:35:05 EST`
Last processed slot: `manage_1030`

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

- Cash: `$73,151.15`
- Equity: `$73,151.15`
- Realized PnL: `$63,151.15`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-18)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
   ADI           93.75               32            0.99              2.51        361.79               102.70         0.760          pass              0.753             54.4                           0.630                2.95              0.261                  ok            True                  False
   TXN           91.43               35            0.64              1.31        290.32                85.43         0.692          pass              0.756             71.8                           0.781                2.42              0.095                  ok            True                   True
  MCHP           80.00               30            1.08              0.48         63.39                86.75         0.682          pass              0.377             58.4                           0.742                0.66              0.103                  ok            True                  False
  NXPI           89.66               29            1.30              2.49        271.69                79.09         0.665          pass              0.536             28.5                           0.455                0.63              0.039                  ok            True                  False
  QCOM           83.33               30            1.45              1.71        167.28                76.04         0.623          pass              0.390             35.1                           0.569                2.22              0.181                  ok            True                  False
  SOXL           60.00               25            8.38              2.65         43.97               286.31         0.866          pass              0.247             20.0                           0.440                8.17              1.396                  ok           False                  False
  NVDA           63.64               33            1.30              1.25        137.23               134.01         0.794          pass              0.369             45.4                           0.421               -2.03             -0.259                  ok           False                  False
  MPWR           63.64               22            3.33             35.89       1524.59               117.65         0.685          pass              0.195             15.4                           0.196               11.12              1.137                  ok           False                  False
  KLAC           73.53               34            1.55              1.64        150.60                96.62         0.661          pass              0.381             51.8                           0.604                2.27              0.253                  ok           False                  False
  AVGO           68.97               29            1.11              3.03        387.75                78.61         0.633          pass              0.324             44.8                           0.393               21.29              2.348                  ok           False                  False
  MRVL           72.41               29            3.14              3.88        175.02               110.35         0.621          pass              0.258             23.1                           0.326               12.66              1.396                  ok           False                  False
  AMAT           64.71               17            4.27              9.77        322.38                98.03         0.592          pass              0.140             11.2                           0.282               -2.79             -0.275                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 detail
2026-12-18T10:35:05.713337-05:00 early_entry_1035 early_entry_shadow {"contract_symbol": "TXN270122C00290000", "current_drop_pct": 0.64, "early_entry_score": 0.756, "early_reclaim_pct": 71.8, "entry_ask": 15.7, "entry_bid": 13.35, "entry_mode": "early", "entry_option_price": 14.525, "hypothetical_budget": 36575.58, "hypothetical_contracts": 25, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 0.0, "option_spread_pct": 16.18, "option_volume": 12.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.781, "shadow_only": true, "success_rate": 91.43, "ticker": "TXN", "timing_score": 0.692, "top_candidates": [{"current_drop_pct": 0.64, "early_entry_score": 0.756, "early_reclaim_pct": 71.8, "matched_signals": 35, "recovery_stability_score": 0.781, "success_rate": 91.43, "ticker": "TXN", "timing_score": 0.692, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-18T10:30:06.576973-05:00 early_entry_1030 early_entry_shadow {"contract_symbol": "TXN270122C00290000", "current_drop_pct": 0.68, "early_entry_score": 0.738, "early_reclaim_pct": 70.2, "entry_ask": 15.55, "entry_bid": 13.15, "entry_mode": "early", "entry_option_price": 14.35, "hypothetical_budget": 36575.58, "hypothetical_contracts": 25, "matched_signals": 34, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 0.0, "option_spread_pct": 16.72, "option_volume": 12.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.767, "shadow_only": true, "success_rate": 91.18, "ticker": "TXN", "timing_score": 0.695, "top_candidates": [{"current_drop_pct": 0.68, "early_entry_score": 0.738, "early_reclaim_pct": 70.2, "matched_signals": 34, "recovery_stability_score": 0.767, "success_rate": 91.18, "ticker": "TXN", "timing_score": 0.695, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-18T10:25:06.109539-05:00 early_entry_1025 early_entry_shadow  {"contract_symbol": "TXN270122C00290000", "current_drop_pct": 0.67, "early_entry_score": 0.752, "early_reclaim_pct": 70.5, "entry_ask": 15.5, "entry_bid": 13.15, "entry_mode": "early", "entry_option_price": 14.325, "hypothetical_budget": 36575.58, "hypothetical_contracts": 25, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 0.0, "option_spread_pct": 16.4, "option_volume": 12.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.704, "shadow_only": true, "success_rate": 91.43, "ticker": "TXN", "timing_score": 0.691, "top_candidates": [{"current_drop_pct": 0.67, "early_entry_score": 0.752, "early_reclaim_pct": 70.5, "matched_signals": 35, "recovery_stability_score": 0.704, "success_rate": 91.43, "ticker": "TXN", "timing_score": 0.691, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-18T10:20:05.484194-05:00 early_entry_1020 early_entry_shadow    {"contract_symbol": "TXN270122C00290000", "current_drop_pct": 0.83, "early_entry_score": 0.691, "early_reclaim_pct": 63.6, "entry_ask": 15.5, "entry_bid": 13.15, "entry_mode": "early", "entry_option_price": 14.325, "hypothetical_budget": 36575.58, "hypothetical_contracts": 25, "matched_signals": 32, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 0.0, "option_spread_pct": 16.4, "option_volume": 12.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.58, "shadow_only": true, "success_rate": 90.62, "ticker": "TXN", "timing_score": 0.698, "top_candidates": [{"current_drop_pct": 0.83, "early_entry_score": 0.691, "early_reclaim_pct": 63.6, "matched_signals": 32, "recovery_stability_score": 0.58, "success_rate": 90.62, "ticker": "TXN", "timing_score": 0.698, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-18T10:15:05.758311-05:00 early_entry_1015 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T10:10:05.624143-05:00 early_entry_1010 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T10:05:06.365287-05:00 early_entry_1005 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T10:00:05.751629-05:00 early_entry_1000 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T09:20:06.696773-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              {'saved': 91, 'empty': 2}
2026-12-17T15:10:06.298420-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        {"reason": "already_processed"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261218103505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261218103505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261218103505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261218103505)

</details>
