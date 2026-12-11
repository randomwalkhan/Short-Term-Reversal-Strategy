# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-11 15:50:06 EST`
Last processed slot: `manage_1600`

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

- Cash: `$43,523.30`
- Equity: `$84,003.30`
- Realized PnL: `$75,210.80`
- Unrealized PnL: `$-1,207.50`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  CRWD     option         option CRWD270115C00232500       2026-12-11                   0     23     41687.5                 40480.0        18.12           17.6      232.04        230.49          bid_ask_mid                       17.6                bid_ask_mid                    True         -1207.5                   -2.9         84.21               38              1.08         63.41           64.58                   87.9                 524.0          236.0               0.06                      ok
```

## Today's Closed Trades (2026-12-11)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
  CRWD           84.85               33            1.46              2.40        233.54                87.90         0.597          pass              0.427             28.1                           0.339                6.42              0.465                                 ok            True                  False
   TRI           95.00               20            1.31              0.97        105.97                41.28         0.557          pass              0.575             17.5                           0.294               -6.02             -0.128                                 ok            True                  False
   MAR          100.00               21            0.64              1.90        420.48                19.29         0.526          pass              0.606             26.9                           0.292               -0.58             -0.007                                 ok            True                  False
  INTU           80.00               40            0.76              1.49        278.67                59.37         0.515          pass              0.430             59.6                           0.437                1.93              0.354                                 ok            True                  False
  INSM           86.36               44            0.05              0.06        170.37                82.77         0.717          pass              0.441              0.0                           0.277               -0.08             -0.015                                 ok           False                  False
    ZS           76.00               25            2.21              4.06        260.59                97.90         0.638          pass              0.189              8.5                           0.273                7.12              0.571                                 ok           False                  False
  COST          100.00                1            1.19              8.91       1062.50                16.15         0.615          pass              0.492             10.2                           0.147               -4.03             -0.228           downtrend_blocked_streak           False                  False
  PANW           85.37               41            0.10              0.31        438.99                79.44         0.587          pass              0.685             94.3                           0.507               19.61              1.754                                 ok           False                  False
   KHC           75.00                4            1.34              0.23         24.90                33.06         0.585          pass              0.058              0.0                           0.159               -5.40             -0.186                                 ok           False                  False
  SNPS           76.92               26            1.47              4.56        440.42                64.24         0.563          pass              0.303             46.7                           0.275                3.76              0.334                                 ok           False                  False
  SBUX           92.86               14            1.33              0.97        103.77                28.27         0.544          pass              0.424              0.0                           0.229               -5.51             -0.491 downtrend_blocked_slope_and_streak           False                  False
   EXC           66.67                3            1.46              0.45         44.25                14.05         0.531          pass              0.053              0.0                           0.188               -5.29             -0.357 downtrend_blocked_slope_and_streak           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                  detail
2026-12-11T15:10:04.293045-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                         {"reason": "already_processed"}
2026-12-11T15:05:06.170551-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                         {"reason": "already_processed"}
2026-12-11T15:00:05.684187-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                         {"reason": "already_processed"}
2026-12-11T14:55:04.311648-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                         {"reason": "already_processed"}
2026-12-11T14:50:05.308017-05:00       entry_1500              entry {"allocated_cash": 41687.5, "asset_type": "option", "contract_symbol": "CRWD270115C00232500", "contracts": 23, "early_entry_score": 0.499, "entry_mode": "regular", "entry_option_price": 18.125, "execution_mode": "option", "matched_signals": 38, "option_liquidity_status": "ok", "option_open_interest": 524.0, "option_spread_pct": 5.79, "option_volume": 236.0, "success_rate": 84.21, "ticker": "CRWD", "timing_score": 0.587}
2026-12-11T14:50:05.308017-05:00       entry_1500     timing_overlay                                                                                                                                                                                                                                                                                                                            {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-11", "training_samples": 6120, "window": 5}
2026-12-11T12:00:05.129133-05:00 early_entry_1200 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:55:05.324073-05:00 early_entry_1155 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:50:05.225432-05:00 early_entry_1150 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-11T11:45:04.375186-05:00 early_entry_1145 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261211155006)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261211155006)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261211155006)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261211155006)

</details>
