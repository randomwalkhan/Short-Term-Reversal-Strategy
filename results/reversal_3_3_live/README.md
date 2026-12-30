# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-30 14:10:05 EST`
Last processed slot: `manage_1400`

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

- Cash: `$70,770.90`
- Equity: `$70,770.90`
- Realized PnL: `$60,770.90`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-30)

```text
ticker asset_type execution_mode         instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct           exit_reason
   TXN     option         option TXN270129C00290000     22          2026-12-29         2026-12-30         16.9       15.21 -3718.0       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  DXCM           89.74               39            0.69              0.40         81.96                69.30         0.636          pass              0.635             39.4                           0.540                6.25              0.605                  ok            True                  False
  NXPI           91.67               36            0.75              1.41        268.54                63.35         0.587          pass              0.639             31.9                           0.402               10.54              0.628                  ok            True                  False
  CHTR          100.00               39            0.57              0.73        182.64                58.45         0.582          pass              0.753             33.8                           0.341                4.87              0.649                  ok            True                  False
  CTAS          100.00               10            1.40              2.27        230.85                22.39         0.581          pass              0.475              5.5                           0.092                5.56              0.565                  ok            True                  False
   ADI           93.33               30            1.27              3.19        357.27                55.73         0.553          pass              0.560              5.3                           0.128                9.56              0.561                  ok            True                  False
  TTWO           84.00               25            1.36              1.98        207.97                50.17         0.550          pass              0.270              2.9                           0.312               -0.82              0.169                  ok            True                  False
   LIN           86.67               15            0.94              3.35        510.52                17.18         0.544          pass              0.309             14.5                           0.303                3.95              0.508                  ok            True                  False
  ORLY           90.00               20            1.13              0.72         90.53                25.93         0.542          pass              0.388              0.0                           0.036                4.64              0.608                  ok            True                  False
 CMCSA           93.33               30            1.09              0.21         27.42                40.28         0.539          pass              0.548              1.6                           0.073                5.51              0.791                  ok            True                  False
  CPRT           94.44               36            0.54              0.13         34.03                43.44         0.532          pass              0.659             15.9                           0.273                3.59              0.521                  ok            True                  False
   TXN           87.50               24            1.96              4.01        290.29                53.87         0.531          pass              0.353              2.3                           0.084               10.52              0.682                  ok            True                  False
  PYPL           94.12               17            1.47              0.58         56.24                24.98         0.517          pass              0.475              0.0                           0.064                4.92              0.605                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                          detail
2026-12-30T13:32:30.160266-05:00      manage_1330               exit {"asset_type": "option", "contract_symbol": "TXN270129C00290000", "fill_price": 15.21, "pnl": -3718.0, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "TXN"}
2026-12-30T12:00:06.985993-05:00 early_entry_1200 early_entry_shadow                                                                                                           {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T11:55:04.061378-05:00 early_entry_1155 early_entry_shadow                                                                                                           {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T11:50:05.090379-05:00 early_entry_1150 early_entry_shadow                                                                                                           {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T11:45:05.145987-05:00 early_entry_1145 early_entry_shadow                                                                                                           {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T11:40:06.526111-05:00 early_entry_1140 early_entry_shadow                                                                                                           {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T11:35:06.105902-05:00 early_entry_1135 early_entry_shadow                                                                                                           {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T11:30:06.169256-05:00 early_entry_1130 early_entry_shadow                                                                                                           {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T11:25:06.064842-05:00 early_entry_1125 early_entry_shadow                                                                                                           {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T11:20:05.817552-05:00 early_entry_1120 early_entry_shadow                                                                                                           {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261230141005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261230141005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261230141005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261230141005)

</details>
