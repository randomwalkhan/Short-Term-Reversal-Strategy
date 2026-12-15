# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-15 09:40:05 EST`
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

- Cash: `$40,575.05`
- Equity: `$84,661.05`
- Realized PnL: `$71,042.05`
- Unrealized PnL: `$3,619.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode         instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
   KHC     option         option KHC270115C00025000       2026-12-14                   1    658     40467.0                 44086.0         0.62           0.67       24.43          24.3     last_price_stale                        NaN                unavailable                   False          3619.0                   8.94         92.86               14              0.55         30.52            3.13                  33.67               16200.0          911.0               0.08                      ok
```

## Today's Closed Trades (2026-12-15)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
  AMGN          100.00               18            0.77              2.56        473.73                31.64         0.605          pass              0.631             39.2                           0.257                0.97             -0.094                                 ok            True                  False
   ADP           94.44               18            0.71              1.52        307.75                20.55         0.555          pass              0.570             25.3                           0.184               -1.39             -0.178                                 ok            True                  False
  INTU           81.08               37            1.17              2.26        275.09                59.15         0.518          pass              0.343             27.3                           0.254               -0.33              0.080                                 ok            True                  False
  CTAS           90.91               22            0.79              1.23        220.03                19.02         0.509          pass              0.498             25.4                           0.213               -2.38             -0.103                                 ok            True                  False
  NVDA           62.86               35            0.77              0.67        123.33               126.11         0.786          pass              0.367             40.6                           0.397              -21.58             -2.471 downtrend_blocked_slope_and_streak           False                  False
  INSM           86.67               45            0.04              0.04        170.45                81.91         0.722          pass              0.621             57.1                           0.597               -0.28             -0.025                                 ok           False                  False
    ZS           82.22               45            0.07              0.13        253.65                98.78         0.657          pass              0.615             96.8                           0.631               -1.69             -0.893 downtrend_blocked_slope_and_streak           False                  False
   KHC           92.31               13            0.47              0.08         24.38                32.50         0.627          pass              0.455             14.8                           0.121               -0.51             -0.263                                 ok           False                  False
  DXCM           86.49               37            0.92              0.50         77.33                72.30         0.618          pass              0.497             27.6                           0.209               -9.42             -0.458            downtrend_blocked_slope           False                  False
  CRWD           81.58               38            0.84              1.33        226.77                88.14         0.606          pass              0.482             64.1                           0.376               -3.23             -1.006 downtrend_blocked_slope_and_streak           False                  False
  COST           66.67                3            0.67              4.88       1034.47                16.82         0.597          pass              0.073              4.5                           0.059               -4.41             -0.584 downtrend_blocked_slope_and_streak           False                  False
  MSTR           67.65               34            2.18              0.90         58.66               106.74         0.590          pass              0.343             41.4                           0.259              -32.36             -3.442 downtrend_blocked_slope_and_streak           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                  detail
2026-12-15T00:00:06.440554-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                               {'saved': 91, 'empty': 2}
2026-12-14T15:01:14.603850-05:00       entry_1500              entry {"allocated_cash": 40467.0, "asset_type": "option", "contract_symbol": "KHC270115C00025000", "contracts": 658, "early_entry_score": 0.609, "entry_mode": "regular", "entry_option_price": 0.615, "execution_mode": "option", "matched_signals": 14, "option_liquidity_status": "ok", "option_open_interest": 16200.0, "option_spread_pct": 8.13, "option_volume": 911.0, "success_rate": 92.86, "ticker": "KHC", "timing_score": 0.599}
2026-12-14T15:01:14.603850-05:00       entry_1500     timing_overlay                                                                                                                                                                                                                                                                                                                            {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-14", "training_samples": 6085, "window": 5}
2026-12-14T12:01:04.932225-05:00      manage_1200               exit                                                                                                                                                                                                                                                    {"asset_type": "option", "contract_symbol": "CRWD270115C00232500", "fill_price": 16.3125, "pnl": -4168.75, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "CRWD"}
2026-12-14T11:25:27.414120-05:00 early_entry_1125 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-14T10:36:06.534824-05:00 early_entry_1035 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-14T03:00:43.048893-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                               {'saved': 91, 'empty': 2}
2026-12-12T02:55:06.120373-05:00   share_ext_0255      market_closed                                                                                                                                                                                                                                                                                                                                                                                             {"holiday_name": null, "reason": "weekend"}
2026-12-12T02:50:05.673983-05:00   share_ext_0250      market_closed                                                                                                                                                                                                                                                                                                                                                                                             {"holiday_name": null, "reason": "weekend"}
2026-12-12T02:45:03.550859-05:00   share_ext_0245      market_closed                                                                                                                                                                                                                                                                                                                                                                                             {"holiday_name": null, "reason": "weekend"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261215094005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261215094005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261215094005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261215094005)

</details>
