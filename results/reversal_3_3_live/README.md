# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-10 15:50:30 EST`
Last processed slot: `manage_1600`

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
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
  NXPI           92.31               13            2.77              5.08        259.88                71.48         0.607          pass              0.554             48.3                           0.646                5.30              0.281                                 ok            True                  False
  PANW           82.35               17            3.68             11.73        450.84                77.17         0.550          pass              0.194              9.7                           0.316               23.30              2.538                                 ok            True                  False
   MAR          100.00               18            0.93              2.77        425.14                18.86         0.532          pass              0.657             50.2                           0.629                1.59              0.172                                 ok            True                  False
  REGN           95.24               21            1.25              9.24       1048.05                30.72         0.522          pass              0.589             21.1                           0.433                5.80              0.836                                 ok            True                  False
  NVDA           80.00               10            4.64              4.32        130.97               125.97         0.732          pass              0.124             16.8                           0.440              -15.03             -2.029 downtrend_blocked_slope_and_streak           False                  False
   ADI           87.50                8            4.09              9.90        341.27                96.77         0.694          pass              0.303             11.3                           0.367               -0.21             -0.247                                 ok           False                  False
  SOXL           66.67               15           11.62              2.93         34.79               270.72         0.675          pass              0.142             13.6                           0.386               -0.50             -1.261                                 ok           False                  False
    MU           66.67               27            2.55             13.21        733.42               128.11         0.664          pass              0.249             23.2                           0.198               19.79              1.074                                 ok           False                  False
  DXCM           69.23               13            2.16              1.18         77.35                72.32         0.663          pass              0.132             15.3                           0.200              -10.21             -1.306            downtrend_blocked_slope           False                  False
  MPWR           61.11               18            3.84             36.51       1342.15               110.50         0.633          pass              0.198             27.1                           0.410                9.29              0.448                                 ok           False                  False
   TXN           85.71                7            4.22              8.41        280.92                77.22         0.612          pass              0.269             18.5                           0.489                0.86             -0.148                                 ok           False                  False
  COST          100.00                1            1.37             10.36       1076.81                16.64         0.609          pass              0.531             23.2                           0.315               -1.87             -0.081           downtrend_blocked_streak           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            detail
2026-12-10T11:25:02.537870-05:00 early_entry_1125 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-10T10:55:01.586877-05:00 early_entry_1055 early_entry_shadow {"contract_symbol": "CEG270115C00240000", "current_drop_pct": 0.92, "early_entry_score": 0.766, "early_reclaim_pct": 72.3, "entry_ask": 14.6, "entry_bid": 14.0, "entry_mode": "early", "entry_option_price": 14.3, "hypothetical_budget": 42605.4, "hypothetical_contracts": 29, "matched_signals": 37, "option_liquidity_status": "ok", "option_open_interest": 632.0, "option_spread_pct": 4.2, "option_volume": 57.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.839, "shadow_only": true, "success_rate": 91.89, "ticker": "CEG", "timing_score": 0.521, "top_candidates": [{"current_drop_pct": 0.92, "early_entry_score": 0.766, "early_reclaim_pct": 72.3, "matched_signals": 37, "recovery_stability_score": 0.839, "success_rate": 91.89, "ticker": "CEG", "timing_score": 0.521, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-10T10:55:01.586877-05:00      manage_1100               exit                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"asset_type": "option", "contract_symbol": "NXPI270115C00250000", "fill_price": 17.685, "pnl": -4716.0, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "NXPI"}
2026-12-10T10:55:01.586877-05:00      manage_1100               exit                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"asset_type": "option", "contract_symbol": "AMGN270115C00490000", "fill_price": 13.725, "pnl": -4727.5, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "AMGN"}
2026-12-10T00:00:05.769183-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         {'saved': 91, 'empty': 2}
2026-12-09T11:40:01.733034-05:00 early_entry_1140 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-09T11:00:53.730668-05:00 early_entry_1100 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-09T00:00:05.940724-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         {'saved': 91, 'empty': 2}
2026-12-08T15:10:04.471114-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   {"reason": "already_processed"}
2026-12-08T15:05:05.758425-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   {"reason": "already_processed"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261210155030)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261210155030)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261210155030)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261210155030)

</details>
