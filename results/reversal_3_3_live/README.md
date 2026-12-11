# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-11 10:40:06 EST`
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
  NVDA           68.42               38            0.21              0.19        125.49               125.96         0.787            pass              0.537             90.4                           0.695              -16.60             -2.384 downtrend_blocked_slope_and_streak           False                  False
    ZS           84.09               44            0.29              0.54        262.10                97.90         0.645            pass              0.637             87.9                           0.731                9.22              0.659                                 ok           False                  False
  COST          100.00                1            1.03              7.69       1063.03                16.15         0.625            pass              0.511             16.3                           0.146               -3.87             -0.220           downtrend_blocked_streak           False                  False
  SNPS           82.86               35            0.46              1.43        441.76                64.24         0.574            pass              0.550             83.3                           0.867                4.82              0.380                                 ok           False                  False
  CSCO           78.38               37            0.12              0.09        116.04                57.42         0.563            pass              0.513             92.2                           0.724               19.48              2.157                                 ok           False                  False
  INTU           80.49               41            0.11              0.21        279.22                59.37         0.550            pass              0.551             94.3                           0.709                2.60              0.384                                 ok           False                  False
 GOOGL           66.67               12            2.36              4.49        270.06                47.13         0.525            pass              0.172             35.3                           0.537               -3.34             -0.665 downtrend_blocked_slope_and_streak           False                  False
  MSTR           59.09               22            4.01              1.81         63.56               106.66         0.515            pass              0.230             32.8                           0.634              -24.34             -3.140            downtrend_blocked_slope           False                  False
  GOOG           63.64               11            2.47              4.65        266.35                44.72         0.514            pass              0.143             28.3                           0.497               -3.87             -0.713 downtrend_blocked_slope_and_streak           False                  False
   TRI           91.67               36            0.35              0.26        106.28                41.28         0.511            pass              0.731             65.1                           0.521               -5.10             -0.084                                 ok           False                  False
  PAYX           80.77               26            0.48              0.38        112.52                25.26         0.505            pass              0.314             45.5                           0.338               -5.07             -0.293 downtrend_blocked_slope_and_streak           False                  False
   AEP           96.55               29            0.10              0.08        124.03                19.41         0.498 below_threshold              0.834             85.7                           0.603               -2.91             -0.298            downtrend_blocked_slope           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-11T10:40:06.223523-05:00 early_entry_1040 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:35:05.702279-05:00 early_entry_1035 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:30:05.264700-05:00 early_entry_1030 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:25:04.276112-05:00 early_entry_1025 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:20:04.323022-05:00 early_entry_1020 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:15:05.260479-05:00 early_entry_1015 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:10:04.248497-05:00 early_entry_1010 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:05:05.255663-05:00 early_entry_1005 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T10:00:04.276146-05:00 early_entry_1000 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T09:20:05.228888-05:00     data_refresh       data_refresh                                             {'saved': 91, 'empty': 2}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261211104006)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261211104006)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261211104006)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261211104006)

</details>
