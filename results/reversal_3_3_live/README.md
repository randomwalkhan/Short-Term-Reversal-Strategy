# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-18 10:15:05 EST`
Last processed slot: `early_entry_1015`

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
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
   ADI           90.48               21            1.79              4.54        360.92               102.70         0.773          pass              0.483             17.6                           0.189                2.12              0.224                  ok            True                  False
   TXN           89.29               28            1.18              2.40        289.85                85.43         0.700          pass              0.583             48.3                           0.479                1.86              0.071                  ok            True                  False
  NXPI           88.89               27            1.37              2.62        271.64                79.09         0.672          pass              0.491             24.6                           0.288                0.55              0.036                  ok            True                  False
  QCOM           80.00               25            1.90              2.24        167.05                76.04         0.624          pass              0.206             14.4                           0.237                1.75              0.160                  ok            True                  False
  SOXL           68.18               22            9.45              2.98         43.82               286.31         0.849          pass              0.194              9.8                           0.196                6.90              1.342                  ok           False                  False
  NVDA           64.29               28            1.75              1.69        137.05               134.01         0.798          pass              0.278             26.1                           0.199               -2.49             -0.280                  ok           False                  False
  MPWR           61.90               21            3.48             37.47       1523.91               117.65         0.684          pass              0.147              1.9                           0.128               10.95              1.130                  ok           False                  False
  MCHP           73.91               23            1.98              0.88         63.22                86.75         0.667          pass              0.226             24.1                           0.292               -0.26              0.062                  ok           False                  False
  AVGO           65.38               26            1.29              3.52        387.54                78.61         0.636          pass              0.278             35.8                           0.261               21.07              2.340                  ok           False                  False
  KLAC           67.86               28            2.67              2.83        150.09                96.62         0.627          pass              0.233             16.8                           0.210                1.11              0.201                  ok           False                  False
  MRVL           72.41               29            3.29              4.06        174.94               110.35         0.617          pass              0.217              9.6                           0.197               12.49              1.389                  ok           False                  False
  AMAT           66.67               18            3.96              9.06        322.69                98.03         0.606          pass              0.167             17.7                           0.245               -2.48             -0.260                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-18T10:15:05.758311-05:00 early_entry_1015 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T10:10:05.624143-05:00 early_entry_1010 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T10:05:06.365287-05:00 early_entry_1005 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T10:00:05.751629-05:00 early_entry_1000 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T09:20:06.696773-05:00     data_refresh       data_refresh                                             {'saved': 91, 'empty': 2}
2026-12-17T15:10:06.298420-05:00       entry_1500       slot_skipped                                       {"reason": "already_processed"}
2026-12-17T15:05:05.204367-05:00       entry_1500       slot_skipped                                       {"reason": "already_processed"}
2026-12-17T15:00:06.268677-05:00       entry_1500       slot_skipped                                       {"reason": "already_processed"}
2026-12-17T14:55:02.424550-05:00       entry_1500       slot_skipped                                       {"reason": "already_processed"}
2026-12-17T14:50:05.435654-05:00       entry_1500      entry_skipped                {"reason": "no_trade_after_option_and_timing_filters"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261218101505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261218101505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261218101505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261218101505)

</details>
