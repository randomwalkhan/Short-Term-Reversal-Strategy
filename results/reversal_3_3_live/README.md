# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-22 10:10:04 EST`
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
  PANW           80.00               35            1.22              4.21        491.46                65.12         0.555          pass              0.336             37.8                           0.422                3.43              0.881                       ok            True                  False
  ODFL           86.21               29            0.89              1.06        169.01                34.20         0.512          pass              0.382             12.7                           0.143               -3.75             -0.368                       ok            True                  False
   ADI          100.00                6            4.81             12.39        362.91                97.60         0.658          pass              0.472              2.2                           0.158                3.64              0.862                       ok           False                  False
  MCHP           72.73               22            2.05              0.93         64.53                83.54         0.614          pass              0.299             52.5                           0.377                8.53              1.095                       ok           False                  False
  FTNT           85.71               42            0.35              0.48        194.93                67.53         0.585          pass              0.622             70.4                           0.538                5.36              0.991                       ok           False                  False
    ZS           76.47               34            1.46              2.93        284.93                92.53         0.583          pass              0.328             36.6                           0.607               -1.87              0.385 downtrend_blocked_streak           False                  False
  CRWD           78.95               38            1.19              2.13        255.21                82.90         0.568          pass              0.402             52.9                           0.695               -1.62              0.402 downtrend_blocked_streak           False                  False
  UPRO           68.00               25            2.14              1.85        122.45                77.43         0.549          pass              0.180              8.3                           0.198                0.56              0.490                       ok           False                  False
   TXN           87.50                8            4.86             10.18        294.67                79.98         0.542          pass              0.261              2.2                           0.111                3.01              0.740                       ok           False                  False
  CSCO           75.00               24            1.21              1.12        131.02                45.60         0.538          pass              0.208             20.2                           0.232               11.02              1.243                       ok           False                  False
  TMUS           88.89               27            0.37              0.44        168.36                29.99         0.534          pass              0.447             14.4                           0.100                1.56              0.206                       ok           False                  False
  GOOG           78.79               33            0.69              1.38        285.28                45.00         0.520          pass              0.334             42.9                           0.551                1.37              0.325                       ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                             detail
2026-12-22T10:10:04.299484-05:00 early_entry_1010 early_entry_shadow                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T10:05:04.324100-05:00 early_entry_1005 early_entry_shadow                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T10:00:04.206001-05:00 early_entry_1000 early_entry_shadow                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T09:50:04.460332-05:00      manage_1000               exit                                  {"asset_type": "option", "contract_symbol": "TXN270219C00285000", "fill_price": 24.2325, "pnl": -3231.0, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "TXN"}
2026-12-22T09:40:06.483316-05:00      manage_0930       exit_skipped {"contract_symbol": "TXN270219C00285000", "current_ask": 0.0, "current_bid": 0.0, "current_option_price": 23.45, "current_price_source": "last_price_stale", "reason": "unreliable_option_quote", "ticker": "TXN"}
2026-12-22T09:35:05.321193-05:00      manage_0930       exit_skipped {"contract_symbol": "TXN270219C00285000", "current_ask": 0.0, "current_bid": 0.0, "current_option_price": 23.45, "current_price_source": "last_price_stale", "reason": "unreliable_option_quote", "ticker": "TXN"}
2026-12-22T09:30:05.490042-05:00      manage_0930       exit_skipped {"contract_symbol": "TXN270219C00285000", "current_ask": 0.0, "current_bid": 0.0, "current_option_price": 23.45, "current_price_source": "last_price_stale", "reason": "unreliable_option_quote", "ticker": "TXN"}
2026-12-22T09:25:05.206264-05:00      manage_0930       exit_skipped {"contract_symbol": "TXN270219C00285000", "current_ask": 0.0, "current_bid": 0.0, "current_option_price": 23.45, "current_price_source": "last_price_stale", "reason": "unreliable_option_quote", "ticker": "TXN"}
2026-12-22T09:20:04.427620-05:00      manage_0930       exit_skipped {"contract_symbol": "TXN270219C00285000", "current_ask": 0.0, "current_bid": 0.0, "current_option_price": 23.45, "current_price_source": "last_price_stale", "reason": "unreliable_option_quote", "ticker": "TXN"}
2026-12-22T00:00:06.890171-05:00     data_refresh       data_refresh                                                                                                                                                                                          {'saved': 91, 'empty': 2}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261222101004)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261222101004)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261222101004)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261222101004)

</details>
