# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-07 10:20:04 EST`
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

- Cash: `$94,654.30`
- Equity: `$94,654.30`
- Realized PnL: `$84,654.30`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-07)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
   ADI           80.00               15            2.38              5.81        346.50               100.98         0.747          pass              0.192             28.0                           0.527               -1.51              0.229                  ok            True                  False
   TXN           86.67               15            2.43              4.80        280.13                79.57         0.672          pass              0.372             31.2                           0.565                4.39              0.576                  ok            True                  False
  QCOM           86.96               23            1.83              2.07        161.08                66.06         0.590          pass              0.412             26.9                           0.338                6.64              0.251                  ok            True                  False
  NXPI           90.62               32            1.23              2.31        267.61                70.15         0.570          pass              0.650             54.2                           0.507               12.82              1.422                  ok            True                  False
  PANW           82.35               34            1.53              4.99        464.47                75.37         0.552          pass              0.350             24.1                           0.286               33.83              3.374                  ok            True                  False
   LIN          100.00               21            0.51              1.90        528.10                18.26         0.545          pass              0.629             33.8                           0.281                4.97              0.362                  ok            True                  False
  VRTX           93.33               30            0.89              3.41        545.88                39.47         0.537          pass              0.667             41.6                           0.296                5.33              0.034                  ok            True                  False
   CEG           88.57               35            1.54              2.67        246.91                67.89         0.534          pass              0.597             49.3                           0.666                2.87              0.522                  ok            True                  False
   HON           92.31               26            0.79              1.28        232.19                30.83         0.519          pass              0.614             42.3                           0.326                8.59              0.804                  ok            True                  False
  FAST           93.10               29            0.57              0.22         54.24                25.77         0.515          pass              0.598             23.5                           0.210                6.74              0.533                  ok            True                  False
   WDC           82.35               17            5.53             12.21        310.41               103.61         0.515          pass              0.256             31.7                           0.609               14.26              1.773                  ok            True                  False
   CSX           96.30               27            0.59              0.22         52.27                25.33         0.508          pass              0.582              6.1                           0.213                6.30              0.680                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     detail
2026-12-07T10:20:04.036267-05:00 early_entry_1020 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T10:15:06.411920-05:00 early_entry_1015 early_entry_shadow {"contract_symbol": "NXPI270115C00270000", "current_drop_pct": 0.73, "early_entry_score": 0.784, "early_reclaim_pct": 72.7, "entry_ask": 15.7, "entry_bid": 14.2, "entry_mode": "early", "entry_option_price": 14.95, "hypothetical_budget": 47327.15, "hypothetical_contracts": 31, "matched_signals": 38, "option_liquidity_status": "low_volume", "option_open_interest": 484.0, "option_spread_pct": 10.03, "option_volume": 7.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.699, "shadow_only": true, "success_rate": 92.11, "ticker": "NXPI", "timing_score": 0.564, "top_candidates": [{"current_drop_pct": 0.73, "early_entry_score": 0.784, "early_reclaim_pct": 72.7, "matched_signals": 38, "recovery_stability_score": 0.699, "success_rate": 92.11, "ticker": "NXPI", "timing_score": 0.564, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-07T10:10:07.011886-05:00 early_entry_1010 early_entry_shadow {"contract_symbol": "NXPI270115C00270000", "current_drop_pct": 0.93, "early_entry_score": 0.749, "early_reclaim_pct": 65.2, "entry_ask": 16.5, "entry_bid": 14.6, "entry_mode": "early", "entry_option_price": 15.55, "hypothetical_budget": 47327.15, "hypothetical_contracts": 30, "matched_signals": 37, "option_liquidity_status": "low_volume", "option_open_interest": 484.0, "option_spread_pct": 12.22, "option_volume": 7.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.604, "shadow_only": true, "success_rate": 91.89, "ticker": "NXPI", "timing_score": 0.558, "top_candidates": [{"current_drop_pct": 0.93, "early_entry_score": 0.749, "early_reclaim_pct": 65.2, "matched_signals": 37, "recovery_stability_score": 0.604, "success_rate": 91.89, "ticker": "NXPI", "timing_score": 0.558, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-07T10:05:04.992152-05:00 early_entry_1005 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T10:00:06.296066-05:00 early_entry_1000 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T09:20:06.480437-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {'saved': 91, 'empty': 2}
2026-12-04T15:40:05.105749-05:00      manage_1530               exit                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           {"asset_type": "option", "contract_symbol": "QCOM270115C00170000", "fill_price": 8.91, "pnl": -4950.0, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "QCOM"}
2026-12-04T15:10:05.191380-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "already_processed"}
2026-12-04T15:05:03.200501-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "already_processed"}
2026-12-04T15:00:06.261216-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "already_processed"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261207102004)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261207102004)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261207102004)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261207102004)

</details>
