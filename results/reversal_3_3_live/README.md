# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-02 10:35:04 EST`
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

- Cash: `$93,945.80`
- Equity: `$93,945.80`
- Realized PnL: `$83,945.80`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-02)

```text
ticker asset_type execution_mode          instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct           exit_reason
  PANW     option         option PANW270115C00400000     16          2026-12-01         2026-12-02       30.525     27.4725 -4884.0       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
   APP           86.67               30            1.89              5.67        425.39               118.00         0.744          pass              0.451             21.9                           0.172                5.21              1.026                  ok            True                  False
  QCOM           80.77               26            1.97              2.35        169.66                75.42         0.602          pass              0.274             29.0                           0.269                0.38              0.742                  ok            True                  False
  NXPI           82.35               17            2.34              4.43        268.37                65.51         0.600          pass              0.258             29.5                           0.280                4.53              0.600                  ok            True                  False
  PANW           84.21               38            0.82              2.28        396.59                74.71         0.571          pass              0.568             70.7                           0.421               27.49              2.102                  ok            True                  False
  CDNS           80.00               15            2.68              5.85        309.62                56.99         0.569          pass              0.146             18.6                           0.224               -1.04              0.156                  ok            True                  False
  SOXL           63.16               19            8.88              2.84         44.45               318.02         0.925          pass              0.226             24.5                           0.263              -15.19             -1.356                  ok           False                  False
  DRAM           62.50               32            1.45              0.43         42.69               137.77         0.801          pass              0.415             62.9                           0.317                8.55              0.976                  ok           False                  False
  NVDA           76.92               13            3.54              3.88        154.76               128.46         0.785          pass              0.168             23.1                           0.283               -2.95              0.358                  ok           False                  False
   ADI           70.00               10            2.99              7.73        365.88               106.65         0.751          pass              0.136             20.4                           0.241               -6.65             -0.752                  ok           False                  False
   WDC           73.17               41            0.70              1.66        336.51               126.23         0.744          pass              0.531             85.4                           0.423               18.18              1.675                  ok           False                  False
  UPRO           79.41               34            0.63              0.57        127.58                95.76         0.733          pass              0.400             55.5                           0.283                0.37              0.482                  ok           False                  False
  MPWR           50.00               14            4.00             39.96       1408.64               126.99         0.707          pass              0.163             22.0                           0.154                3.89              0.607                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                              detail
2026-12-02T10:35:04.222199-05:00 early_entry_1035 early_entry_shadow                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T10:30:06.467677-05:00 early_entry_1030 early_entry_shadow                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T10:25:05.884955-05:00 early_entry_1025 early_entry_shadow                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T10:20:04.451306-05:00 early_entry_1020 early_entry_shadow                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T10:15:05.402305-05:00 early_entry_1015 early_entry_shadow                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T10:10:04.309925-05:00 early_entry_1010 early_entry_shadow                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T10:05:05.425570-05:00 early_entry_1005 early_entry_shadow                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T10:00:04.306135-05:00 early_entry_1000 early_entry_shadow                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T09:55:06.384124-05:00      manage_1000               exit {"asset_type": "option", "contract_symbol": "PANW270115C00400000", "fill_price": 27.4725, "pnl": -4884.0, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "PANW"}
2026-12-02T00:00:02.220932-05:00     data_refresh       data_refresh                                                                                                                                                           {'saved': 91, 'empty': 2}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261202103504)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261202103504)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261202103504)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261202103504)

</details>
