# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-21 09:45:07 EST`
Last processed slot: `manual`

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

- Cash: `$40,438.65`
- Equity: `$71,951.15`
- Realized PnL: `$63,151.15`
- Unrealized PnL: `$-1,200.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode        instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
    MU     option         option MU270129C00800000       2026-12-18                   1      5     32712.5                 31512.5        65.42          63.03      801.24        799.71          bid_ask_mid                      63.03                bid_ask_mid                    True         -1200.0                  -3.67         81.82               11              6.81         59.03           59.82                 125.49                 126.0          349.0               0.05                      ok
```

## Today's Closed Trades (2026-12-21)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
   ADI           93.55               31            0.99              2.53        366.06               102.76         0.753          pass              0.615             12.8                           0.225                7.15              0.766                  ok            True                  False
   TXN           88.46               26            1.26              2.65        298.76                85.65         0.686          pass              0.485             28.1                           0.308                7.95              0.674                  ok            True                  False
  MCHP           80.00               30            0.95              0.43         64.33                86.35         0.681          pass              0.368             55.5                           0.439                5.52              0.734                  ok            True                  False
  NXPI           88.00               25            1.44              2.75        272.41                79.05         0.664          pass              0.464             27.9                           0.248                4.83              0.565                  ok            True                  False
  AMGN          100.00               25            0.59              1.95        474.70                29.81         0.557          pass              0.700             48.2                           0.518               -1.77             -0.215                  ok            True                  False
  CHTR           96.97               33            1.36              1.75        183.16                65.47         0.557          pass              0.651             13.9                           0.299               13.36              0.509                  ok            True                  False
 CMCSA           93.33               30            0.73              0.14         26.56                40.94         0.543          pass              0.565              7.1                           0.273                5.03             -0.108                  ok            True                  False
  SOXL           63.33               30            4.38              1.39         44.70               284.77         0.893          pass              0.300             25.9                           0.339               29.84              3.180                  ok           False                  False
  DRAM           66.67               36            0.60              0.18         41.87               119.20         0.717          pass              0.383             46.1                           0.371                5.40              0.613                  ok           False                  False
    MU           68.57               35            0.77              4.33        804.52               127.80         0.712          pass              0.434             65.2                           0.566               18.00              2.070                  ok           False                  False
  MPWR           67.74               31            1.41             15.19       1531.16               117.48         0.710          pass              0.309             32.8                           0.338               15.96              1.700                  ok           False                  False
   WDC           81.40               43            0.37              0.94        364.70               109.36         0.648          pass              0.551             83.0                           0.596               21.73              2.453                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et           slot    event_type                                      detail
2026-12-21T03:00:06.114976-05:00   data_refresh  data_refresh                   {'saved': 91, 'empty': 2}
2026-12-19T02:55:06.459049-05:00 share_ext_0255 market_closed {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:50:06.882605-05:00 share_ext_0250 market_closed {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:45:05.958116-05:00 share_ext_0245 market_closed {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:40:01.720956-05:00 share_ext_0240 market_closed {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:35:06.859276-05:00 share_ext_0235 market_closed {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:30:06.211118-05:00 share_ext_0230 market_closed {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:25:06.464340-05:00 share_ext_0225 market_closed {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:20:06.654049-05:00 share_ext_0220 market_closed {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:15:06.134075-05:00 share_ext_0215 market_closed {"holiday_name": null, "reason": "weekend"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261221094507)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261221094507)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261221094507)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261221094507)

</details>
