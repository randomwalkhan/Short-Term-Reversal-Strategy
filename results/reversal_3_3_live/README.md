# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-11 14:25:05 EST`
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
  CRWD           84.21               38            1.32              2.16        233.64                87.90         0.574          pass              0.462             35.3                           0.189                6.58              0.471                                 ok            True                  False
  SNPS           82.35               34            0.69              2.15        441.45                64.24         0.566          pass              0.504             74.9                           0.410                4.58              0.370                                 ok            True                  False
   TRI           95.00               20            1.32              0.98        105.97                41.28         0.557          pass              0.573             16.9                           0.275               -6.02             -0.129                                 ok            True                  False
  ALNY           86.05               43            0.58              0.70        173.22                55.85         0.504          pass              0.412              0.0                           0.150                6.04              0.887                                 ok            True                  False
  INSM           86.67               45            0.01              0.01        170.40                82.77         0.716          pass              0.524             25.0                           0.155               -0.03             -0.013                                 ok           False                  False
    ZS           75.86               29            1.67              3.07        261.01                97.90         0.643          pass              0.283             30.7                           0.176                7.70              0.596                                 ok           False                  False
  COST          100.00                4            0.38              2.87       1065.09                16.15         0.641          pass              0.677             71.1                           0.579               -3.24             -0.191           downtrend_blocked_streak           False                  False
   KHC           95.00               20            0.18              0.03         24.99                33.06         0.590          pass              0.601             25.0                           0.161               -4.29             -0.133                                 ok           False                  False
   EXC           83.33                6            0.91              0.28         44.32                14.05         0.571          pass              0.160              4.7                           0.256               -4.76             -0.332 downtrend_blocked_slope_and_streak           False                  False
   AEP           91.67               12            0.89              0.78        123.74                19.41         0.550          pass              0.387              2.6                           0.149               -3.69             -0.334            downtrend_blocked_slope           False                  False
  INTU           80.00               40            0.25              0.48        279.10                59.37         0.547          pass              0.516             87.0                           0.459                2.46              0.377                                 ok           False                  False
 GOOGL           75.00               16            1.78              3.39        270.53                47.13         0.545          pass              0.248             51.1                           0.324               -2.77             -0.639 downtrend_blocked_slope_and_streak           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-11T12:00:05.129133-05:00 early_entry_1200 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:55:05.324073-05:00 early_entry_1155 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:50:05.225432-05:00 early_entry_1150 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:45:04.375186-05:00 early_entry_1145 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:40:06.202352-05:00 early_entry_1140 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:35:05.187365-05:00 early_entry_1135 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:30:05.104695-05:00 early_entry_1130 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:25:04.293252-05:00 early_entry_1125 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:20:06.193276-05:00 early_entry_1120 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:15:06.182430-05:00 early_entry_1115 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261211142505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261211142505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261211142505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261211142505)

</details>
