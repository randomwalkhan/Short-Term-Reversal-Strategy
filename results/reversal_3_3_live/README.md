# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-07 13:00:06 EST`
Last processed slot: `manage_1300`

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
  AMGN          100.00               12            1.11              3.78        483.73                30.47         0.606          pass              0.596             40.7                           0.413               10.17              0.779                  ok            True                  False
  FAST           90.00               10            1.36              0.52         54.11                25.77         0.575          pass              0.380             18.7                           0.395                5.89              0.497                  ok            True                  False
  TTWO           91.43               35            0.66              1.08        231.92                60.20         0.569          pass              0.670             47.4                           0.276                9.92              1.057                  ok            True                  False
   AEP           90.00               10            0.95              0.86        129.31                15.70         0.565          pass              0.408             28.3                           0.429                2.64              0.293                  ok            True                  False
  VRTX           92.86               28            1.11              4.27        545.51                39.47         0.535          pass              0.597             26.9                           0.223                5.09              0.024                  ok            True                  False
  CDNS           83.87               31            1.24              2.54        291.53                55.19         0.532          pass              0.442             48.6                           0.428                2.63              0.163                  ok            True                  False
  NXPI           83.33               12            3.75              7.05        265.58                70.15         0.528          pass              0.183              9.2                           0.145                9.94              1.305                  ok            True                  False
   CSX           95.45               22            0.74              0.27         52.24                25.33         0.527          pass              0.601             22.8                           0.236                6.13              0.673                  ok            True                  False
  PCAR           84.62               13            1.96              1.56        113.02                31.86         0.524          pass              0.207              3.9                           0.175                9.06              0.890                  ok            True                  False
   HON           90.91               22            1.13              1.84        231.95                30.83         0.522          pass              0.475             17.2                           0.176                8.22              0.788                  ok            True                  False
  PANW           85.00               20            3.38             11.05        461.87                75.37         0.515          pass              0.328             25.4                           0.417               31.31              3.287                  ok            True                  False
   KDP           88.24               34            0.55              0.14         35.10                38.34         0.511          pass              0.596             55.2                           0.619                0.36             -0.128                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-07T12:00:06.030210-05:00 early_entry_1200 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T11:55:03.914709-05:00 early_entry_1155 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T11:50:05.876578-05:00 early_entry_1150 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T11:45:06.129783-05:00 early_entry_1145 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T11:40:07.106718-05:00 early_entry_1140 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T11:35:04.913796-05:00 early_entry_1135 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T11:30:04.697611-05:00 early_entry_1130 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T11:25:06.512879-05:00 early_entry_1125 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T11:20:05.134404-05:00 early_entry_1120 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T11:15:05.850407-05:00 early_entry_1115 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261207130006)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261207130006)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261207130006)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261207130006)

</details>
