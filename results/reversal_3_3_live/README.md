# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-01 10:10:06 EST`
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

- Cash: `$52,569.80`
- Equity: `$105,619.80`
- Realized PnL: `$93,969.80`
- Unrealized PnL: `$1,650.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  AMGN     option         option AMGN270115C00460000       2026-11-30                   1     20     51400.0                 53050.0         25.7          26.52      469.73        467.66          bid_ask_mid                      26.52                bid_ask_mid                    True          1650.0                   3.21         88.24               17              0.92         31.99           36.52                  33.46                 829.0           21.0               0.05                      ok
```

## Today's Closed Trades (2026-12-01)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  QCOM           81.82               33            1.21              1.44        170.11                75.72         0.580          pass              0.329             23.1                           0.167                0.09              0.565                  ok            True                  False
  ROST           87.50               24            1.25              1.89        215.70                45.27         0.561          pass              0.349              0.0                           0.177               -4.12             -0.218                  ok            True                  False
  AAPL          100.00               19            1.14              2.83        352.79                28.25         0.551          pass              0.596             27.0                           0.274               -0.80              0.095                  ok            True                  False
  SBUX           90.00               30            0.55              0.42        109.08                35.00         0.551          pass              0.518             21.1                           0.213               -0.06              0.133                  ok            True                  False
  TMUS           82.35               17            1.14              1.34        168.52                29.22         0.548          pass              0.285             40.2                           0.358               -0.97              0.190                  ok            True                  False
  PANW           82.35               34            1.37              3.87        402.30                76.09         0.547          pass              0.483             68.4                           0.796               26.05              2.228                  ok            True                  False
  MDLZ          100.00               22            0.76              0.36         66.81                20.81         0.530          pass              0.632             32.9                           0.259               -1.61              0.054                  ok            True                  False
  DASH           81.08               37            1.62              1.91        167.30                65.62         0.507          pass              0.389             43.2                           0.581               -2.59              0.117                  ok            True                  False
 CMCSA           92.59               27            0.78              0.14         25.54                28.00         0.506          pass              0.642             47.4                           0.373               -0.78              0.175                  ok            True                  False
  CTAS           96.00               25            0.55              0.87        225.43                18.74         0.504          pass              0.665             38.3                           0.358                0.18              0.241                  ok            True                  False
   STX           70.73               41            0.05              0.22        563.50               128.32         0.772          pass              0.562             95.1                           0.528               12.88              0.791                  ok           False                  False
   WDC           74.42               43            0.39              0.87        321.26               127.81         0.757          pass              0.433             52.5                           0.333               14.04              0.983                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                                                                                                                                                                               detail
2026-12-01T10:10:06.627925-05:00 early_entry_1010      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:05:06.718465-05:00 early_entry_1005      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:00:05.042838-05:00 early_entry_1000      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T00:00:05.878043-05:00     data_refresh            data_refresh                                                                                                                                                                                                                                                                                                                                                                                                            {'saved': 91, 'empty': 2}
2026-11-30T15:10:05.797734-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "already_processed"}
2026-11-30T15:05:03.814251-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "already_processed"}
2026-11-30T15:00:05.599925-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "already_processed"}
2026-11-30T14:55:04.807876-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "already_processed"}
2026-11-30T14:50:04.787038-05:00       entry_1500                   entry {"allocated_cash": 51400.0, "asset_type": "option", "contract_symbol": "AMGN270115C00460000", "contracts": 20, "early_entry_score": 0.496, "entry_mode": "regular", "entry_option_price": 25.7, "execution_mode": "option", "matched_signals": 17, "option_liquidity_status": "ok", "option_open_interest": 829.0, "option_spread_pct": 5.06, "option_volume": 21.0, "success_rate": 88.24, "ticker": "AMGN", "timing_score": 0.574}
2026-11-30T14:50:04.787038-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                               {"early_entry_score": 0.725, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 5.0, "option_spread_pct": 17.92, "option_volume": 1.0, "reason": "no_trade_low_option_liquidity", "ticker": "IDXX", "timing_score": 0.687}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261201101006)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261201101006)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261201101006)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261201101006)

</details>
