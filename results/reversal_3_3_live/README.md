# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-14 14:16:19 EST`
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
   KHC           90.00               10            0.83              0.14         24.51                33.67         0.603          pass              0.443             38.8                           0.481               -2.35             -0.140                                 ok            True                  False
   ADP          100.00               12            1.14              2.49        310.23                20.35         0.579          pass              0.489              5.8                           0.122               -1.76             -0.036                                 ok            True                  False
  FTNT           80.77               26            1.85              2.25        172.15                74.36         0.545          pass              0.239             19.1                           0.338               17.64              1.925                                 ok            True                  False
  PANW           80.65               31            1.88              5.78        437.34                77.43         0.542          pass              0.340             42.8                           0.247                6.83              0.876                                 ok            True                  False
  INTU           82.05               39            0.68              1.32        276.92                59.37         0.539          pass              0.355             17.8                           0.243                1.87              0.260                                 ok            True                  False
   APP           90.48               21            2.68              8.43        444.92                71.04         0.534          pass              0.535             42.9                           0.382                6.75              0.829                                 ok            True                  False
  CTAS           90.48               21            0.84              1.31        222.53                18.66         0.513          pass              0.445             13.5                           0.235               -2.03             -0.108                                 ok            True                  False
  ALNY           83.78               37            0.88              1.06        170.51                55.57         0.501          pass              0.454             41.0                           0.544                4.19              0.503                                 ok            True                  False
  ABNB           88.46               26            1.33              1.76        188.85                36.27         0.501          pass              0.417             11.6                           0.325                5.04              0.417                                 ok            True                  False
   HON           93.55               31            0.69              1.11        227.29                30.46         0.500          pass              0.670             39.7                           0.282               -0.88             -0.259                                 ok            True                  False
  SOXL           63.64               33            1.99              0.47         33.53               270.20         0.934          pass              0.447             66.8                           0.477              -16.52             -3.445            downtrend_blocked_slope           False                  False
  NVDA           63.64               33            1.01              0.90        127.14               125.97         0.780          pass              0.396             54.8                           0.576              -17.11             -2.400 downtrend_blocked_slope_and_streak           False                  False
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

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261214141619)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261214141619)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261214141619)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261214141619)

</details>
