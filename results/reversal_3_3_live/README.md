# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-08 09:55:06 EST`
Last processed slot: `manage_1000`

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

- Cash: `$47,379.30`
- Equity: `$94,576.80`
- Realized PnL: `$84,654.30`
- Unrealized PnL: `$-77.50`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  AMGN     option         option AMGN270115C00490000       2026-12-07                   1     31     47275.0                 47197.5        15.25          15.22      480.35        478.52          bid_ask_mid                      15.22                bid_ask_mid                    True           -77.5                  -0.16         100.0               13              1.03         31.83           34.84                  30.47                1596.0           46.0               0.09                      ok
```

## Today's Closed Trades (2026-12-08)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day     trend_health_status  call_candidate  early_entry_candidate
  AMGN          100.00               23            0.51              1.70        480.53                30.73         0.589          pass              0.666             40.0                           0.400                6.63              0.483                      ok            True                  False
  VRTX           85.71               14            1.83              7.01        543.04                39.36         0.569          pass              0.306             23.2                           0.237               -0.47             -0.189                      ok            True                  False
   LIN          100.00               17            0.70              2.56        521.06                18.38         0.559          pass              0.567             21.5                           0.220                0.60              0.084                      ok            True                  False
  SBUX           94.12               17            1.12              0.85        108.87                28.39         0.547          pass              0.548             23.3                           0.200                1.56              0.224                      ok            True                  False
  COST          100.00                1            0.69              5.28       1094.47                16.16         0.654          pass              0.533             22.4                           0.284                1.99              0.156                      ok           False                  False
  MCHP           87.18               39            0.03              0.01         60.55                78.44         0.651          pass              0.731             93.8                           0.440               -1.11              0.614                      ok           False                  False
  INTC           66.67               42            0.21              0.08         55.60                96.46         0.647          pass              0.506             80.4                           0.418               -6.94              0.114                      ok           False                  False
   KHC           75.00                4            1.30              0.23         25.58                30.64         0.601          pass              0.193             44.2                           0.421                2.59              0.065                      ok           False                  False
  DXCM           91.30               46            0.04              0.02         76.22                72.34         0.595          pass              0.836             91.7                           0.510               -7.55             -1.454 downtrend_blocked_slope           False                  False
   PEP           80.00               10            0.75              0.72        137.34                20.68         0.582          pass              0.141             27.5                           0.361               -1.52             -0.314 downtrend_blocked_slope           False                  False
  MSTR           73.53               34            1.77              0.81         64.72                96.72         0.572          pass              0.304             29.0                           0.287              -24.27             -2.697 downtrend_blocked_slope           False                  False
   EXC           83.33                6            0.97              0.31         45.83                11.78         0.567          pass              0.161              5.3                           0.135               -0.26             -0.019                      ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                                                                                                                                                                                 detail
2026-12-08T00:00:05.141627-05:00     data_refresh            data_refresh                                                                                                                                                                                                                                                                                                                                                                                                              {'saved': 91, 'empty': 2}
2026-12-07T15:10:05.146621-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                        {"reason": "already_processed"}
2026-12-07T15:05:05.051293-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                        {"reason": "already_processed"}
2026-12-07T15:00:05.732971-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                        {"reason": "already_processed"}
2026-12-07T14:55:05.564660-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                        {"reason": "already_processed"}
2026-12-07T14:50:04.261173-05:00       entry_1500                   entry {"allocated_cash": 47275.0, "asset_type": "option", "contract_symbol": "AMGN270115C00490000", "contracts": 31, "early_entry_score": 0.616, "entry_mode": "regular", "entry_option_price": 15.25, "execution_mode": "option", "matched_signals": 13, "option_liquidity_status": "ok", "option_open_interest": 1596.0, "option_spread_pct": 9.18, "option_volume": 46.0, "success_rate": 100.0, "ticker": "AMGN", "timing_score": 0.604}
2026-12-07T14:50:04.261173-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                                              {"early_entry_score": 0.108, "option_liquidity_status": "low_volume", "option_open_interest": 306.0, "option_spread_pct": 10.71, "option_volume": 5.0, "reason": "no_trade_low_option_liquidity", "ticker": "TXN", "timing_score": 0.661}
2026-12-07T14:50:04.261173-05:00       entry_1500          timing_overlay                                                                                                                                                                                                                                                                                                                           {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-07", "training_samples": 6154, "window": 5}
2026-12-07T12:00:06.030210-05:00 early_entry_1200      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T11:55:03.914709-05:00 early_entry_1155      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261208095506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261208095506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261208095506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261208095506)

</details>
