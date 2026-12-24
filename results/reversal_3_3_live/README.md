# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-24 12:55:06 EST`
Last processed slot: `manage_1300`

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

- Cash: `$34,008.90`
- Equity: `$69,368.90`
- Realized PnL: `$56,648.90`
- Unrealized PnL: `$2,720.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  QCOM     option         option QCOM270219C00150000       2026-12-22                   2     16     32640.0                 35360.0         20.4           22.1      162.15        164.09          bid_ask_mid                       22.1                bid_ask_mid                    True          2720.0                   8.33         80.77               26              1.82          53.8           56.21                  70.59                1040.0           21.0               0.04                      ok
```

## Today's Closed Trades (2026-12-24)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day     trend_health_status  call_candidate  early_entry_candidate
  NXPI           86.96               23            1.61              3.05        268.43                70.32         0.633          pass              0.335              0.0                           0.190                1.27              0.757                      ok            True                  False
   ADI           92.86               28            1.33              3.37        361.18                93.30         0.610          pass              0.524              0.0                           0.170                3.56              0.961                      ok            True                  False
   TXN           91.67               36            0.54              1.11        293.23                73.33         0.594          pass              0.544              0.0                           0.177                2.67              0.934                      ok            True                  False
   WDC           80.00               40            1.17              2.98        361.34                88.25         0.593          pass              0.259              0.0                           0.150               13.72              2.182                      ok            True                  False
  SOXL           63.33               30            4.61              1.29         39.50               226.38         0.810          pass              0.214              0.0                           0.170                5.98              2.736                      ok           False                  False
  MPWR           70.59               34            1.30             13.22       1443.95               100.04         0.649          pass              0.225              0.0                           0.157                5.37              1.314                      ok           False                  False
  AVGO           78.12               32            0.46              1.29        399.10                60.92         0.618          pass              0.343             44.7                           0.278               25.97              2.398                      ok           False                  False
   STX           70.73               41            1.12              4.77        604.07                93.80         0.615          pass              0.262              0.0                           0.157               11.41              2.019                      ok           False                  False
  DRAM           66.67               33            1.57              0.45         40.70                89.97         0.611          pass              0.214              0.0                           0.150               -4.35              0.185                      ok           False                  False
    MU           68.57               35            1.66              8.94        767.20                98.83         0.591          pass              0.226              0.0                           0.157                2.60              0.820                      ok           False                  False
  LRCX           75.76               33            1.76              2.24        180.32                81.58         0.580          pass              0.211              0.0                           0.177               -7.11              0.113                      ok           False                  False
  TTWO           90.00               40            0.15              0.22        211.21                57.07         0.574          pass              0.679             51.6                           0.343              -12.27             -1.091 downtrend_blocked_slope           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                detail
2026-12-24T12:00:04.975150-05:00 early_entry_1200 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-24T11:55:05.939602-05:00 early_entry_1155 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-24T11:50:05.052117-05:00 early_entry_1150 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-24T11:45:06.773078-05:00 early_entry_1145 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-24T11:40:04.822360-05:00 early_entry_1140 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-24T11:35:06.121913-05:00 early_entry_1135 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-24T11:30:06.053271-05:00 early_entry_1130 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-24T11:25:06.700383-05:00 early_entry_1125 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-24T11:20:05.921719-05:00 early_entry_1120 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-24T11:15:06.122380-05:00 early_entry_1115 early_entry_shadow {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261224125506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261224125506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261224125506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261224125506)

</details>
