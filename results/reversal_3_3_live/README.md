# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-07 14:35:06 EST`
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
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score   timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
   TXN           80.00               10            3.05              6.03        279.61                79.57         0.660            pass              0.107             13.6                           0.215                3.73              0.547                  ok            True                  False
  AMGN          100.00               10            1.23              4.18        483.56                30.47         0.611            pass              0.564             34.4                           0.399               10.04              0.774                  ok            True                  False
  CDNS           80.00               25            1.51              3.08        291.30                55.19         0.550            pass              0.268             37.7                           0.231                2.36              0.150                  ok            True                  False
  NXPI           83.33               12            3.48              6.54        265.80                70.15         0.544            pass              0.204             15.8                           0.213               10.25              1.318                  ok            True                  False
   CSX          100.00               18            1.00              0.37         52.20                25.33         0.542            pass              0.510              0.9                           0.125                5.86              0.661                  ok            True                  False
   KDP           86.21               29            0.71              0.17         35.09                38.34         0.531            pass              0.473             42.6                           0.467                0.20             -0.135                  ok            True                  False
   HON           90.91               22            1.04              1.69        232.01                30.83         0.527            pass              0.495             23.7                           0.174                8.31              0.792                  ok            True                  False
  PANW           86.36               22            3.15             10.30        462.20                75.37         0.517            pass              0.393             30.4                           0.348               31.63              3.298                  ok            True                  False
  VRTX           91.67               36            0.66              2.52        546.26                39.47         0.510            pass              0.706             56.8                           0.523                5.58              0.045                  ok            True                  False
  CTAS           94.12               17            0.99              1.54        221.72                17.98         0.509            pass              0.529             18.2                           0.232                0.08             -0.158                  ok            True                  False
  PCAR           85.00               20            1.60              1.27        113.14                31.86         0.500 below_threshold              0.315             21.6                           0.431                9.46              0.907                  ok            True                  False
   XEL           84.62               13            1.30              0.74         81.44                12.27         0.500 below_threshold              0.212              6.2                           0.222                1.77              0.205                  ok            True                  False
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

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261207143506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261207143506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261207143506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261207143506)

</details>
