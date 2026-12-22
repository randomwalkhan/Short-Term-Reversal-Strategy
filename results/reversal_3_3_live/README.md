# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-22 10:35:05 EST`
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
  MCHP           80.65               31            1.02              0.46         64.73                83.54         0.628          pass              0.449             76.4                           0.835                9.68              1.143                  ok            True                  False
  PANW           81.58               38            0.62              2.16        492.34                65.12         0.572          pass              0.490             68.1                           0.739                4.05              0.909                  ok            True                  False
  NXPI           81.82               11            4.53              8.65        268.65                74.39         0.515          pass              0.154             15.8                           0.460                2.34              0.666                  ok            True                  False
  ODFL           87.88               33            0.64              0.76        169.13                34.20         0.504          pass              0.526             37.3                           0.371               -3.50             -0.356                  ok            True                  False
   ADI           88.89                9            4.12             10.61        363.67                97.60         0.666          pass              0.352             16.2                           0.526                4.39              0.895                  ok           False                  False
    ZS           77.78               36            0.99              1.99        285.34                92.53         0.598          pass              0.404             57.0                           0.673               -1.40              0.406                  ok           False                  False
  CRWD           78.95               38            0.96              1.73        255.38                82.90         0.579          pass              0.430             61.8                           0.696               -1.39              0.412                  ok           False                  False
  UPRO           70.37               27            1.70              1.46        122.61                77.43         0.566          pass              0.252             27.5                           0.470                1.02              0.511                  ok           False                  False
   TXN           88.89                9            4.49              9.39        295.00                79.98         0.558          pass              0.328             11.6                           0.391                3.42              0.757                  ok           False                  False
  TMUS           89.29               28            0.33              0.39        168.39                29.99         0.530          pass              0.529             36.0                           0.341                1.61              0.208                  ok           False                  False
 GOOGL           79.49               39            0.17              0.34        290.02                46.46         0.519          pass              0.505             86.6                           0.817                1.80              0.353                  ok           False                  False
  CSCO           78.79               33            0.66              0.61        131.24                45.60         0.518          pass              0.375             56.7                           0.647               11.64              1.268                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                             detail
2026-12-22T10:35:05.570625-05:00 early_entry_1035 early_entry_shadow                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T10:30:05.292686-05:00 early_entry_1030 early_entry_shadow                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T10:25:05.693811-05:00 early_entry_1025 early_entry_shadow                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T10:20:06.301184-05:00 early_entry_1020 early_entry_shadow                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T10:15:05.597609-05:00 early_entry_1015 early_entry_shadow                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T10:10:04.299484-05:00 early_entry_1010 early_entry_shadow                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T10:05:04.324100-05:00 early_entry_1005 early_entry_shadow                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T10:00:04.206001-05:00 early_entry_1000 early_entry_shadow                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T09:50:04.460332-05:00      manage_1000               exit                                  {"asset_type": "option", "contract_symbol": "TXN270219C00285000", "fill_price": 24.2325, "pnl": -3231.0, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "TXN"}
2026-12-22T09:40:06.483316-05:00      manage_0930       exit_skipped {"contract_symbol": "TXN270219C00285000", "current_ask": 0.0, "current_bid": 0.0, "current_option_price": 23.45, "current_price_source": "last_price_stale", "reason": "unreliable_option_quote", "ticker": "TXN"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261222103505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261222103505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261222103505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261222103505)

</details>
