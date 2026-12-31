# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-31 11:25:05 EST`
Last processed slot: `manage_1130`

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

- Cash: `$35,520.90`
- Equity: `$69,645.90`
- Realized PnL: `$60,770.90`
- Unrealized PnL: `$-1,125.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode           instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
 CMCSA     option         option CMCSA270219C00027000       2026-12-30                   1    250     35250.0                 34125.0         1.41           1.36       27.34          27.1          bid_ask_mid                       1.36                bid_ask_mid                    True         -1125.0                  -3.19         94.12               34              0.62         30.96           34.67                  40.28                 630.0          257.0               0.04                      ok
```

## Today's Closed Trades (2026-12-31)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  DXCM           86.21               29            1.17              0.67         81.72                68.51         0.654          pass              0.377              6.3                           0.129                4.08              0.443                  ok            True                  False
  NXPI           89.66               29            1.34              2.49        265.23                61.18         0.583          pass              0.459              5.6                           0.120                3.99              0.052                  ok            True                  False
  MCHP           80.00               30            1.31              0.60         65.64                65.12         0.576          pass              0.191              0.0                           0.045                9.68              0.768                  ok            True                  False
   APP           91.67               24            2.07              7.17        492.07                59.28         0.563          pass              0.536             24.9                           0.282                8.18              0.742                  ok            True                  False
  CTAS           91.67               12            1.31              2.10        228.05                22.72         0.553          pass              0.380              0.0                           0.150                3.84              0.384                  ok            True                  False
   TXN           89.29               28            1.31              2.64        285.95                52.57         0.549          pass              0.446              7.9                           0.144                3.68              0.026                  ok            True                  False
  ORLY           86.67               15            1.31              0.83         89.43                25.25         0.539          pass              0.295              9.9                           0.237                3.11              0.489                  ok            True                  False
  CHTR          100.00               34            1.32              1.66        178.49                58.31         0.536          pass              0.781             55.9                           0.811                2.60              0.379                  ok            True                  False
   ADI           93.75               32            1.15              2.84        353.34                52.68         0.536          pass              0.643             25.2                           0.167                3.32             -0.022                  ok            True                  False
 CMCSA           93.55               31            0.97              0.19         27.29                40.10         0.533          pass              0.606             17.2                           0.353                5.92              0.705                  ok            True                  False
   AEP           80.00               15            0.97              0.85        124.50                20.78         0.532          pass              0.098              4.0                           0.152                1.74              0.225                  ok            True                  False
   LIN           86.67               15            0.96              3.40        504.81                17.08         0.530          pass              0.264              0.0                           0.176                2.77              0.368                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-31T11:25:05.877798-05:00 early_entry_1125 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:20:02.215951-05:00 early_entry_1120 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:15:05.482387-05:00 early_entry_1115 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:10:05.449814-05:00 early_entry_1110 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:05:05.927085-05:00 early_entry_1105 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:00:04.344702-05:00 early_entry_1100 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T10:55:06.376884-05:00 early_entry_1055 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T10:50:06.260272-05:00 early_entry_1050 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T10:45:03.340469-05:00 early_entry_1045 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T10:40:05.374600-05:00 early_entry_1040 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261231112505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261231112505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261231112505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261231112505)

</details>
