# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-31 11:40:05 EST`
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
- Equity: `$68,395.90`
- Realized PnL: `$60,770.90`
- Unrealized PnL: `$-2,375.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode           instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
 CMCSA     option         option CMCSA270219C00027000       2026-12-30                   1    250     35250.0                 32875.0         1.41           1.32       27.34         27.14          bid_ask_mid                       1.32                bid_ask_mid                    True         -2375.0                  -6.74         94.12               34              0.62         30.96           32.03                  40.28                 630.0          257.0               0.04                      ok
```

## Today's Closed Trades (2026-12-31)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  DXCM           87.10               31            1.06              0.61         81.75                68.51         0.651          pass              0.449             18.3                           0.320                4.20              0.448                  ok            True                  False
  NXPI           87.50               24            1.72              3.21        264.92                61.18         0.585          pass              0.353              0.2                           0.014                3.58              0.034                  ok            True                  False
   APP           91.67               24            2.02              7.01        492.14                59.28         0.566          pass              0.541             26.6                           0.222                8.24              0.744                  ok            True                  False
  TTWO           88.57               35            0.67              0.96        205.37                49.69         0.542          pass              0.505             18.5                           0.238                1.40              0.051                  ok            True                  False
  CHTR          100.00               33            1.40              1.75        178.45                58.31         0.538          pass              0.767             53.4                           0.683                2.52              0.375                  ok            True                  False
   ADI           93.10               29            1.41              3.51        353.06                52.68         0.537          pass              0.553              7.8                           0.084                3.04             -0.034                  ok            True                  False
  ORLY           85.71               14            1.41              0.89         89.40                25.25         0.537          pass              0.242              3.1                           0.183                3.00              0.484                  ok            True                  False
  QCOM           80.65               31            1.37              1.54        159.72                54.90         0.535          pass              0.240              9.8                           0.154                0.62             -0.227                  ok            True                  False
 CMCSA           93.75               32            0.88              0.17         27.30                40.10         0.534          pass              0.642             25.0                           0.470                6.02              0.709                  ok            True                  False
   AEP           82.35               17            0.84              0.74        124.54                20.78         0.531          pass              0.213             16.7                           0.401                1.88              0.231                  ok            True                  False
   LIN           85.71               14            1.04              3.68        504.69                17.08         0.530          pass              0.233              0.2                           0.035                2.68              0.365                  ok            True                  False
   TXN           88.89               27            1.69              3.39        285.63                52.57         0.529          pass              0.406              0.9                           0.050                3.29              0.009                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-31T11:40:05.485100-05:00 early_entry_1140 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:35:06.486427-05:00 early_entry_1135 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:30:04.408906-05:00 early_entry_1130 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:25:05.877798-05:00 early_entry_1125 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:20:02.215951-05:00 early_entry_1120 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:15:05.482387-05:00 early_entry_1115 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:10:05.449814-05:00 early_entry_1110 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:05:05.927085-05:00 early_entry_1105 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:00:04.344702-05:00 early_entry_1100 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T10:55:06.376884-05:00 early_entry_1055 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261231114005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261231114005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261231114005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261231114005)

</details>
