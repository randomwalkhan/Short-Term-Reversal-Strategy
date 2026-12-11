# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-11 09:40:05 EST`
Last processed slot: `manage_0930`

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

## Today's Closed Trades (2026-12-11)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
  CRWD           84.21               38            0.99              1.63        233.87                87.90         0.592          pass              0.512             51.2                           0.443                6.92              0.486                                 ok            True                  False
  NVDA           67.57               37            0.43              0.38        125.41               125.96         0.781          pass              0.500             80.5                           0.458              -16.79             -2.394 downtrend_blocked_slope_and_streak           False                  False
  DRAM           63.89               36            0.09              0.02         39.58               115.09         0.744          pass              0.539             96.9                           0.558                5.28             -0.139                                 ok           False                  False
  MRVL           79.49               39            0.68              0.69        144.88               106.96         0.676          pass              0.492             76.9                           0.533                2.60             -0.047                                 ok           False                  False
  COST          100.00                4            0.29              2.20       1065.38                16.15         0.646          pass              0.693             76.0                           0.495               -3.15             -0.187           downtrend_blocked_streak           False                  False
    ZS           79.41               34            1.29              2.37        261.31                97.90         0.643          pass              0.364             46.5                           0.315                8.12              0.613                                 ok           False                  False
  INTC           66.67               42            0.08              0.03         53.27                94.84         0.638          pass              0.554             96.6                           0.508               -7.25             -1.227            downtrend_blocked_slope           False                  False
   STX           72.97               37            1.37              4.84        502.49               102.59         0.628          pass              0.296             17.7                           0.278               -2.36             -1.112            downtrend_blocked_slope           False                  False
   WDC           75.76               33            1.59              3.29        295.33               100.56         0.624          pass              0.350             44.7                           0.246                0.03             -0.706                                 ok           False                  False
  UPRO           78.95               38            0.02              0.01        109.46                80.97         0.617          pass              0.546             99.3                           0.616              -10.70             -1.333            downtrend_blocked_slope           False                  False
  MSTR           60.87               23            3.33              1.50         63.69               106.66         0.571          pass              0.183             13.0                           0.292              -23.81             -3.107            downtrend_blocked_slope           False                  False
  SNPS           78.57               28            1.42              4.40        440.49                64.24         0.564          pass              0.246             23.3                           0.162                3.81              0.336                                 ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            detail
2026-12-11T09:20:05.228888-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         {'saved': 91, 'empty': 2}
2026-12-10T11:25:02.537870-05:00 early_entry_1125 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-10T10:55:01.586877-05:00 early_entry_1055 early_entry_shadow {"contract_symbol": "CEG270115C00240000", "current_drop_pct": 0.92, "early_entry_score": 0.766, "early_reclaim_pct": 72.3, "entry_ask": 14.6, "entry_bid": 14.0, "entry_mode": "early", "entry_option_price": 14.3, "hypothetical_budget": 42605.4, "hypothetical_contracts": 29, "matched_signals": 37, "option_liquidity_status": "ok", "option_open_interest": 632.0, "option_spread_pct": 4.2, "option_volume": 57.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.839, "shadow_only": true, "success_rate": 91.89, "ticker": "CEG", "timing_score": 0.521, "top_candidates": [{"current_drop_pct": 0.92, "early_entry_score": 0.766, "early_reclaim_pct": 72.3, "matched_signals": 37, "recovery_stability_score": 0.839, "success_rate": 91.89, "ticker": "CEG", "timing_score": 0.521, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-10T10:55:01.586877-05:00      manage_1100               exit                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"asset_type": "option", "contract_symbol": "NXPI270115C00250000", "fill_price": 17.685, "pnl": -4716.0, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "NXPI"}
2026-12-10T10:55:01.586877-05:00      manage_1100               exit                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"asset_type": "option", "contract_symbol": "AMGN270115C00490000", "fill_price": 13.725, "pnl": -4727.5, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "AMGN"}
2026-12-10T00:00:05.769183-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         {'saved': 91, 'empty': 2}
2026-12-09T11:40:01.733034-05:00 early_entry_1140 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-09T11:00:53.730668-05:00 early_entry_1100 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-09T00:00:05.940724-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         {'saved': 91, 'empty': 2}
2026-12-08T15:10:04.471114-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   {"reason": "already_processed"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261211094005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261211094005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261211094005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261211094005)

</details>
