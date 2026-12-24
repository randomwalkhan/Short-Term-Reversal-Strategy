# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-24 16:00:06 EST`
Last processed slot: `manage_1600`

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

- Cash: `$69,168.90`
- Equity: `$69,168.90`
- Realized PnL: `$59,168.90`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-24)

```text
ticker asset_type execution_mode          instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price    pnl  return_pct           exit_reason
  QCOM     option         option QCOM270219C00150000     16          2026-12-22         2026-12-24         20.4      21.975 2520.0    7.720588 time_exit_at_4pm_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  NXPI           89.66               29            1.17              2.21        268.79                70.32         0.626          pass              0.557             36.6                           0.272                1.72              0.777                  ok            True                  False
   ADI           92.59               27            1.41              3.57        361.09                93.30         0.608          pass              0.544             11.3                           0.085                3.48              0.958                  ok            True                  False
   CEG           84.21               38            0.80              1.57        280.99                53.86         0.551          pass              0.401             15.8                           0.199               15.31              2.257                  ok            True                  False
  SOXL           63.33               30            4.62              1.30         39.49               226.38         0.807          pass              0.240              8.8                           0.260                5.96              2.735                  ok           False                  False
  MPWR           70.59               34            1.27             12.86       1444.11               100.04         0.644          pass              0.355             43.7                           0.318                5.41              1.316                  ok           False                  False
   STX           72.50               40            1.17              4.98        603.98                93.80         0.619          pass              0.299             12.3                           0.156               11.35              2.017                  ok           False                  False
  AVGO           74.07               27            0.89              2.50        398.58                60.92         0.616          pass              0.179              1.4                           0.108               25.43              2.378                  ok           False                  False
  NVDA           65.85               41            0.08              0.07        140.78                70.94         0.604          pass              0.528             89.3                           0.577                5.94              1.173                  ok           False                  False
  DRAM           64.52               31            1.83              0.52         40.66                89.97         0.602          pass              0.210              3.3                           0.178               -4.61              0.172                  ok           False                  False
    MU           68.75               32            1.82              9.81        766.83                98.83         0.597          pass              0.239             11.0                           0.255                2.43              0.812                  ok           False                  False
   TXN           92.68               41            0.03              0.07        293.67                73.33         0.595          pass              0.884             95.3                           0.561                3.19              0.957                  ok           False                  False
   WDC           78.95               38            1.37              3.46        361.13                88.25         0.590          pass              0.279             11.0                           0.220               13.50              2.174                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et        slot              event_type                                                                                                                                                                                                                                                     detail
2026-12-24T15:50:06.744918-05:00 manage_1600                    exit                                                                           {"asset_type": "option", "contract_symbol": "QCOM270219C00150000", "fill_price": 21.975, "pnl": 2520.0, "reason": "time_exit_at_4pm_scan", "return_pct": 7.72, "ticker": "QCOM"}
2026-12-24T15:10:06.987759-05:00  entry_1500            slot_skipped                                                                                                                                                                                                                            {"reason": "already_processed"}
2026-12-24T15:05:04.968556-05:00  entry_1500            slot_skipped                                                                                                                                                                                                                            {"reason": "already_processed"}
2026-12-24T15:00:06.149382-05:00  entry_1500            slot_skipped                                                                                                                                                                                                                            {"reason": "already_processed"}
2026-12-24T14:55:03.944059-05:00  entry_1500            slot_skipped                                                                                                                                                                                                                            {"reason": "already_processed"}
2026-12-24T14:50:05.066915-05:00  entry_1500           entry_skipped                                                                                                                                                                                                     {"reason": "no_trade_after_option_and_timing_filters"}
2026-12-24T14:50:05.066915-05:00  entry_1500 entry_candidate_skipped                  {"early_entry_score": 0.454, "option_liquidity_status": "low_volume", "option_open_interest": 467.0, "option_spread_pct": 6.86, "option_volume": 13.0, "reason": "no_trade_low_option_liquidity", "ticker": "CEG", "timing_score": 0.552}
2026-12-24T14:50:05.066915-05:00  entry_1500 entry_candidate_skipped  {"early_entry_score": 0.544, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 1.0, "option_spread_pct": 11.27, "option_volume": 9.0, "reason": "no_trade_low_option_liquidity", "ticker": "ADI", "timing_score": 0.608}
2026-12-24T14:50:05.066915-05:00  entry_1500 entry_candidate_skipped {"early_entry_score": 0.499, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 7.0, "option_spread_pct": 12.44, "option_volume": 4.0, "reason": "no_trade_low_option_liquidity", "ticker": "NXPI", "timing_score": 0.628}
2026-12-24T14:50:05.066915-05:00  entry_1500          timing_overlay                                                                                                                                               {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-24", "training_samples": 6081, "window": 5}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261224160006)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261224160006)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261224160006)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261224160006)

</details>
