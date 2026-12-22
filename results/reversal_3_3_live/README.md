# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-22 09:40:06 EST`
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

- Cash: `$37,569.90`
- Equity: `$65,709.90`
- Realized PnL: `$59,879.90`
- Unrealized PnL: `$-4,170.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode         instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
   TXN     option         option TXN270219C00285000       2026-12-21                   1     12     32310.0                 28140.0        26.92          23.45      295.99        288.95     last_price_stale                        NaN                unavailable                   False         -4170.0                 -12.91          88.0               25               1.3         45.67             0.0                  85.65                 270.0           35.0               0.05                      ok
```

## Today's Closed Trades (2026-12-22)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day      trend_health_status  call_candidate  early_entry_candidate
   ADI           85.71               14            3.31              8.54        364.56                97.60         0.681          pass              0.322             24.8                           0.459                5.27              0.933                       ok            True                  False
  MCHP           81.25               32            0.81              0.37         64.77                83.54         0.635          pass              0.487             81.2                           0.863                9.91              1.152                       ok            True                  False
  FTNT           85.71               42            0.59              0.81        194.78                67.53         0.571          pass              0.559             49.8                           0.374                5.10              0.980                       ok            True                  False
   TXN           76.92               13            3.37              7.06        296.01                79.98         0.589          pass              0.148             22.9                           0.484                4.63              0.810                       ok           False                  False
  CRWD           75.86               29            1.84              3.30        254.70                82.90         0.584          pass              0.240             18.2                           0.265               -2.27              0.371 downtrend_blocked_streak           False                  False
    ZS           74.19               31            1.81              3.62        284.64                92.53         0.579          pass              0.259             20.3                           0.266               -2.21              0.369 downtrend_blocked_streak           False                  False
  UPRO           70.37               27            1.77              1.53        122.61                77.43         0.564          pass              0.204             11.4                           0.263                0.96              0.508                       ok           False                  False
  TTWO           89.19               37            0.41              0.61        209.71                56.87         0.563          pass              0.523             13.9                           0.116              -11.86             -1.524  downtrend_blocked_slope           False                  False
  PANW           79.41               34            1.29              4.46        491.35                65.12         0.557          pass              0.306             30.1                           0.337                3.35              0.878                       ok           False                  False
   CEG           85.37               41            0.36              0.70        280.43                56.87         0.548          pass              0.645             82.3                           0.895               16.49              2.037                       ok           False                  False
  NXPI           78.57               14            3.71              7.08        269.32                74.39         0.547          pass              0.143             20.5                           0.359                3.22              0.705                       ok           False                  False
  QCOM           64.29               14            2.96              3.42        163.68                70.59         0.544          pass              0.130             16.2                           0.491                2.27              0.674                       ok           False                  False
```

## Recent Events

```text
                    timestamp_et         slot   event_type                                                                                                                                                                                                             detail
2026-12-22T09:40:06.483316-05:00  manage_0930 exit_skipped {"contract_symbol": "TXN270219C00285000", "current_ask": 0.0, "current_bid": 0.0, "current_option_price": 23.45, "current_price_source": "last_price_stale", "reason": "unreliable_option_quote", "ticker": "TXN"}
2026-12-22T09:35:05.321193-05:00  manage_0930 exit_skipped {"contract_symbol": "TXN270219C00285000", "current_ask": 0.0, "current_bid": 0.0, "current_option_price": 23.45, "current_price_source": "last_price_stale", "reason": "unreliable_option_quote", "ticker": "TXN"}
2026-12-22T09:30:05.490042-05:00  manage_0930 exit_skipped {"contract_symbol": "TXN270219C00285000", "current_ask": 0.0, "current_bid": 0.0, "current_option_price": 23.45, "current_price_source": "last_price_stale", "reason": "unreliable_option_quote", "ticker": "TXN"}
2026-12-22T09:25:05.206264-05:00  manage_0930 exit_skipped {"contract_symbol": "TXN270219C00285000", "current_ask": 0.0, "current_bid": 0.0, "current_option_price": 23.45, "current_price_source": "last_price_stale", "reason": "unreliable_option_quote", "ticker": "TXN"}
2026-12-22T09:20:04.427620-05:00  manage_0930 exit_skipped {"contract_symbol": "TXN270219C00285000", "current_ask": 0.0, "current_bid": 0.0, "current_option_price": 23.45, "current_price_source": "last_price_stale", "reason": "unreliable_option_quote", "ticker": "TXN"}
2026-12-22T00:00:06.890171-05:00 data_refresh data_refresh                                                                                                                                                                                          {'saved': 91, 'empty': 2}
2026-12-21T15:10:06.430244-05:00   entry_1500 slot_skipped                                                                                                                                                                                    {"reason": "already_processed"}
2026-12-21T15:05:06.221187-05:00   entry_1500 slot_skipped                                                                                                                                                                                    {"reason": "already_processed"}
2026-12-21T15:00:05.774240-05:00   entry_1500 slot_skipped                                                                                                                                                                                    {"reason": "already_processed"}
2026-12-21T14:55:04.282944-05:00   entry_1500 slot_skipped                                                                                                                                                                                    {"reason": "already_processed"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261222094006)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261222094006)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261222094006)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261222094006)

</details>
