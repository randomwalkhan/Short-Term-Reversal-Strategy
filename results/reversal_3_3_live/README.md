# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-14 13:20:06 EST`
Last processed slot: `manage_1330`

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

- Cash: `$81,042.05`
- Equity: `$81,042.05`
- Realized PnL: `$71,042.05`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-14)

```text
ticker asset_type execution_mode          instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price      pnl  return_pct           exit_reason
  CRWD     option         option CRWD270115C00232500     23          2026-12-11         2026-12-14       18.125     16.3125 -4168.75       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
  PANW           81.25               32            1.56              4.79        437.77                77.43         0.555          pass              0.393             52.5                           0.383                7.18              0.891                                 ok            True                  False
  INTU           82.05               39            0.54              1.04        277.04                59.37         0.548          pass              0.401             32.9                           0.205                2.02              0.266                                 ok            True                  False
  FTNT           80.77               26            1.84              2.23        172.15                74.36         0.546          pass              0.241             19.6                           0.249               17.66              1.926                                 ok            True                  False
   APP           90.00               20            2.86              8.97        444.69                71.04         0.530          pass              0.504             39.2                           0.602                6.56              0.821                                 ok            True                  False
  CTAS           91.30               23            0.68              1.06        222.63                18.66         0.511          pass              0.529             29.9                           0.392               -1.87             -0.101                                 ok            True                  False
  ALNY           83.33               36            0.94              1.13        170.48                55.57         0.505          pass              0.396             27.8                           0.294                4.13              0.501                                 ok            True                  False
   HON           93.55               31            0.66              1.06        227.31                30.46         0.502          pass              0.679             42.4                           0.468               -0.85             -0.258                                 ok            True                  False
  ABNB           88.00               25            1.41              1.88        188.81                36.27         0.502          pass              0.381              5.9                           0.244                4.95              0.413                                 ok            True                  False
  SOXL           62.07               29            4.49              1.06         33.28               270.20         0.890          pass              0.291             25.0                           0.291              -18.65             -3.563            downtrend_blocked_slope           False                  False
  NVDA           60.87               23            2.08              1.86        126.73               125.97         0.777          pass              0.186              7.2                           0.176              -18.01             -2.450 downtrend_blocked_slope_and_streak           False                  False
   ADI           87.50               16            2.24              5.31        336.33                97.65         0.753          pass              0.372             18.7                           0.295               -5.36             -0.864            downtrend_blocked_slope           False                  False
  DRAM           62.86               35            0.43              0.12         40.30               115.13         0.740          pass              0.475             78.1                           0.447               -1.84             -0.620            downtrend_blocked_slope           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                               detail
2026-12-14T12:01:04.932225-05:00      manage_1200               exit {"asset_type": "option", "contract_symbol": "CRWD270115C00232500", "fill_price": 16.3125, "pnl": -4168.75, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "CRWD"}
2026-12-14T11:25:27.414120-05:00 early_entry_1125 early_entry_shadow                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-14T10:36:06.534824-05:00 early_entry_1035 early_entry_shadow                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-14T03:00:43.048893-05:00     data_refresh       data_refresh                                                                                                                                                            {'saved': 91, 'empty': 2}
2026-12-12T02:55:06.120373-05:00   share_ext_0255      market_closed                                                                                                                                          {"holiday_name": null, "reason": "weekend"}
2026-12-12T02:50:05.673983-05:00   share_ext_0250      market_closed                                                                                                                                          {"holiday_name": null, "reason": "weekend"}
2026-12-12T02:45:03.550859-05:00   share_ext_0245      market_closed                                                                                                                                          {"holiday_name": null, "reason": "weekend"}
2026-12-12T02:40:04.827450-05:00   share_ext_0240      market_closed                                                                                                                                          {"holiday_name": null, "reason": "weekend"}
2026-12-12T02:35:06.739562-05:00   share_ext_0235      market_closed                                                                                                                                          {"holiday_name": null, "reason": "weekend"}
2026-12-12T02:30:05.579195-05:00   share_ext_0230      market_closed                                                                                                                                          {"holiday_name": null, "reason": "weekend"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261214132006)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261214132006)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261214132006)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261214132006)

</details>
