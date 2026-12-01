# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-01 10:15:06 EST`
Last processed slot: `early_entry_1015`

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
- Equity: `$104,519.80`
- Realized PnL: `$93,969.80`
- Unrealized PnL: `$550.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  AMGN     option         option AMGN270115C00460000       2026-11-30                   1     20     51400.0                 51950.0         25.7          25.98      469.73         466.8          bid_ask_mid                      25.98                bid_ask_mid                    True           550.0                   1.07         88.24               17              0.92         31.99           37.13                  33.46                 829.0           21.0               0.05                      ok
```

## Today's Closed Trades (2026-12-01)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
    ZS           83.33               42            0.66              1.21        259.94                88.36         0.598          pass              0.589             80.1                           0.490               35.57              3.512                  ok            True                  False
  ROST           85.00               20            1.47              2.23        215.55                45.27         0.567          pass              0.269              4.2                           0.171               -4.34             -0.228                  ok            True                  False
  SBUX           89.29               28            0.64              0.49        109.05                35.00         0.558          pass              0.449              8.6                           0.144               -0.14              0.129                  ok            True                  False
  AAPL          100.00               18            1.17              2.89        352.76                28.25         0.556          pass              0.586             25.6                           0.255               -0.82              0.094                  ok            True                  False
  PANW           81.82               33            1.43              4.04        402.23                76.09         0.549          pass              0.458             67.1                           0.762               25.97              2.225                  ok            True                  False
  CRWD           85.00               40            0.82              1.34        234.66                75.28         0.547          pass              0.627             79.7                           0.496                4.53             -0.138                  ok            True                  False
  MDLZ          100.00               22            0.58              0.27         66.84                20.81         0.541          pass              0.680             48.7                           0.294               -1.44              0.062                  ok            True                  False
  AMZN           82.76               29            1.16              2.10        257.84                46.16         0.519          pass              0.434             60.5                           0.673               -0.78             -0.240                  ok            True                  False
  DASH           81.82               33            1.86              2.18        167.18                65.62         0.519          pass              0.359             35.1                           0.428               -2.82              0.106                  ok            True                  False
 CMCSA           92.86               28            0.57              0.10         25.56                28.00         0.513          pass              0.700             61.8                           0.617               -0.57              0.185                  ok            True                  False
  CTAS           95.45               22            0.81              1.28        225.25                18.74         0.507          pass              0.557              8.8                           0.196               -0.09              0.229                  ok            True                  False
  DRAM           59.46               37            0.17              0.05         40.91               136.87         0.827          pass              0.412             49.6                           0.306                4.05              0.139                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                               detail
2026-12-01T10:15:06.083970-05:00 early_entry_1015 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:10:06.627925-05:00 early_entry_1010 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:05:06.718465-05:00 early_entry_1005 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T10:00:05.042838-05:00 early_entry_1000 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-01T00:00:05.878043-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                            {'saved': 91, 'empty': 2}
2026-11-30T15:10:05.797734-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "already_processed"}
2026-11-30T15:05:03.814251-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "already_processed"}
2026-11-30T15:00:05.599925-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "already_processed"}
2026-11-30T14:55:04.807876-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "already_processed"}
2026-11-30T14:50:04.787038-05:00       entry_1500              entry {"allocated_cash": 51400.0, "asset_type": "option", "contract_symbol": "AMGN270115C00460000", "contracts": 20, "early_entry_score": 0.496, "entry_mode": "regular", "entry_option_price": 25.7, "execution_mode": "option", "matched_signals": 17, "option_liquidity_status": "ok", "option_open_interest": 829.0, "option_spread_pct": 5.06, "option_volume": 21.0, "success_rate": 88.24, "ticker": "AMGN", "timing_score": 0.574}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261201101506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261201101506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261201101506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261201101506)

</details>
