# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-28 09:40:02 EST`
Last processed slot: `manage_0930`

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

## Today's Closed Trades (2026-12-28)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  MCHP           80.00               30            1.03              0.48         67.09                67.55         0.622          pass              0.323             42.5                           0.659               11.95              1.802                  ok            True                  False
  NXPI           91.67               36            0.60              1.12        267.04                64.64         0.615          pass              0.669             41.1                           0.479                5.52              1.016                  ok            True                  False
  FTNT           85.00               40            0.78              1.11        201.67                66.82         0.594          pass              0.513             40.1                           0.374               15.86              2.041                  ok            True                  False
  QCOM           84.38               32            0.98              1.13        164.37                61.61         0.585          pass              0.446             41.3                           0.625                4.88              0.957                  ok            True                  False
   TXN           90.62               32            0.91              1.87        292.89                55.58         0.571          pass              0.636             49.7                           0.480                5.50              1.148                  ok            True                  False
   ADI           93.94               33            0.92              2.32        358.33                57.11         0.568          pass              0.711             42.9                           0.531                5.14              0.990                  ok            True                  False
  CPRT           94.29               35            0.70              0.17         34.07                45.82         0.566          pass              0.710             35.1                           0.273                5.87              0.568                  ok            True                  False
   APP           92.86               28            1.70              6.03        503.07                61.43         0.564          pass              0.630             36.9                           0.368               10.81              1.695                  ok            True                  False
  MSFT           85.29               34            0.69              2.26        465.66                38.24         0.535          pass              0.481             42.1                           0.390                5.34              0.974                  ok            True                  False
   CEG           84.21               38            0.69              1.36        280.07                49.57         0.530          pass              0.531             59.7                           0.627               23.36              2.232                  ok            True                  False
  GOOG           80.95               21            1.72              3.48        287.71                39.47         0.524          pass              0.197             15.3                           0.248                7.34              1.127                  ok            True                  False
  CSCO           80.00               35            0.73              0.68        132.94                39.42         0.511          pass              0.279             20.5                           0.252               12.49              1.418                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et         slot    event_type                                                      detail
2026-12-28T09:20:04.352619-05:00 data_refresh  data_refresh                                   {'saved': 91, 'empty': 2}
2026-12-25T14:25:04.271107-05:00  manage_1430  slot_skipped                             {"reason": "already_processed"}
2026-12-25T14:20:05.352649-05:00  manage_1430 market_closed {"holiday_name": "Christmas Day", "reason": "nyse_holiday"}
2026-12-25T14:15:06.426214-05:00       manual market_closed {"holiday_name": "Christmas Day", "reason": "nyse_holiday"}
2026-12-25T14:10:05.847124-05:00  manage_1400  slot_skipped                             {"reason": "already_processed"}
2026-12-25T14:05:06.293850-05:00  manage_1400  slot_skipped                             {"reason": "already_processed"}
2026-12-25T14:00:04.417880-05:00  manage_1400  slot_skipped                             {"reason": "already_processed"}
2026-12-25T13:55:06.168803-05:00  manage_1400  slot_skipped                             {"reason": "already_processed"}
2026-12-25T13:50:05.591267-05:00  manage_1400 market_closed {"holiday_name": "Christmas Day", "reason": "nyse_holiday"}
2026-12-25T13:45:05.217496-05:00       manual market_closed {"holiday_name": "Christmas Day", "reason": "nyse_holiday"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261228094002)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261228094002)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261228094002)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261228094002)

</details>
