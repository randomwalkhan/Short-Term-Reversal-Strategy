# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-07 10:15:06 EST`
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
   ADI           80.00               15            2.42              5.91        346.46               100.98         0.745          pass              0.188             26.8                           0.461               -1.55              0.227                  ok            True                  False
   TXN           87.50               16            2.16              4.27        280.36                79.57         0.682          pass              0.425             38.8                           0.619                4.68              0.589                  ok            True                  False
  QCOM           87.50               24            1.80              2.04        161.10                66.06         0.586          pass              0.436             28.1                           0.341                6.67              0.252                  ok            True                  False
  PANW           84.21               38            0.88              2.88        465.37                75.37         0.566          pass              0.524             56.2                           0.595               34.71              3.403                  ok            True                  False
  NXPI           92.11               38            0.73              1.38        268.01                70.15         0.564          pass              0.784             72.7                           0.699               13.39              1.445                  ok            True                   True
   CEG           84.00               25            2.19              3.79        246.42                67.89         0.553          pass              0.346             28.0                           0.530                2.20              0.492                  ok            True                  False
   LIN          100.00               21            0.53              1.97        528.08                18.26         0.544          pass              0.622             31.5                           0.293                4.95              0.361                  ok            True                  False
  VRTX           93.10               29            1.01              3.87        545.68                39.47         0.535          pass              0.631             33.7                           0.283                5.20              0.029                  ok            True                  False
   HON           92.31               26            0.81              1.32        232.17                30.83         0.517          pass              0.608             40.4                           0.353                8.56              0.803                  ok            True                  False
  FAST           93.10               29            0.57              0.22         54.24                25.77         0.515          pass              0.598             23.5                           0.216                6.74              0.533                  ok            True                  False
  SNPS           81.25               32            1.13              3.20        405.08                53.89         0.510          pass              0.437             68.7                           0.802                1.44              0.089                  ok            True                  False
   CSX           96.43               28            0.53              0.20         52.28                25.33         0.506          pass              0.608             12.5                           0.148                6.36              0.682                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     detail
2026-12-07T10:15:06.411920-05:00 early_entry_1015 early_entry_shadow {"contract_symbol": "NXPI270115C00270000", "current_drop_pct": 0.73, "early_entry_score": 0.784, "early_reclaim_pct": 72.7, "entry_ask": 15.7, "entry_bid": 14.2, "entry_mode": "early", "entry_option_price": 14.95, "hypothetical_budget": 47327.15, "hypothetical_contracts": 31, "matched_signals": 38, "option_liquidity_status": "low_volume", "option_open_interest": 484.0, "option_spread_pct": 10.03, "option_volume": 7.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.699, "shadow_only": true, "success_rate": 92.11, "ticker": "NXPI", "timing_score": 0.564, "top_candidates": [{"current_drop_pct": 0.73, "early_entry_score": 0.784, "early_reclaim_pct": 72.7, "matched_signals": 38, "recovery_stability_score": 0.699, "success_rate": 92.11, "ticker": "NXPI", "timing_score": 0.564, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-07T10:10:07.011886-05:00 early_entry_1010 early_entry_shadow {"contract_symbol": "NXPI270115C00270000", "current_drop_pct": 0.93, "early_entry_score": 0.749, "early_reclaim_pct": 65.2, "entry_ask": 16.5, "entry_bid": 14.6, "entry_mode": "early", "entry_option_price": 15.55, "hypothetical_budget": 47327.15, "hypothetical_contracts": 30, "matched_signals": 37, "option_liquidity_status": "low_volume", "option_open_interest": 484.0, "option_spread_pct": 12.22, "option_volume": 7.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.604, "shadow_only": true, "success_rate": 91.89, "ticker": "NXPI", "timing_score": 0.558, "top_candidates": [{"current_drop_pct": 0.93, "early_entry_score": 0.749, "early_reclaim_pct": 65.2, "matched_signals": 37, "recovery_stability_score": 0.604, "success_rate": 91.89, "ticker": "NXPI", "timing_score": 0.558, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-07T10:05:04.992152-05:00 early_entry_1005 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T10:00:06.296066-05:00 early_entry_1000 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T09:20:06.480437-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {'saved': 91, 'empty': 2}
2026-12-04T15:40:05.105749-05:00      manage_1530               exit                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           {"asset_type": "option", "contract_symbol": "QCOM270115C00170000", "fill_price": 8.91, "pnl": -4950.0, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "QCOM"}
2026-12-04T15:10:05.191380-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "already_processed"}
2026-12-04T15:05:03.200501-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "already_processed"}
2026-12-04T15:00:06.261216-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "already_processed"}
2026-12-04T14:55:06.069193-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {"reason": "already_processed"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261207101506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261207101506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261207101506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261207101506)

</details>
