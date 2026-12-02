# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-02 10:15:05 EST`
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
   APP           88.89               36            1.41              4.21        426.01               118.00         0.738          pass              0.610             41.9                           0.318                5.73              1.049                  ok            True                  False
  QCOM           80.65               31            1.27              1.52        170.02                75.42         0.616          pass              0.350             43.7                           0.363                1.09              0.774                  ok            True                  False
  NXPI           84.21               19            2.05              3.87        268.61                65.51         0.612          pass              0.305             23.8                           0.268                4.84              0.614                  ok            True                  False
  CDNS           81.82               22            1.94              4.23        310.32                56.99         0.581          pass              0.216              9.7                           0.261               -0.29              0.190                  ok            True                  False
  TTWO           88.89               27            1.18              1.99        239.93                61.08         0.578          pass              0.502             31.4                           0.286               16.68              1.682                  ok            True                  False
  CRWD           82.14               28            1.83              2.98        231.69                74.39         0.576          pass              0.414             59.9                           0.820                4.16             -0.069                  ok            True                  False
  META           80.65               31            0.92              4.15        646.19                49.43         0.544          pass              0.271             19.7                           0.125                3.74              0.741                  ok            True                  False
  SOXL           56.52               23            7.57              2.42         44.63               318.02         0.940          pass              0.274             31.1                           0.286              -13.98             -1.291                  ok           False                  False
  DRAM           62.50               32            0.84              0.25         42.77               137.77         0.824          pass              0.464             78.3                           0.488                9.22              1.004                  ok           False                  False
  NVDA           78.57               14            3.42              3.74        154.82               128.46         0.790          pass              0.163             19.2                           0.249               -2.82              0.363                  ok           False                  False
   ADI           76.92               13            2.51              6.49        366.41               106.65         0.772          pass              0.106              2.9                           0.234               -6.19             -0.730                  ok           False                  False
  MPWR           63.16               19            3.04             30.31       1412.78               126.99         0.739          pass              0.256             40.9                           0.330                4.94              0.652                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                              detail
2026-12-02T10:15:05.402305-05:00 early_entry_1015 early_entry_shadow                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T10:10:04.309925-05:00 early_entry_1010 early_entry_shadow                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T10:05:05.425570-05:00 early_entry_1005 early_entry_shadow                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T10:00:04.306135-05:00 early_entry_1000 early_entry_shadow                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T09:55:06.384124-05:00      manage_1000               exit {"asset_type": "option", "contract_symbol": "PANW270115C00400000", "fill_price": 27.4725, "pnl": -4884.0, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "PANW"}
2026-12-02T00:00:02.220932-05:00     data_refresh       data_refresh                                                                                                                                                           {'saved': 91, 'empty': 2}
2026-12-01T15:10:06.166605-05:00       entry_1500       slot_skipped                                                                                                                                                     {"reason": "already_processed"}
2026-12-01T15:05:05.584966-05:00       entry_1500       slot_skipped                                                                                                                                                     {"reason": "already_processed"}
2026-12-01T15:00:05.127825-05:00       entry_1500       slot_skipped                                                                                                                                                     {"reason": "already_processed"}
2026-12-01T14:55:06.108772-05:00       entry_1500       slot_skipped                                                                                                                                                     {"reason": "already_processed"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261202101505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261202101505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261202101505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261202101505)

</details>
