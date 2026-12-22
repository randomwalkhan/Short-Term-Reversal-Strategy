# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-22 09:55:05 EST`
Last processed slot: `manage_1000`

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

- Cash: `$66,648.90`
- Equity: `$66,648.90`
- Realized PnL: `$56,648.90`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-22)

```text
ticker asset_type execution_mode         instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct           exit_reason
   TXN     option         option TXN270219C00285000     12          2026-12-21         2026-12-22       26.925     24.2325 -3231.0       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day      trend_health_status  call_candidate  early_entry_candidate
  FTNT           85.71               42            0.63              0.85        194.76                67.53         0.569          pass              0.550             47.0                           0.303                5.07              0.979                       ok            True                  False
   TXN           80.00               10            4.35              9.11        295.13                79.98         0.554          pass              0.067              3.8                           0.256                3.57              0.764                       ok            True                  False
  NXPI           80.00               10            4.73              9.02        268.48                74.39         0.512          pass              0.065              4.6                           0.185                2.12              0.656                       ok            True                  False
  ODFL           86.21               29            0.91              1.08        169.00                34.20         0.511          pass              0.363              6.7                           0.086               -3.77             -0.369                       ok            True                  False
   ADI           88.89                9            4.25             10.95        363.53                97.60         0.662          pass              0.314              3.6                           0.133                4.25              0.889                       ok           False                  False
  MCHP           73.91               23            1.89              0.86         64.56                83.54         0.618          pass              0.317             56.1                           0.617                8.70              1.102                       ok           False                  False
  CRWD           76.67               30            1.71              3.07        254.80                82.90         0.585          pass              0.288             32.1                           0.243               -2.14              0.377 downtrend_blocked_streak           False                  False
    ZS           73.33               30            1.92              3.85        284.54                92.53         0.577          pass              0.241             16.8                           0.207               -2.32              0.363 downtrend_blocked_streak           False                  False
  CHTR          100.00               42            0.30              0.37        174.76                67.33         0.563          pass              0.662              1.9                           0.222               -2.24             -0.145                       ok           False                  False
  UPRO           70.37               27            1.91              1.65        122.55                77.43         0.555          pass              0.183              4.8                           0.226                0.81              0.502                       ok           False                  False
   CEG           85.37               41            0.40              0.79        280.39                56.87         0.544          pass              0.638             80.1                           0.802               16.44              2.035                       ok           False                  False
  PANW           78.12               32            1.74              6.00        490.69                65.12         0.541          pass              0.235             11.4                           0.106                2.88              0.857                       ok           False                  False
```

## Recent Events

```text
                    timestamp_et         slot   event_type                                                                                                                                                                                                             detail
2026-12-22T09:50:04.460332-05:00  manage_1000         exit                                  {"asset_type": "option", "contract_symbol": "TXN270219C00285000", "fill_price": 24.2325, "pnl": -3231.0, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "TXN"}
2026-12-22T09:40:06.483316-05:00  manage_0930 exit_skipped {"contract_symbol": "TXN270219C00285000", "current_ask": 0.0, "current_bid": 0.0, "current_option_price": 23.45, "current_price_source": "last_price_stale", "reason": "unreliable_option_quote", "ticker": "TXN"}
2026-12-22T09:35:05.321193-05:00  manage_0930 exit_skipped {"contract_symbol": "TXN270219C00285000", "current_ask": 0.0, "current_bid": 0.0, "current_option_price": 23.45, "current_price_source": "last_price_stale", "reason": "unreliable_option_quote", "ticker": "TXN"}
2026-12-22T09:30:05.490042-05:00  manage_0930 exit_skipped {"contract_symbol": "TXN270219C00285000", "current_ask": 0.0, "current_bid": 0.0, "current_option_price": 23.45, "current_price_source": "last_price_stale", "reason": "unreliable_option_quote", "ticker": "TXN"}
2026-12-22T09:25:05.206264-05:00  manage_0930 exit_skipped {"contract_symbol": "TXN270219C00285000", "current_ask": 0.0, "current_bid": 0.0, "current_option_price": 23.45, "current_price_source": "last_price_stale", "reason": "unreliable_option_quote", "ticker": "TXN"}
2026-12-22T09:20:04.427620-05:00  manage_0930 exit_skipped {"contract_symbol": "TXN270219C00285000", "current_ask": 0.0, "current_bid": 0.0, "current_option_price": 23.45, "current_price_source": "last_price_stale", "reason": "unreliable_option_quote", "ticker": "TXN"}
2026-12-22T00:00:06.890171-05:00 data_refresh data_refresh                                                                                                                                                                                          {'saved': 91, 'empty': 2}
2026-12-21T15:10:06.430244-05:00   entry_1500 slot_skipped                                                                                                                                                                                    {"reason": "already_processed"}
2026-12-21T15:05:06.221187-05:00   entry_1500 slot_skipped                                                                                                                                                                                    {"reason": "already_processed"}
2026-12-21T15:00:05.774240-05:00   entry_1500 slot_skipped                                                                                                                                                                                    {"reason": "already_processed"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261222095505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261222095505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261222095505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261222095505)

</details>
