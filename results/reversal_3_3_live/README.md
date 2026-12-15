# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-14 22:30:04 EST`
Last processed slot: `share_ext_2230`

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

- Cash: `$40,575.05`
- Equity: `$81,042.05`
- Realized PnL: `$71,042.05`
- Unrealized PnL: `$0.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode         instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
   KHC     option         option KHC270115C00025000       2026-12-14                   0    658     40467.0                 40467.0         0.62           0.62       24.43         24.45          bid_ask_mid                       0.62                bid_ask_mid                    True             0.0                    0.0         92.86               14              0.55         30.52           34.33                  33.67               16200.0          911.0               0.08                      ok
```

## Today's Closed Trades (2026-12-14)

```text
ticker asset_type execution_mode          instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price      pnl  return_pct           exit_reason
  CRWD     option         option CRWD270115C00232500     23          2026-12-11         2026-12-14       18.125     16.3125 -4168.75       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

_None_

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                  detail
2026-12-14T15:01:14.603850-05:00       entry_1500              entry {"allocated_cash": 40467.0, "asset_type": "option", "contract_symbol": "KHC270115C00025000", "contracts": 658, "early_entry_score": 0.609, "entry_mode": "regular", "entry_option_price": 0.615, "execution_mode": "option", "matched_signals": 14, "option_liquidity_status": "ok", "option_open_interest": 16200.0, "option_spread_pct": 8.13, "option_volume": 911.0, "success_rate": 92.86, "ticker": "KHC", "timing_score": 0.599}
2026-12-14T15:01:14.603850-05:00       entry_1500     timing_overlay                                                                                                                                                                                                                                                                                                                            {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-14", "training_samples": 6085, "window": 5}
2026-12-14T12:01:04.932225-05:00      manage_1200               exit                                                                                                                                                                                                                                                    {"asset_type": "option", "contract_symbol": "CRWD270115C00232500", "fill_price": 16.3125, "pnl": -4168.75, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "CRWD"}
2026-12-14T11:25:27.414120-05:00 early_entry_1125 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-14T10:36:06.534824-05:00 early_entry_1035 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-14T03:00:43.048893-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                               {'saved': 91, 'empty': 2}
2026-12-12T02:55:06.120373-05:00   share_ext_0255      market_closed                                                                                                                                                                                                                                                                                                                                                                                             {"holiday_name": null, "reason": "weekend"}
2026-12-12T02:50:05.673983-05:00   share_ext_0250      market_closed                                                                                                                                                                                                                                                                                                                                                                                             {"holiday_name": null, "reason": "weekend"}
2026-12-12T02:45:03.550859-05:00   share_ext_0245      market_closed                                                                                                                                                                                                                                                                                                                                                                                             {"holiday_name": null, "reason": "weekend"}
2026-12-12T02:40:04.827450-05:00   share_ext_0240      market_closed                                                                                                                                                                                                                                                                                                                                                                                             {"holiday_name": null, "reason": "weekend"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261214223004)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261214223004)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261214223004)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261214223004)

</details>
