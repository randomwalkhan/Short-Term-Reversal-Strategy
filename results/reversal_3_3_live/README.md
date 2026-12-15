# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-15 10:25:04 EST`
Last processed slot: `manage_1030`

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

- Cash: `$76,995.35`
- Equity: `$76,995.35`
- Realized PnL: `$66,995.35`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-15)

```text
ticker asset_type execution_mode         instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct           exit_reason
   KHC     option         option KHC270115C00025000    658          2026-12-14         2026-12-15        0.615      0.5535 -4046.7       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
   PEP           90.91               11            0.66              0.64        138.54                22.93         0.606          pass              0.358              0.0                           0.177               -1.35             -0.232                                 ok            True                  False
  AMGN          100.00               17            0.88              2.91        473.58                31.64         0.604          pass              0.619             37.3                           0.407                0.87             -0.099                                 ok            True                  False
  REGN           95.83               24            0.99              7.17       1031.40                27.85         0.521          pass              0.598             17.5                           0.220                4.75              0.489                                 ok            True                  False
  INTU           80.00               35            1.27              2.46        275.01                59.15         0.516          pass              0.363             48.4                           0.588               -0.43              0.076                                 ok            True                  False
  CTAS           91.30               23            0.59              0.92        220.17                19.02         0.515          pass              0.578             46.2                           0.560               -2.19             -0.094                                 ok            True                  False
  VRSK           93.10               29            0.77              1.14        210.85                31.83         0.504          pass              0.695             56.2                           0.442                4.02              0.591                                 ok            True                  False
  ABNB           90.00               30            0.98              1.27        185.23                35.48         0.501          pass              0.471              7.1                           0.103               -0.31              0.186                                 ok            True                  False
  NVDA           60.00               25            1.88              1.63        122.92               126.11         0.770          pass              0.296             39.6                           0.298              -22.46             -2.523 downtrend_blocked_slope_and_streak           False                  False
  INSM           86.36               44            0.04              0.05        170.45                81.91         0.726          pass              0.610             55.9                           0.398               -0.29             -0.025                                 ok           False                  False
  LRCX           71.79               39            0.16              0.20        174.40                91.98         0.639          pass              0.527             89.9                           0.479              -15.77             -1.835            downtrend_blocked_slope           False                  False
  DXCM           86.49               37            0.80              0.43         77.35                72.30         0.620          pass              0.587             57.2                           0.613               -9.31             -0.453            downtrend_blocked_slope           False                  False
  AMAT           65.62               32            1.28              2.67        296.13                93.43         0.619          pass              0.352             48.0                           0.332              -15.08             -1.527            downtrend_blocked_slope           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                  detail
2026-12-15T10:25:04.488148-05:00 early_entry_1025 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T10:20:05.575328-05:00 early_entry_1020 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T10:15:06.163488-05:00 early_entry_1015 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T10:10:05.614392-05:00 early_entry_1010 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T10:05:05.488190-05:00 early_entry_1005 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T10:00:05.702239-05:00 early_entry_1000 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T10:00:05.702239-05:00      manage_1000               exit                                                                                                                                                                                                                                                        {"asset_type": "option", "contract_symbol": "KHC270115C00025000", "fill_price": 0.5535, "pnl": -4046.7, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "KHC"}
2026-12-15T00:00:06.440554-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                               {'saved': 91, 'empty': 2}
2026-12-14T15:01:14.603850-05:00       entry_1500              entry {"allocated_cash": 40467.0, "asset_type": "option", "contract_symbol": "KHC270115C00025000", "contracts": 658, "early_entry_score": 0.609, "entry_mode": "regular", "entry_option_price": 0.615, "execution_mode": "option", "matched_signals": 14, "option_liquidity_status": "ok", "option_open_interest": 16200.0, "option_spread_pct": 8.13, "option_volume": 911.0, "success_rate": 92.86, "ticker": "KHC", "timing_score": 0.599}
2026-12-14T15:01:14.603850-05:00       entry_1500     timing_overlay                                                                                                                                                                                                                                                                                                                            {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-14", "training_samples": 6085, "window": 5}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261215102504)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261215102504)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261215102504)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261215102504)

</details>
