# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-15 10:00:05 EST`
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
  AMGN          100.00               11            1.32              4.40        472.95                31.64         0.617          pass              0.471              0.8                           0.021                0.41             -0.119                                 ok            True                  False
  VRTX           94.29               35            0.78              2.88        528.27                41.25         0.521          pass              0.709             36.6                           0.261                1.09             -0.166                                 ok            True                  False
  CTAS           90.91               22            0.74              1.15        220.07                19.02         0.512          pass              0.520             32.6                           0.296               -2.33             -0.101                                 ok            True                  False
  NVDA           62.86               35            0.70              0.61        123.36               126.11         0.789          pass              0.383             45.9                           0.455              -21.52             -2.468 downtrend_blocked_slope_and_streak           False                  False
  DRAM           65.71               35            0.74              0.20         39.30               114.99         0.733          pass              0.322             27.5                           0.255               -8.82             -0.980            downtrend_blocked_slope           False                  False
  INSM           86.36               44            0.04              0.05        170.45                81.91         0.727          pass              0.603             53.6                           0.494               -0.28             -0.025                                 ok           False                  False
    ZS           77.78               36            1.08              1.91        252.89                98.78         0.649          pass              0.402             54.4                           0.436               -2.68             -0.939 downtrend_blocked_slope_and_streak           False                  False
  DXCM           78.26               23            1.66              0.90         77.15                72.30         0.647          pass              0.151              0.0                           0.150              -10.10             -0.492            downtrend_blocked_slope           False                  False
  AMAT           66.67               36            0.78              1.62        296.58                93.43         0.638          pass              0.285             16.0                           0.233              -14.64             -1.504            downtrend_blocked_slope           False                  False
   KHC          100.00                2            1.60              0.27         24.28                32.50         0.632          pass              0.488              8.2                           0.082               -1.68             -0.316            downtrend_blocked_slope           False                  False
  LRCX           71.05               38            0.66              0.80        174.15                91.98         0.621          pass              0.342             31.0                           0.285              -16.18             -1.857            downtrend_blocked_slope           False                  False
  COST           80.00                5            0.41              2.95       1035.30                16.82         0.618          pass              0.207             48.3                           0.452               -4.15             -0.572 downtrend_blocked_slope_and_streak           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                  detail
2026-12-15T10:00:05.702239-05:00 early_entry_1000 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T10:00:05.702239-05:00      manage_1000               exit                                                                                                                                                                                                                                                        {"asset_type": "option", "contract_symbol": "KHC270115C00025000", "fill_price": 0.5535, "pnl": -4046.7, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "KHC"}
2026-12-15T00:00:06.440554-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                               {'saved': 91, 'empty': 2}
2026-12-14T15:01:14.603850-05:00       entry_1500              entry {"allocated_cash": 40467.0, "asset_type": "option", "contract_symbol": "KHC270115C00025000", "contracts": 658, "early_entry_score": 0.609, "entry_mode": "regular", "entry_option_price": 0.615, "execution_mode": "option", "matched_signals": 14, "option_liquidity_status": "ok", "option_open_interest": 16200.0, "option_spread_pct": 8.13, "option_volume": 911.0, "success_rate": 92.86, "ticker": "KHC", "timing_score": 0.599}
2026-12-14T15:01:14.603850-05:00       entry_1500     timing_overlay                                                                                                                                                                                                                                                                                                                            {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-14", "training_samples": 6085, "window": 5}
2026-12-14T12:01:04.932225-05:00      manage_1200               exit                                                                                                                                                                                                                                                    {"asset_type": "option", "contract_symbol": "CRWD270115C00232500", "fill_price": 16.3125, "pnl": -4168.75, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "CRWD"}
2026-12-14T11:25:27.414120-05:00 early_entry_1125 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-14T10:36:06.534824-05:00 early_entry_1035 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-14T03:00:43.048893-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                               {'saved': 91, 'empty': 2}
2026-12-12T02:55:06.120373-05:00   share_ext_0255      market_closed                                                                                                                                                                                                                                                                                                                                                                                             {"holiday_name": null, "reason": "weekend"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261215100005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261215100005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261215100005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261215100005)

</details>
