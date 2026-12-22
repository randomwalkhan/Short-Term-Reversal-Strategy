# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-22 10:25:05 EST`
Last processed slot: `manage_1030`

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
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  ODFL           86.21               29            0.81              0.96        169.05                34.20         0.517          pass              0.405             20.5                           0.245               -3.67             -0.364                  ok            True                  False
  NXPI           80.00               10            4.75              9.06        268.47                74.39         0.507          pass              0.086             11.8                           0.328                2.10              0.655                  ok            True                  False
   ADI           87.50                8            4.55             11.72        363.20                97.60         0.647          pass              0.287              7.5                           0.216                3.93              0.875                  ok           False                  False
  MCHP           78.57               28            1.32              0.60         64.67                83.54         0.626          pass              0.391             69.5                           0.674                9.34              1.129                  ok           False                  False
    ZS           80.95               42            0.43              0.87        285.82                92.53         0.597          pass              0.529             81.2                           0.818               -0.84              0.432                  ok           False                  False
  PANW           82.93               41            0.01              0.05        493.24                65.12         0.591          pass              0.635             99.3                           0.897                4.69              0.936                  ok           False                  False
  CRWD           81.40               43            0.43              0.76        255.79                82.90         0.583          pass              0.545             83.2                           0.835               -0.86              0.437                  ok           False                  False
  UPRO           72.41               29            1.37              1.18        122.73                77.43         0.575          pass              0.308             41.5                           0.568                1.35              0.526                  ok           False                  False
   TXN           87.50                8            4.72              9.88        294.80                79.98         0.549          pass              0.276              7.0                           0.211                3.17              0.746                  ok           False                  False
 GOOGL           78.38               37            0.24              0.50        289.95                46.46         0.526          pass              0.473             80.1                           0.749                1.72              0.349                  ok           False                  False
  CSCO           79.41               34            0.56              0.52        131.28                45.60         0.518          pass              0.401             63.0                           0.586               11.75              1.273                  ok           False                  False
    MU           62.50               24            3.98             22.28        790.45               113.80         0.518          pass              0.262             39.0                           0.691               15.49              1.596                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                             detail
2026-12-22T10:25:05.693811-05:00 early_entry_1025 early_entry_shadow                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T10:20:06.301184-05:00 early_entry_1020 early_entry_shadow                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T10:15:05.597609-05:00 early_entry_1015 early_entry_shadow                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T10:10:04.299484-05:00 early_entry_1010 early_entry_shadow                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T10:05:04.324100-05:00 early_entry_1005 early_entry_shadow                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T10:00:04.206001-05:00 early_entry_1000 early_entry_shadow                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T09:50:04.460332-05:00      manage_1000               exit                                  {"asset_type": "option", "contract_symbol": "TXN270219C00285000", "fill_price": 24.2325, "pnl": -3231.0, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "TXN"}
2026-12-22T09:40:06.483316-05:00      manage_0930       exit_skipped {"contract_symbol": "TXN270219C00285000", "current_ask": 0.0, "current_bid": 0.0, "current_option_price": 23.45, "current_price_source": "last_price_stale", "reason": "unreliable_option_quote", "ticker": "TXN"}
2026-12-22T09:35:05.321193-05:00      manage_0930       exit_skipped {"contract_symbol": "TXN270219C00285000", "current_ask": 0.0, "current_bid": 0.0, "current_option_price": 23.45, "current_price_source": "last_price_stale", "reason": "unreliable_option_quote", "ticker": "TXN"}
2026-12-22T09:30:05.490042-05:00      manage_0930       exit_skipped {"contract_symbol": "TXN270219C00285000", "current_ask": 0.0, "current_bid": 0.0, "current_option_price": 23.45, "current_price_source": "last_price_stale", "reason": "unreliable_option_quote", "ticker": "TXN"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261222102505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261222102505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261222102505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261222102505)

</details>
