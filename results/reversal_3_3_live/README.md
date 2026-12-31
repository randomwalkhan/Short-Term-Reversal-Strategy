# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-31 11:20:02 EST`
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
- Equity: `$69,270.90`
- Realized PnL: `$60,770.90`
- Unrealized PnL: `$-1,500.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode           instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
 CMCSA     option         option CMCSA270219C00027000       2026-12-30                   1    250     35250.0                 33750.0         1.41           1.35       27.34         27.11          bid_ask_mid                       1.35                bid_ask_mid                    True         -1500.0                  -4.26         94.12               34              0.62         30.96           34.52                  40.28                 630.0          257.0               0.04                      ok
```

## Today's Closed Trades (2026-12-31)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  DXCM           86.67               30            1.11              0.64         81.74                68.51         0.653          pass              0.410             11.2                           0.163                4.15              0.446                  ok            True                  False
  NXPI           89.29               28            1.42              2.64        265.17                61.18         0.583          pass              0.426              0.0                           0.163                3.91              0.048                  ok            True                  False
  MCHP           80.00               30            1.29              0.59         65.65                65.12         0.577          pass              0.191              0.0                           0.191                9.70              0.769                  ok            True                  False
   APP           92.00               25            1.87              6.47        492.37                59.28         0.570          pass              0.574             32.2                           0.465                8.41              0.751                  ok            True                  False
   TXN           89.29               28            1.35              2.72        285.91                52.57         0.547          pass              0.424              0.6                           0.184                3.64              0.024                  ok            True                  False
  ORLY           85.71               14            1.34              0.84         89.42                25.25         0.543          pass              0.259              8.4                           0.201                3.08              0.488                  ok            True                  False
   ADI           93.55               31            1.19              2.94        353.30                52.68         0.540          pass              0.623             22.6                           0.162                3.28             -0.023                  ok            True                  False
   LIN           86.67               15            0.83              2.94        505.01                17.08         0.540          pass              0.289              8.1                           0.202                2.90              0.374                  ok            True                  False
  CTAS           93.75               16            1.20              1.92        228.13                22.72         0.538          pass              0.467              2.1                           0.160                3.96              0.389                  ok            True                  False
  CHTR          100.00               34            1.31              1.64        178.50                58.31         0.537          pass              0.782             56.2                           0.831                2.61              0.379                  ok            True                  False
  TTWO           89.19               37            0.57              0.82        205.43                49.69         0.536          pass              0.522             14.6                           0.169                1.50              0.055                  ok            True                  False
   ADP           88.89               18            0.95              2.13        320.60                18.84         0.536          pass              0.348              1.5                           0.206                4.45              0.543                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-31T11:20:02.215951-05:00 early_entry_1120 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:15:05.482387-05:00 early_entry_1115 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:10:05.449814-05:00 early_entry_1110 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:05:05.927085-05:00 early_entry_1105 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:00:04.344702-05:00 early_entry_1100 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T10:55:06.376884-05:00 early_entry_1055 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T10:50:06.260272-05:00 early_entry_1050 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T10:45:03.340469-05:00 early_entry_1045 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T10:40:05.374600-05:00 early_entry_1040 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T10:35:06.741631-05:00 early_entry_1035 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261231112002)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261231112002)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261231112002)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261231112002)

</details>
