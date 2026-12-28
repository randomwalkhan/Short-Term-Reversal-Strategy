# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-28 15:55:03 EST`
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

- Cash: `$35,128.90`
- Equity: `$69,128.90`
- Realized PnL: `$59,168.90`
- Unrealized PnL: `$-40.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  CRWD     option         option CRWD270219C00260000       2026-12-28                   0     16     34040.0                 34000.0        21.28          21.25      258.27        259.23          bid_ask_mid                      21.25                bid_ask_mid                    True           -40.0                  -0.12          80.0               40              0.53         55.74           54.37                  74.31                1499.0          146.0               0.04                      ok
```

## Today's Closed Trades (2026-12-28)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  CPRT           94.44               36            0.59              0.14         34.08                45.82         0.568          pass              0.753             45.9                           0.387                6.00              0.574                  ok            True                  False
   APP           93.55               31            1.42              5.04        503.49                61.43         0.565          pass              0.700             47.3                           0.415               11.13              1.707                  ok            True                  False
  TTWO           89.47               38            0.53              0.79        210.91                52.31         0.547          pass              0.691             65.8                           0.331               -9.42             -0.270                  ok            True                  False
  TMUS           84.21               19            1.10              1.34        172.32                30.67         0.544          pass              0.277             16.6                           0.244                8.03              1.151                  ok            True                  False
  MSFT           85.71               35            0.63              2.07        465.74                38.24         0.533          pass              0.513             47.0                           0.315                5.40              0.977                  ok            True                  False
  PYPL           93.55               31            0.64              0.26         57.06                26.37         0.503          pass              0.688             45.5                           0.471                2.37              0.540                  ok            True                  False
  PCAR          100.00               14            0.13              0.10        107.49                29.92         0.677          pass              0.738             81.0                           0.445                2.08              0.402                  ok           False                  False
   WDC           80.00               40            0.19              0.49        359.56                82.52         0.647          pass              0.550             95.2                           0.726               18.16              1.624                  ok           False                  False
  UPRO           72.41               29            0.66              0.58        126.57                63.71         0.638          pass              0.399             69.6                           0.573               14.82              2.129                  ok           False                  False
  CRWD           82.61               46            0.18              0.33        259.50                74.31         0.609          pass              0.610             93.2                           0.775               12.00              1.472                  ok           False                  False
  PANW           82.05               39            0.37              1.28        500.40                65.08         0.608          pass              0.553             81.5                           0.588               13.48              1.657                  ok           False                  False
  DRAM           68.57               35            1.04              0.29         40.24                80.87         0.591          pass              0.463             79.1                           0.685               -0.99              0.108                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                                                                                                                                                                                detail
2026-12-28T15:10:04.512654-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                       {"reason": "already_processed"}
2026-12-28T15:05:06.528822-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                       {"reason": "already_processed"}
2026-12-28T15:00:04.613307-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                       {"reason": "already_processed"}
2026-12-28T14:55:05.483211-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                       {"reason": "already_processed"}
2026-12-28T14:50:05.511263-05:00       entry_1500                   entry {"allocated_cash": 34040.0, "asset_type": "option", "contract_symbol": "CRWD270219C00260000", "contracts": 16, "early_entry_score": 0.502, "entry_mode": "regular", "entry_option_price": 21.275, "execution_mode": "option", "matched_signals": 40, "option_liquidity_status": "ok", "option_open_interest": 1499.0, "option_spread_pct": 4.0, "option_volume": 146.0, "success_rate": 80.0, "ticker": "CRWD", "timing_score": 0.62}
2026-12-28T14:50:05.511263-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                                              {"early_entry_score": 0.524, "option_liquidity_status": "low_volume", "option_open_interest": 110.0, "option_spread_pct": 7.54, "option_volume": 3.0, "reason": "no_trade_low_option_liquidity", "ticker": "WDC", "timing_score": 0.628}
2026-12-28T14:50:05.511263-05:00       entry_1500          timing_overlay                                                                                                                                                                                                                                                                                                                          {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-28", "training_samples": 6101, "window": 5}
2026-12-28T12:00:05.366292-05:00 early_entry_1200      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T11:55:06.371538-05:00 early_entry_1155      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-28T11:50:04.392383-05:00 early_entry_1150      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261228155503)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261228155503)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261228155503)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261228155503)

</details>
