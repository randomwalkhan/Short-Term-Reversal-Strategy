# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-30 14:30:06 EST`
Last processed slot: `manage_1430`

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
  DXCM           88.89               36            0.80              0.46         81.93                69.30         0.646          pass              0.564             29.8                           0.415                6.14              0.600                  ok            True                  False
  NXPI           90.32               31            1.19              2.24        268.18                63.35         0.586          pass              0.487              4.5                           0.205               10.05              0.607                  ok            True                  False
  CHTR          100.00               36            0.90              1.15        182.46                58.45         0.578          pass              0.665             11.4                           0.136                4.52              0.634                  ok            True                  False
   WDC           80.00               40            0.69              1.70        350.15                73.91         0.573          pass              0.289             10.7                           0.193               11.27              0.322                  ok            True                  False
  CTAS           91.67               12            1.26              2.04        230.95                22.39         0.570          pass              0.428             15.7                           0.235                5.72              0.571                  ok            True                  False
   ADI           91.67               24            1.72              4.32        356.79                55.73         0.555          pass              0.471              3.5                           0.176                9.06              0.540                  ok            True                  False
  TTWO           84.21               19            1.92              2.81        207.62                50.17         0.550          pass              0.236              2.9                           0.174               -1.38              0.143                  ok            True                  False
  ORLY           88.89               18            1.19              0.76         90.52                25.93         0.549          pass              0.357              4.0                           0.187                4.58              0.606                  ok            True                  False
   LIN           85.71               14            0.99              3.54        510.44                17.18         0.545          pass              0.262              9.6                           0.246                3.90              0.506                  ok            True                  False
 CMCSA           93.55               31            0.96              0.19         27.43                40.28         0.542          pass              0.615             19.7                           0.302                5.64              0.797                  ok            True                  False
  PYPL          100.00               11            1.82              0.72         56.18                24.98         0.534          pass              0.465              1.6                           0.158                4.55              0.589                  ok            True                  False
  CPRT           94.29               35            0.65              0.15         34.02                43.44         0.528          pass              0.625              8.3                           0.207                3.48              0.516                  ok            True                  False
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

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261230143006)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261230143006)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261230143006)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261230143006)

</details>
