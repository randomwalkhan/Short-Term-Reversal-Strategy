# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-14 12:01:04 EST`
Last processed slot: `manage_1200`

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
   KHC           91.67               12            0.69              0.12         24.52                33.67         0.603          pass              0.503             39.3                           0.266               -2.21             -0.133                                 ok            True                  False
   HON           92.59               27            0.79              1.26        227.22                30.46         0.520          pass              0.593             30.5                           0.333               -0.97             -0.263                                 ok            True                  False
  CTAS           91.67               24            0.58              0.90        222.70                18.66         0.514          pass              0.476              6.9                           0.129               -1.77             -0.096                                 ok            True                  False
  ABNB           90.00               30            0.96              1.27        189.06                36.27         0.501          pass              0.528             26.0                           0.279                5.43              0.434                                 ok            True                  False
  SOXL           65.71               35            1.19              0.28         33.61               270.20         0.950          pass              0.424             54.0                           0.313              -15.83             -3.408            downtrend_blocked_slope           False                  False
  NVDA           63.64               33            0.93              0.83        127.17               125.97         0.789          pass              0.338             35.2                           0.277              -17.05             -2.397 downtrend_blocked_slope_and_streak           False                  False
   ADI           91.30               23            1.44              3.40        337.15                97.65         0.767          pass              0.524             19.9                           0.208               -4.58             -0.826            downtrend_blocked_slope           False                  False
  MPWR           65.22               23            2.89             27.55       1349.40               109.09         0.664          pass              0.198             14.8                           0.191                0.46             -0.474                                 ok           False                  False
  NXPI           86.67               15            2.23              3.93        250.32                72.10         0.657          pass              0.295              6.1                           0.130               -4.03             -0.750            downtrend_blocked_slope           False                  False
   TXN           72.73               11            3.21              6.19        273.20                78.66         0.637          pass              0.072              0.6                           0.152               -6.13             -0.763            downtrend_blocked_slope           False                  False
  UPRO           76.47               34            0.50              0.38        110.00                81.28         0.629          pass              0.401             59.5                           0.357              -11.79             -1.660            downtrend_blocked_slope           False                  False
    ZS           82.22               45            0.22              0.39        257.81                98.36         0.628          pass              0.597             91.8                           0.386               -1.17             -0.283                                 ok           False                  False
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

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261214120104)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261214120104)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261214120104)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261214120104)

</details>
