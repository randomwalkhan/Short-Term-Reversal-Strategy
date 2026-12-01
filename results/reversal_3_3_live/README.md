# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-01 09:35:04 EST`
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

- Cash: `$52,569.80`
- Equity: `$100,869.80`
- Realized PnL: `$93,969.80`
- Unrealized PnL: `$-3,100.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  AMGN     option         option AMGN270115C00460000       2026-11-30                   1     20     51400.0                 48300.0         25.7          24.15      469.73        468.84     last_price_stale                        NaN                unavailable                   False         -3100.0                  -6.03         88.24               17              0.92         31.99             0.0                  33.46                 829.0           21.0               0.05                      ok
```

## Today's Closed Trades (2026-12-01)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day     trend_health_status  call_candidate  early_entry_candidate
  TTWO           91.67               36            0.64              1.06        237.16                61.08         0.580          pass              0.605             20.9                           0.271               10.60              1.380                      ok            True                  False
  TMUS           84.21               19            0.85              1.00        168.67                29.22         0.561          pass              0.303             24.9                           0.186               -0.68              0.203                      ok            True                  False
  AAPL          100.00               20            1.00              2.48        352.94                28.25         0.553          pass              0.631             36.2                           0.381               -0.66              0.101                      ok            True                  False
  CRWD           86.05               43            0.53              0.88        234.86                75.28         0.547          pass              0.676             86.7                           0.744                4.83             -0.125                      ok            True                  False
  ROST           91.67               36            0.65              0.98        216.09                45.27         0.527          pass              0.643             35.2                           0.377               -3.53             -0.190                      ok            True                  False
  PANW           85.00               20            3.35              9.48        399.90                76.09         0.521          pass              0.320             22.6                           0.344               23.51              2.135                      ok            True                  False
   LIN           88.00               25            0.75              2.79        529.14                20.67         0.508          pass              0.364              0.0                           0.227                0.55              0.313                      ok            True                  False
   WMT           88.00               25            0.76              0.69        129.73                25.57         0.504          pass              0.450             28.6                           0.375                0.49              0.328                      ok            True                  False
   WDC           75.00               44            0.12              0.27        321.51               127.81         0.769          pass              0.342             21.6                           0.262               14.35              0.995                      ok           False                  False
   STX           69.23               39            0.89              3.52        562.08               128.32         0.743          pass              0.268              0.0                           0.197               11.93              0.752                      ok           False                  False
  ASML           74.29               35            0.20              1.88       1315.32                70.07         0.645          pass              0.400             56.2                           0.354               -6.64             -0.656 downtrend_blocked_slope           False                  False
   TRI           72.73               11            2.25              1.70        107.05                59.09         0.615          pass              0.087              6.4                           0.212               -2.10              0.450                      ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                                                                                                                                                                               detail
2026-12-01T00:00:05.878043-05:00     data_refresh            data_refresh                                                                                                                                                                                                                                                                                                                                                                                                            {'saved': 91, 'empty': 2}
2026-11-30T15:10:05.797734-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "already_processed"}
2026-11-30T15:05:03.814251-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "already_processed"}
2026-11-30T15:00:05.599925-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "already_processed"}
2026-11-30T14:55:04.807876-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "already_processed"}
2026-11-30T14:50:04.787038-05:00       entry_1500                   entry {"allocated_cash": 51400.0, "asset_type": "option", "contract_symbol": "AMGN270115C00460000", "contracts": 20, "early_entry_score": 0.496, "entry_mode": "regular", "entry_option_price": 25.7, "execution_mode": "option", "matched_signals": 17, "option_liquidity_status": "ok", "option_open_interest": 829.0, "option_spread_pct": 5.06, "option_volume": 21.0, "success_rate": 88.24, "ticker": "AMGN", "timing_score": 0.574}
2026-11-30T14:50:04.787038-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                               {"early_entry_score": 0.725, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 5.0, "option_spread_pct": 17.92, "option_volume": 1.0, "reason": "no_trade_low_option_liquidity", "ticker": "IDXX", "timing_score": 0.687}
2026-11-30T14:50:04.787038-05:00       entry_1500          timing_overlay                                                                                                                                                                                                                                                                                                                         {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-11-30", "training_samples": 6214, "window": 5}
2026-11-30T12:00:05.841276-05:00 early_entry_1200      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-11-30T11:55:05.717893-05:00 early_entry_1155      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261201093504)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261201093504)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261201093504)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261201093504)

</details>
