# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-02 10:10:04 EST`
Last processed slot: `manage_1000`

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

- Cash: `$93,945.80`
- Equity: `$93,945.80`
- Realized PnL: `$83,945.80`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-02)

```text
ticker asset_type execution_mode          instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct           exit_reason
  PANW     option         option PANW270115C00400000     16          2026-12-01         2026-12-02       30.525     27.4725 -4884.0       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
   ADI           82.35               17            2.13              5.52        366.83               106.65         0.776          pass              0.208              7.0                           0.193               -5.83             -0.712                  ok            True                  False
   APP           90.00               40            1.23              3.69        426.24               118.00         0.727          pass              0.687             49.2                           0.407                5.92              1.057                  ok            True                  False
   TXN           84.62               13            2.44              5.04        292.84                87.32         0.717          pass              0.223              2.6                           0.235               -2.73             -0.054                  ok            True                  False
  QCOM           81.25               32            1.23              1.47        170.04                75.42         0.613          pass              0.378             45.6                           0.469                1.14              0.776                  ok            True                  False
  NXPI           86.36               22            1.86              3.52        268.76                65.51         0.606          pass              0.402             30.7                           0.375                5.04              0.622                  ok            True                  False
  CRWD           82.14               28            1.85              3.01        231.68                74.39         0.575          pass              0.413             59.5                           0.815                4.14             -0.070                  ok            True                  False
  TTWO           89.66               29            1.15              1.95        239.95                61.08         0.568          pass              0.539             32.9                           0.296               16.71              1.683                  ok            True                  False
  META           81.82               33            0.82              3.71        646.38                49.43         0.538          pass              0.340             28.3                           0.170                3.85              0.745                  ok            True                  False
  SOXL           60.00               25            6.81              2.18         44.74               318.02         0.948          pass              0.309             38.1                           0.411              -13.26             -1.254                  ok           False                  False
  DRAM           60.00               35            0.59              0.18         42.80               137.77         0.820          pass              0.503             84.7                           0.778                9.49              1.015                  ok           False                  False
  NVDA           76.92               13            3.60              3.94        154.73               128.46         0.785          pass              0.144             15.0                           0.272               -3.00              0.355                  ok           False                  False
  MPWR           63.64               22            2.40             23.92       1415.52               126.99         0.754          pass              0.315             53.3                           0.446                5.63              0.682                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                              detail
2026-12-02T10:10:04.309925-05:00 early_entry_1010 early_entry_shadow                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T10:05:05.425570-05:00 early_entry_1005 early_entry_shadow                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T10:00:04.306135-05:00 early_entry_1000 early_entry_shadow                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T09:55:06.384124-05:00      manage_1000               exit {"asset_type": "option", "contract_symbol": "PANW270115C00400000", "fill_price": 27.4725, "pnl": -4884.0, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "PANW"}
2026-12-02T00:00:02.220932-05:00     data_refresh       data_refresh                                                                                                                                                           {'saved': 91, 'empty': 2}
2026-12-01T15:10:06.166605-05:00       entry_1500       slot_skipped                                                                                                                                                     {"reason": "already_processed"}
2026-12-01T15:05:05.584966-05:00       entry_1500       slot_skipped                                                                                                                                                     {"reason": "already_processed"}
2026-12-01T15:00:05.127825-05:00       entry_1500       slot_skipped                                                                                                                                                     {"reason": "already_processed"}
2026-12-01T14:55:06.108772-05:00       entry_1500       slot_skipped                                                                                                                                                     {"reason": "already_processed"}
2026-12-01T14:50:06.640159-05:00       entry_1500     timing_overlay                                                                        {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-01", "training_samples": 6208, "window": 5}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261202101004)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261202101004)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261202101004)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261202101004)

</details>
