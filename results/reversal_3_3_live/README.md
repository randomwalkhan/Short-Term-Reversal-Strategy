# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-11 11:10:05 EST`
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

## Today's Closed Trades (2026-12-11)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score   timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
  NVDA           70.00               40            0.03              0.03        125.56               125.96         0.787            pass              0.574             98.6                           0.686              -16.45             -2.375 downtrend_blocked_slope_and_streak           False                  False
  COST          100.00                1            0.83              6.22       1063.65                16.15         0.634            pass              0.575             37.3                           0.477               -3.68             -0.211           downtrend_blocked_streak           False                  False
  SNPS           82.86               35            0.45              1.38        441.78                64.24         0.575            pass              0.552             83.8                           0.748                4.84              0.381                                 ok           False                  False
   EXC           94.44               18            0.05              0.01         44.43                14.05         0.565            pass              0.767             90.7                           0.452               -3.93             -0.292 downtrend_blocked_slope_and_streak           False                  False
  INTU           80.00               40            0.32              0.62        279.04                59.37         0.543            pass              0.504             83.2                           0.586                2.38              0.374                                 ok           False                  False
 GOOGL           75.00               16            1.93              3.68        270.40                47.13         0.537            pass              0.235             47.0                           0.675               -2.92             -0.646 downtrend_blocked_slope_and_streak           False                  False
  GOOG           71.43               14            2.03              3.82        266.70                44.72         0.532            pass              0.203             41.1                           0.658               -3.43             -0.693 downtrend_blocked_slope_and_streak           False                  False
   TRI           90.91               33            0.48              0.36        106.24                41.28         0.522            pass              0.652             51.9                           0.471               -5.23             -0.090                                 ok           False                  False
   AEP           96.15               26            0.29              0.26        123.96                19.41         0.505            pass              0.727             56.5                           0.352               -3.11             -0.307            downtrend_blocked_slope           False                  False
  MSTR           59.09               22            4.27              1.92         63.51               106.66         0.499 below_threshold              0.215             28.4                           0.314              -24.55             -3.152            downtrend_blocked_slope           False                  False
   XEL           88.89               18            0.90              0.49         77.69                13.93         0.495 below_threshold              0.431             30.3                           0.266               -5.24             -0.506 downtrend_blocked_slope_and_streak           False                  False
  PAYX           78.57               28            0.38              0.30        112.55                25.26         0.494 below_threshold              0.339             56.6                           0.560               -4.98             -0.288 downtrend_blocked_slope_and_streak           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-11T11:10:05.931652-05:00 early_entry_1110 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:05:05.122418-05:00 early_entry_1105 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:00:04.339897-05:00 early_entry_1100 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:55:04.283698-05:00 early_entry_1055 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:50:06.291439-05:00 early_entry_1050 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:45:05.777673-05:00 early_entry_1045 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:40:06.223523-05:00 early_entry_1040 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:35:05.702279-05:00 early_entry_1035 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:30:05.264700-05:00 early_entry_1030 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:25:04.276112-05:00 early_entry_1025 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261211111005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261211111005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261211111005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261211111005)

</details>
