# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-28 09:30:05 EST`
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
  MCHP           80.00               30            0.97              0.45         67.11                67.55         0.626          pass              0.333             45.8                           0.599               12.02              1.805                  ok            True                  False
  NXPI           91.43               35            0.67              1.26        266.98                64.64         0.618          pass              0.533              0.0                           0.217                5.44              1.013                  ok            True                  False
  QCOM           84.38               32            1.01              1.17        164.36                61.61         0.583          pass              0.440             39.5                           0.535                4.84              0.956                  ok            True                  False
   TXN           91.43               35            0.64              1.32        293.12                55.58         0.570          pass              0.722             64.4                           0.608                5.78              1.160                  ok            True                   True
   APP           94.74               38            0.87              3.09        504.33                61.43         0.561          pass              0.839             67.7                           0.722               11.75              1.733                  ok            True                   True
  SHOP           85.71               35            0.72              0.90        179.60                51.82         0.535          pass              0.533             53.3                           0.600               10.80              1.075                  ok            True                  False
   CEG           84.62               39            0.59              1.15        280.16                49.57         0.533          pass              0.567             65.9                           0.628               23.49              2.237                  ok            True                  False
  AMZN           89.66               29            0.72              1.38        273.62                26.97         0.504          pass              0.550             38.6                           0.452                7.86              1.058                  ok            True                  False
  PCAR          100.00               11            0.33              0.25        107.42                29.92         0.686          pass              0.475              0.0                           0.283                1.88              0.393                  ok           False                  False
  SOXL           60.71               28            6.11              1.66         38.13               198.16         0.686          pass              0.277             29.4                           0.498                8.12              2.068                  ok           False                  False
  DXCM           90.24               41            0.33              0.19         81.54                70.16         0.660          pass              0.539              0.0                           0.250                4.78              0.596                  ok           False                  False
    ZS           80.95               42            0.30              0.60        289.16                75.75         0.635          pass              0.541             84.2                           0.653               11.85              1.470                  ok           False                  False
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

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261228093005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261228093005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261228093005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261228093005)

</details>
