# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-31 11:10:05 EST`
Last processed slot: `manage_1100`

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
- Equity: `$69,395.90`
- Realized PnL: `$60,770.90`
- Unrealized PnL: `$-1,375.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode           instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
 CMCSA     option         option CMCSA270219C00027000       2026-12-30                   1    250     35250.0                 33875.0         1.41           1.36       27.34         27.08          bid_ask_mid                       1.36                bid_ask_mid                    True         -1375.0                   -3.9         94.12               34              0.62         30.96           35.06                  40.28                 630.0          257.0               0.04                      ok
```

## Today's Closed Trades (2026-12-31)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  DXCM           87.10               31            1.04              0.59         81.76                68.51         0.653          pass              0.446             17.1                           0.206                4.22              0.449                  ok            True                  False
  NXPI           90.32               31            1.14              2.13        265.39                61.18         0.584          pass              0.513             13.1                           0.167                4.20              0.061                  ok            True                  False
  MCHP           81.82               33            0.96              0.44         65.71                65.12         0.582          pass              0.335             25.0                           0.252               10.07              0.784                  ok            True                  False
   APP           92.59               27            1.70              5.88        492.62                59.28         0.570          pass              0.622             38.5                           0.590                8.60              0.759                  ok            True                  False
   ADP           88.89               18            0.75              1.69        320.79                18.84         0.551          pass              0.371              8.4                           0.218                4.66              0.552                  ok            True                  False
  QCOM           80.56               36            0.69              0.77        160.05                54.90         0.550          pass              0.388             48.4                           0.281                1.32             -0.195                  ok            True                  False
   TXN           90.00               30            1.19              2.40        286.05                52.57         0.545          pass              0.474              6.5                           0.132                3.80              0.031                  ok            True                  False
   LIN           86.67               15            0.80              2.82        505.06                17.08         0.541          pass              0.270              1.7                           0.089                2.94              0.376                  ok            True                  False
  TTWO           89.19               37            0.52              0.75        205.46                49.69         0.540          pass              0.545             21.9                           0.239                1.55              0.058                  ok            True                  False
  ORLY           85.71               14            1.37              0.86         89.41                25.25         0.540          pass              0.251              6.1                           0.179                3.05              0.486                  ok            True                  False
  CTAS           94.44               18            1.05              1.68        228.23                22.72         0.538          pass              0.492              0.0                           0.150                4.12              0.396                  ok            True                  False
   AEP           80.00               15            0.96              0.84        124.50                20.78         0.533          pass              0.090              1.2                           0.089                1.75              0.225                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-31T11:10:05.449814-05:00 early_entry_1110 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:05:05.927085-05:00 early_entry_1105 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:00:04.344702-05:00 early_entry_1100 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T10:55:06.376884-05:00 early_entry_1055 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T10:50:06.260272-05:00 early_entry_1050 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T10:45:03.340469-05:00 early_entry_1045 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T10:40:05.374600-05:00 early_entry_1040 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T10:35:06.741631-05:00 early_entry_1035 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T10:30:05.897354-05:00 early_entry_1030 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T10:25:06.436800-05:00 early_entry_1025 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261231111005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261231111005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261231111005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261231111005)

</details>
