# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-18 13:35:06 EST`
Last processed slot: `manage_1330`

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

- Cash: `$73,151.15`
- Equity: `$73,151.15`
- Realized PnL: `$63,151.15`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-18)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score   timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
  SOXL           65.79               38            0.02              0.01         45.10               286.31         0.973            pass              0.583             99.8                           0.966               18.04              1.792                                 ok           False                  False
  MPWR           76.19               42            0.01              0.08       1539.94               117.65         0.755            pass              0.575             99.8                           0.884               14.94              1.290                                 ok           False                  False
  AMAT           68.42               38            0.43              0.98        326.15                98.03         0.686            pass              0.529             91.1                           0.874                1.11             -0.096                                 ok           False                  False
  MRVL           76.92               39            0.97              1.20        176.17               110.35         0.685            pass              0.490             76.2                           0.756               15.18              1.497                                 ok           False                  False
  LRCX           74.29               35            1.45              2.02        198.78                99.21         0.656            pass              0.449             72.2                           0.801                0.13             -0.104                                 ok           False                  False
  MSTR           71.43               42            0.89              0.36         58.64               112.33         0.651            pass              0.525             86.7                           0.830               -9.50             -1.783 downtrend_blocked_slope_and_streak           False                  False
  INTC           65.12               43            0.41              0.17         58.52               100.12         0.642            pass              0.538             91.3                           0.853               -0.28             -0.143                                 ok           False                  False
   STX           67.74               31            2.90             12.80        625.30               113.39         0.635            pass              0.364             53.5                           0.774               12.77              1.536                                 ok           False                  False
   WDC           78.26               23            4.35             11.57        375.07               107.88         0.585            pass              0.263             39.4                           0.712               15.16              1.976                                 ok           False                  False
  DRAM           60.00               20            5.25              1.63         43.70               117.38         0.555            pass              0.243             40.4                           0.752               -0.38              0.342                                 ok           False                  False
    MU           66.67               18            5.69             34.22        845.14               125.49         0.543            pass              0.254             48.8                           0.843               11.53              1.917                                 ok           False                  False
  VRTX           92.86               42            0.25              0.94        527.95                42.49         0.498 below_threshold              0.843             83.4                           0.522               -3.72             -0.475            downtrend_blocked_slope           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-18T12:00:05.578057-05:00 early_entry_1200 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:55:04.573546-05:00 early_entry_1155 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:50:05.529625-05:00 early_entry_1150 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:45:04.428203-05:00 early_entry_1145 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:40:06.414518-05:00 early_entry_1140 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:35:05.935560-05:00 early_entry_1135 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:30:05.550866-05:00 early_entry_1130 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:25:05.609678-05:00 early_entry_1125 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:20:06.836337-05:00 early_entry_1120 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:15:06.018691-05:00 early_entry_1115 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261218133506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261218133506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261218133506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261218133506)

</details>
