# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-11-30 15:45:06 EST`
Last processed slot: `manual`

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
- Equity: `$104,969.80`
- Realized PnL: `$93,969.80`
- Unrealized PnL: `$1,000.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  AMGN     option         option AMGN270115C00460000       2026-11-30                   0     20     51400.0                 52400.0         25.7           26.2      469.73        472.48          bid_ask_mid                       26.2                bid_ask_mid                    True          1000.0                   1.95         88.24               17              0.92         31.99           31.31                  33.46                 829.0           21.0               0.05                      ok
```

## Today's Closed Trades (2026-11-30)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day     trend_health_status  call_candidate  early_entry_candidate
  IDXX           96.97               33            0.86              4.31        717.38                78.75         0.675          pass              0.780             53.0                           0.578                1.26              0.258                      ok            True                  False
   AEP           92.31               13            0.54              0.48        127.46                16.00         0.583          pass              0.540             44.4                           0.570               -1.70             -0.063                      ok            True                  False
   TRI           80.00               10            2.96              2.32        110.73                58.28         0.582          pass              0.146             29.1                           0.468               -0.19              0.352                      ok            True                  False
   PEP           83.33               12            1.56              1.58        143.92                27.17         0.554          pass              0.248             30.2                           0.576               -2.13             -0.089                      ok            True                  False
  TMUS           83.33               24            0.57              0.68        169.90                35.00         0.542          pass              0.455             72.8                           0.583                0.27              0.091                      ok            True                  False
  AAPL           96.00               25            0.65              1.62        357.84                28.22         0.541          pass              0.744             63.3                           0.668               -0.01              0.095                      ok            True                  False
  PCAR           83.33               12            1.83              1.41        109.37                30.33         0.538          pass              0.238             27.4                           0.413                1.22              0.328                      ok            True                  False
  ORLY          100.00               13            1.37              0.92         95.88                19.04         0.535          pass              0.569             32.0                           0.544                3.00              0.437                      ok            True                  False
  MDLZ          100.00               22            0.83              0.40         67.60                23.81         0.527          pass              0.702             56.5                           0.674               -0.50              0.052                      ok            True                  False
   HON           89.66               29            0.71              1.13        228.00                37.97         0.525          pass              0.625             62.9                           0.510                1.98              0.370                      ok            True                  False
  GEHC           81.48               27            1.08              0.64         84.35                33.91         0.514          pass              0.325             40.3                           0.682                0.83              0.127                      ok            True                  False
  ASML           74.29               35            0.19              1.77       1325.06                73.14         0.628          pass              0.436             68.9                           0.544              -11.50             -0.994 downtrend_blocked_slope           False                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                                                                                                                                                                               detail
2026-11-30T15:10:05.797734-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "already_processed"}
2026-11-30T15:05:03.814251-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "already_processed"}
2026-11-30T15:00:05.599925-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "already_processed"}
2026-11-30T14:55:04.807876-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "already_processed"}
2026-11-30T14:50:04.787038-05:00       entry_1500                   entry {"allocated_cash": 51400.0, "asset_type": "option", "contract_symbol": "AMGN270115C00460000", "contracts": 20, "early_entry_score": 0.496, "entry_mode": "regular", "entry_option_price": 25.7, "execution_mode": "option", "matched_signals": 17, "option_liquidity_status": "ok", "option_open_interest": 829.0, "option_spread_pct": 5.06, "option_volume": 21.0, "success_rate": 88.24, "ticker": "AMGN", "timing_score": 0.574}
2026-11-30T14:50:04.787038-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                               {"early_entry_score": 0.725, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 5.0, "option_spread_pct": 17.92, "option_volume": 1.0, "reason": "no_trade_low_option_liquidity", "ticker": "IDXX", "timing_score": 0.687}
2026-11-30T14:50:04.787038-05:00       entry_1500          timing_overlay                                                                                                                                                                                                                                                                                                                         {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-11-30", "training_samples": 6214, "window": 5}
2026-11-30T12:00:05.841276-05:00 early_entry_1200      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-11-30T11:55:05.717893-05:00 early_entry_1155      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-11-30T11:50:03.692451-05:00 early_entry_1150      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261130154506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261130154506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261130154506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261130154506)

</details>
