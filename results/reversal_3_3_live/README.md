# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-11 11:35:05 EST`
Last processed slot: `manage_1130`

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
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score   timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
  COST          100.00                4            0.41              3.02       1065.02                16.15         0.640            pass              0.673             69.5                           0.771               -3.26             -0.192           downtrend_blocked_streak           False                  False
   EXC           93.75               16            0.23              0.07         44.41                14.05         0.566            pass              0.624             53.5                           0.321               -4.10             -0.300 downtrend_blocked_slope_and_streak           False                  False
   AEP           95.45               22            0.36              0.31        123.94                19.41         0.525            pass              0.672             46.4                           0.359               -3.17             -0.310            downtrend_blocked_slope           False                  False
   TRI           90.91               33            0.47              0.35        106.24                41.28         0.522            pass              0.655             52.8                           0.416               -5.22             -0.090                                 ok           False                  False
 GOOGL           74.07               27            0.98              1.87        271.18                47.13         0.521            pass              0.385             73.1                           0.808               -1.98             -0.602 downtrend_blocked_slope_and_streak           False                  False
  GOOG           70.83               24            1.12              2.10        267.44                44.72         0.521            pass              0.348             67.6                           0.787               -2.53             -0.651 downtrend_blocked_slope_and_streak           False                  False
  MSTR           59.09               22            3.94              1.77         63.57               106.66         0.519            pass              0.234             34.0                           0.486              -24.29             -3.136            downtrend_blocked_slope           False                  False
  PAYX           80.00               25            0.59              0.47        112.48                25.26         0.503            pass              0.249             32.8                           0.310               -5.18             -0.298 downtrend_blocked_slope_and_streak           False                  False
   XEL           88.24               17            1.05              0.57         77.66                13.93         0.492 below_threshold              0.372             18.9                           0.242               -5.38             -0.513 downtrend_blocked_slope_and_streak           False                  False
   CEG           90.00               40            0.45              0.73        232.85                54.44         0.486 below_threshold              0.769             84.6                           0.920               -2.52             -0.564            downtrend_blocked_slope           False                  False
  CTSH           77.78               18            1.87              0.82         62.32                36.89         0.485 below_threshold              0.163             20.4                           0.271               -3.03             -0.143                                 ok           False                  False
   BKR           87.50               32            0.56              0.18         46.64                33.40         0.475 below_threshold              0.649             84.8                           0.868               -2.13             -0.303            downtrend_blocked_slope           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-11T11:35:05.187365-05:00 early_entry_1135 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:30:05.104695-05:00 early_entry_1130 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:25:04.293252-05:00 early_entry_1125 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:20:06.193276-05:00 early_entry_1120 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:15:06.182430-05:00 early_entry_1115 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:10:05.931652-05:00 early_entry_1110 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:05:05.122418-05:00 early_entry_1105 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:00:04.339897-05:00 early_entry_1100 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:55:04.283698-05:00 early_entry_1055 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:50:06.291439-05:00 early_entry_1050 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261211113505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261211113505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261211113505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261211113505)

</details>
