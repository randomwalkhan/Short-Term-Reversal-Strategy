# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-11 10:35:05 EST`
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
   TRI           90.32               31            0.53              0.39        106.22                41.28         0.531            pass              0.610             47.2                           0.416               -5.27             -0.092                                 ok            True                  False
    ZS           84.44               45            0.15              0.27        262.21                97.90         0.647            pass              0.665             93.8                           0.822                9.37              0.666                                 ok           False                  False
  COST          100.00                1            1.22              9.13       1062.41                16.15         0.614            pass              0.463              0.5                           0.102               -4.06             -0.229           downtrend_blocked_streak           False                  False
  SNPS           83.33               36            0.37              1.14        441.88                64.24         0.574            pass              0.579             86.6                           0.877                4.92              0.385                                 ok           False                  False
  CSCO           75.76               33            0.34              0.27        115.96                57.42         0.571            pass              0.442             77.3                           0.637               19.22              2.147                                 ok           False                  False
  INTU           80.00               40            0.32              0.62        279.04                59.37         0.543            pass              0.504             83.2                           0.614                2.38              0.374                                 ok           False                  False
  MSTR           60.87               23            3.56              1.60         63.64               106.66         0.538            pass              0.262             40.4                           0.769              -23.99             -3.118            downtrend_blocked_slope           False                  False
 GOOGL           69.23               13            2.22              4.23        270.17                47.13         0.530            pass              0.190             39.1                           0.658               -3.21             -0.659 downtrend_blocked_slope_and_streak           False                  False
  GOOG           66.67               12            2.37              4.45        266.43                44.72         0.519            pass              0.159             31.4                           0.598               -3.76             -0.708 downtrend_blocked_slope_and_streak           False                  False
  PAYX           78.26               23            0.67              0.52        112.46                25.26         0.509            pass              0.210             24.2                           0.213               -5.25             -0.301 downtrend_blocked_slope_and_streak           False                  False
   AEP           96.67               30            0.06              0.05        124.05                19.41         0.495 below_threshold              0.858             91.7                           0.620               -2.87             -0.296            downtrend_blocked_slope           False                  False
  CTSH           81.25               16            2.19              0.96         62.26                36.89         0.485 below_threshold              0.142              6.8                           0.142               -3.34             -0.157                                 ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-11T10:35:05.702279-05:00 early_entry_1035 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:30:05.264700-05:00 early_entry_1030 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:25:04.276112-05:00 early_entry_1025 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:20:04.323022-05:00 early_entry_1020 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:15:05.260479-05:00 early_entry_1015 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:10:04.248497-05:00 early_entry_1010 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:05:05.255663-05:00 early_entry_1005 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:00:04.276146-05:00 early_entry_1000 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T09:20:05.228888-05:00     data_refresh       data_refresh                                             {'saved': 91, 'empty': 2}
2026-12-10T11:25:02.537870-05:00 early_entry_1125 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261211103505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261211103505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261211103505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261211103505)

</details>
