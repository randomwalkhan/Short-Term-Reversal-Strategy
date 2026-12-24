# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-24 13:30:06 EST`
Last processed slot: `manage_1330`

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
- Equity: `$69,168.90`
- Realized PnL: `$56,648.90`
- Unrealized PnL: `$2,520.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  QCOM     option         option QCOM270219C00150000       2026-12-22                   2     16     32640.0                 35160.0         20.4          21.98      162.15        164.89          bid_ask_mid                      21.98                bid_ask_mid                    True          2520.0                   7.72         80.77               26              1.82          53.8           53.02                  70.59                1040.0           21.0               0.04                      ok
```

## Today's Closed Trades (2026-12-24)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day     trend_health_status  call_candidate  early_entry_candidate
  NXPI           88.89               27            1.32              2.49        268.67                70.32         0.628          pass              0.499             28.6                           0.188                1.57              0.770                      ok            True                  False
   ADI           92.59               27            1.41              3.57        361.09                93.30         0.608          pass              0.544             11.3                           0.085                3.48              0.958                      ok            True                  False
  SOXL           63.33               30            3.75              1.05         39.60               226.38         0.842          pass              0.272             18.0                           0.227                6.93              2.777                      ok           False                  False
  MPWR           70.00               30            1.49             15.07       1443.16               100.04         0.656          pass              0.278             26.4                           0.170                5.18              1.306                      ok           False                  False
  AVGO           74.07               27            0.91              2.53        398.56                60.92         0.616          pass              0.175              0.0                           0.157               25.41              2.377                      ok           False                  False
   STX           72.50               40            1.23              5.22        603.87                93.80         0.615          pass              0.281              6.4                           0.086               11.29              2.014                      ok           False                  False
  DRAM           64.52               31            1.81              0.52         40.67                89.97         0.604          pass              0.204              1.2                           0.036               -4.59              0.174                      ok           False                  False
   TXN           92.11               38            0.31              0.64        293.43                73.33         0.595          pass              0.742             57.6                           0.340                2.91              0.944                      ok           False                  False
    MU           68.57               35            1.69              9.12        767.12                98.83         0.586          pass              0.277             17.3                           0.182                2.56              0.818                      ok           False                  False
   WDC           78.95               38            1.43              3.63        361.06                88.25         0.586          pass              0.253              2.4                           0.176               13.43              2.171                      ok           False                  False
  LRCX           75.76               33            1.76              2.24        180.32                81.58         0.577          pass              0.266             18.4                           0.170               -7.11              0.113                      ok           False                  False
  TTWO           90.48               42            0.02              0.04        211.28                57.07         0.569          pass              0.813             92.2                           0.452              -12.17             -1.086 downtrend_blocked_slope           False                  False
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

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261224133006)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261224133006)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261224133006)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261224133006)

</details>
