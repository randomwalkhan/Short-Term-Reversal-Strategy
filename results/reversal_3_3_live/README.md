# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-15 10:40:05 EST`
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

- Cash: `$76,995.35`
- Equity: `$76,995.35`
- Realized PnL: `$66,995.35`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-15)

```text
ticker asset_type execution_mode         instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct           exit_reason
   KHC     option         option KHC270115C00025000    658          2026-12-14         2026-12-15        0.615      0.5535 -4046.7       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
  AMGN          100.00               13            1.23              4.09        473.08                31.64         0.609          pass              0.517             11.9                           0.234                0.51             -0.115                                 ok            True                  False
  CTAS           91.67               24            0.56              0.87        220.19                19.02         0.511          pass              0.603             49.1                           0.511               -2.15             -0.093                                 ok            True                  False
  NVDA           56.52               23            2.38              2.06        122.74               126.11         0.754          pass              0.234             23.8                           0.250              -22.85             -2.546 downtrend_blocked_slope_and_streak           False                  False
   ADI           94.87               39            0.33              0.76        326.50                97.87         0.735          pass              0.824             53.5                           0.347              -11.49             -1.110            downtrend_blocked_slope           False                  False
  DRAM           65.71               35            0.76              0.21         39.30               114.99         0.731          pass              0.340             33.3                           0.300               -8.84             -0.982            downtrend_blocked_slope           False                  False
  INSM           86.36               44            0.05              0.06        170.44                81.91         0.726          pass              0.583             47.1                           0.366               -0.30             -0.025                                 ok           False                  False
  KLAC           72.97               37            0.23              0.22        135.21                92.00         0.659          pass              0.465             72.9                           0.432              -11.57             -1.184            downtrend_blocked_slope           False                  False
  COST          100.00                1            0.99              7.19       1033.48                16.82         0.635          pass              0.501             12.4                           0.188               -4.71             -0.599 downtrend_blocked_slope_and_streak           False                  False
  LRCX           71.79               39            0.28              0.34        174.34                91.98         0.632          pass              0.505             82.7                           0.624              -15.86             -1.840            downtrend_blocked_slope           False                  False
  DXCM           84.85               33            0.99              0.54         77.31                72.30         0.631          pass              0.486             46.9                           0.610               -9.49             -0.462            downtrend_blocked_slope           False                  False
  INTC           65.12               43            0.13              0.05         51.84                96.63         0.628          pass              0.485             74.0                           0.430              -17.19             -1.948            downtrend_blocked_slope           False                  False
   KHC          100.00                2            1.74              0.30         24.27                32.50         0.620          pass              0.536             24.8                           0.388               -1.82             -0.323            downtrend_blocked_slope           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                           detail
2026-12-15T10:40:05.643886-05:00 early_entry_1040 early_entry_shadow                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T10:35:05.516249-05:00 early_entry_1035 early_entry_shadow                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T10:30:04.615789-05:00 early_entry_1030 early_entry_shadow                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T10:25:04.488148-05:00 early_entry_1025 early_entry_shadow                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T10:20:05.575328-05:00 early_entry_1020 early_entry_shadow                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T10:15:06.163488-05:00 early_entry_1015 early_entry_shadow                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T10:10:05.614392-05:00 early_entry_1010 early_entry_shadow                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T10:05:05.488190-05:00 early_entry_1005 early_entry_shadow                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T10:00:05.702239-05:00 early_entry_1000 early_entry_shadow                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T10:00:05.702239-05:00      manage_1000               exit {"asset_type": "option", "contract_symbol": "KHC270115C00025000", "fill_price": 0.5535, "pnl": -4046.7, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "KHC"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261215104005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261215104005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261215104005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261215104005)

</details>
