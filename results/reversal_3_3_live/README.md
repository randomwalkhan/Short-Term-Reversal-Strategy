# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-28 09:35:04 EST`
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
  MCHP           81.82               33            0.68              0.32         67.16                67.55         0.627          pass              0.451             62.1                           0.827               12.34              1.818                  ok            True                  False
  NXPI           91.43               35            0.72              1.34        266.94                64.64         0.613          pass              0.621             29.3                           0.258                5.40              1.011                  ok            True                  False
  FTNT           83.78               37            0.96              1.36        201.56                66.82         0.602          pass              0.369              9.4                           0.281               15.65              2.033                  ok            True                  False
  QCOM           84.38               32            0.89              1.03        164.42                61.61         0.591          pass              0.463             46.8                           0.672                4.97              0.962                  ok            True                  False
   APP           93.10               29            1.49              5.26        503.39                61.43         0.573          pass              0.668             44.9                           0.511               11.06              1.705                  ok            True                  False
   TXN           91.43               35            0.65              1.34        293.11                55.58         0.570          pass              0.720             63.8                           0.606                5.77              1.160                  ok            True                   True
  CPRT           94.44               36            0.62              0.15         34.08                45.82         0.568          pass              0.672             18.9                           0.224                5.97              0.572                  ok            True                  False
   ADI           94.74               38            0.56              1.42        358.71                57.11         0.561          pass              0.831             65.0                           0.836                5.52              1.007                  ok            True                   True
  MSFT           85.71               35            0.62              2.04        465.76                38.24         0.534          pass              0.516             47.8                           0.483                5.41              0.978                  ok            True                  False
   CEG           84.21               38            0.76              1.49        280.01                49.57         0.525          pass              0.519             55.8                           0.598               23.28              2.229                  ok            True                  False
  CSCO           80.00               35            0.74              0.69        132.93                39.42         0.510          pass              0.275             19.1                           0.322               12.47              1.418                  ok            True                  False
  SOXL           63.33               30            4.02              1.09         38.37               198.16         0.779          pass              0.372             53.5                           0.775               10.52              2.168                  ok           False                  False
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

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261228093504)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261228093504)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261228093504)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261228093504)

</details>
