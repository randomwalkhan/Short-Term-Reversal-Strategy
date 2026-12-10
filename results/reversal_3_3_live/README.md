# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-10 10:55:01 EST`
Last processed slot: `manage_1100`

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

- Cash: `$85,210.80`
- Equity: `$85,210.80`
- Realized PnL: `$75,210.80`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-10)

```text
ticker asset_type execution_mode          instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct           exit_reason
  AMGN     option         option AMGN270115C00490000     31          2026-12-07         2026-12-10        15.25      13.725 -4727.5       -10.0 stop_loss_hit_at_scan
  NXPI     option         option NXPI270115C00250000     24          2026-12-08         2026-12-10        19.65      17.685 -4716.0       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score   timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
   ADI           90.91               11            3.04              7.36        342.36                96.77         0.734            pass              0.465             31.4                           0.524                0.88             -0.198                  ok            True                  False
  CRWD           82.14               28            1.93              3.33        244.94                85.96         0.603            pass              0.334             32.0                           0.442               15.44              1.551                  ok            True                  False
  PANW           83.33               36            1.13              3.59        454.33                77.17         0.592            pass              0.471             49.9                           0.458               26.56              2.657                  ok            True                  False
  VRTX           85.71               14            1.73              6.56        538.26                39.44         0.579            pass              0.286             16.5                           0.268               -5.75             -0.008                  ok            True                  False
   MAR          100.00               14            1.11              3.33        424.90                18.86         0.547            pass              0.602             40.2                           0.645                1.40              0.163                  ok            True                  False
 CMCSA           90.91               22            1.16              0.22         27.08                37.05         0.540            pass              0.577             50.8                           0.599                4.37              0.475                  ok            True                  False
  IDXX          100.00               12            2.01             10.13        715.13                21.92         0.526            pass              0.473              2.5                           0.207               -0.63              0.044                  ok            True                  False
  CHTR           84.62               39            0.76              0.97        181.65                65.18         0.525            pass              0.535             55.4                           0.577               22.69              2.154                  ok            True                  False
   CEG           91.89               37            0.92              1.56        241.65                54.46         0.521            pass              0.766             72.3                           0.839                2.04              0.039                  ok            True                   True
  CDNS           80.95               21            2.36              5.14        309.67                55.21         0.521            pass              0.185             11.4                           0.290                3.27              0.064                  ok            True                  False
  REGN           96.15               26            0.87              6.39       1049.27                30.72         0.517            pass              0.651             30.7                           0.329                6.21              0.853                  ok            True                  False
  MDLZ          100.00               16            1.34              0.62         66.23                13.31         0.500 below_threshold              0.546             18.7                           0.335               -3.24             -0.226                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            detail
2026-12-10T10:55:01.586877-05:00 early_entry_1055 early_entry_shadow {"contract_symbol": "CEG270115C00240000", "current_drop_pct": 0.92, "early_entry_score": 0.766, "early_reclaim_pct": 72.3, "entry_ask": 14.6, "entry_bid": 14.0, "entry_mode": "early", "entry_option_price": 14.3, "hypothetical_budget": 42605.4, "hypothetical_contracts": 29, "matched_signals": 37, "option_liquidity_status": "ok", "option_open_interest": 632.0, "option_spread_pct": 4.2, "option_volume": 57.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.839, "shadow_only": true, "success_rate": 91.89, "ticker": "CEG", "timing_score": 0.521, "top_candidates": [{"current_drop_pct": 0.92, "early_entry_score": 0.766, "early_reclaim_pct": 72.3, "matched_signals": 37, "recovery_stability_score": 0.839, "success_rate": 91.89, "ticker": "CEG", "timing_score": 0.521, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-10T10:55:01.586877-05:00      manage_1100               exit                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"asset_type": "option", "contract_symbol": "NXPI270115C00250000", "fill_price": 17.685, "pnl": -4716.0, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "NXPI"}
2026-12-10T10:55:01.586877-05:00      manage_1100               exit                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"asset_type": "option", "contract_symbol": "AMGN270115C00490000", "fill_price": 13.725, "pnl": -4727.5, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "AMGN"}
2026-12-10T00:00:05.769183-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         {'saved': 91, 'empty': 2}
2026-12-09T11:40:01.733034-05:00 early_entry_1140 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-09T11:00:53.730668-05:00 early_entry_1100 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-09T00:00:05.940724-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         {'saved': 91, 'empty': 2}
2026-12-08T15:10:04.471114-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   {"reason": "already_processed"}
2026-12-08T15:05:05.758425-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   {"reason": "already_processed"}
2026-12-08T15:00:06.418140-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   {"reason": "already_processed"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261210105501)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261210105501)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261210105501)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261210105501)

</details>
