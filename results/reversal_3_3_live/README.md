# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-08 09:30:04 EST`
Last processed slot: `manage_0930`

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
- Equity: `$99,304.30`
- Realized PnL: `$84,654.30`
- Unrealized PnL: `$4,650.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  AMGN     option         option AMGN270115C00490000       2026-12-07                   1     31     47275.0                 51925.0        15.25          16.75      480.35        479.14     last_price_stale                        NaN                unavailable                   False          4650.0                   9.84         100.0               13              1.03         31.83            1.56                  30.47                1596.0           46.0               0.09                      ok
```

## Today's Closed Trades (2026-12-08)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day     trend_health_status  call_candidate  early_entry_candidate
  AMGN          100.00               23            0.51              1.71        480.53                30.73         0.591          pass              0.621             25.2                           0.514                6.63              0.483                      ok            True                  False
   AEP           93.33               15            0.57              0.51        128.14                16.21         0.560          pass              0.445              0.0                           0.217                0.34              0.150                      ok            True                  False
   CSX          100.00               18            1.03              0.37         51.52                22.29         0.540          pass              0.559             17.2                           0.282                2.87              0.397                      ok            True                  False
  REGN           96.67               30            0.78              5.66       1032.81                30.09         0.527          pass              0.663             25.8                           0.406                9.01              0.710                      ok            True                  False
   KDP           88.24               34            0.58              0.14         34.72                38.43         0.516          pass              0.609             59.2                           0.429               -2.40             -0.249                      ok            True                  False
   STX           75.00               40            0.16              0.58        509.38               109.78         0.703          pass              0.517             82.1                           0.416               -2.17              0.742                      ok           False                  False
  COST          100.00                2            0.50              3.82       1095.09                16.16         0.662          pass              0.466              0.0                           0.359                2.19              0.165                      ok           False                  False
   KHC           75.00                4            1.26              0.23         25.60                30.64         0.613          pass              0.061              0.0                           0.171                2.69              0.070                      ok           False                  False
  DXCM           91.30               46            0.06              0.03         76.22                72.34         0.601          pass              0.758             65.4                           0.583               -7.56             -1.455 downtrend_blocked_slope           False                  False
   EXC           90.00               10            0.48              0.15         45.89                11.78         0.583          pass              0.436             37.1                           0.374                0.24              0.003                      ok           False                  False
   PEP           80.00               10            0.94              0.90        137.26                20.68         0.571          pass              0.057              0.0                           0.299               -1.70             -0.323 downtrend_blocked_slope           False                  False
  SHOP           88.64               44            0.05              0.05        147.00                58.78         0.542          pass              0.759             91.4                           0.435                9.42              0.983                      ok           False                  False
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

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261208093004)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261208093004)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261208093004)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261208093004)

</details>
