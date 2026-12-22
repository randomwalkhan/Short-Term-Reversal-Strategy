# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-22 09:50:04 EST`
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
   ADI           81.82               11            3.91             10.07        363.90                97.60         0.662          pass              0.155             11.4                           0.272                4.62              0.905                       ok            True                  False
  FTNT           85.71               42            0.55              0.76        194.81                67.53         0.573          pass              0.569             53.0                           0.334                5.14              0.982                       ok            True                  False
   TXN           80.00               10            4.15              8.69        295.31                79.98         0.567          pass              0.072              5.0                           0.212                3.78              0.773                       ok            True                  False
   APP           89.74               39            0.76              2.64        495.03                64.58         0.543          pass              0.630             40.8                           0.384               13.62              1.395                       ok            True                  False
  NXPI           81.82               11            4.35              8.29        268.80                74.39         0.532          pass              0.129              6.9                           0.128                2.54              0.675                       ok            True                  False
  MCHP           76.00               25            1.43              0.65         64.65                83.54         0.635          pass              0.364             66.8                           0.853                9.22              1.124                       ok           False                  False
    ZS           74.19               31            1.81              3.63        284.63                92.53         0.579          pass              0.262             21.5                           0.295               -2.21              0.368 downtrend_blocked_streak           False                  False
  CRWD           74.07               27            2.08              3.72        254.53                82.90         0.579          pass              0.225             17.9                           0.214               -2.50              0.361 downtrend_blocked_streak           False                  False
  UPRO           70.37               27            1.72              1.48        122.60                77.43         0.567          pass              0.209             13.1                           0.214                0.99              0.510                       ok           False                  False
   CEG           85.71               42            0.10              0.19        280.65                56.87         0.558          pass              0.694             95.3                           0.925               16.80              2.049                       ok           False                  False
  TTWO           89.19               37            0.53              0.78        209.64                56.87         0.554          pass              0.548             22.6                           0.185              -11.96             -1.529  downtrend_blocked_slope           False                  False
  PANW           78.12               32            1.53              5.27        491.00                65.12         0.554          pass              0.269             22.2                           0.228                3.10              0.867                       ok           False                  False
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

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261222095004)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261222095004)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261222095004)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261222095004)

</details>
