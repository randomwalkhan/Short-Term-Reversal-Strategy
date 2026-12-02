# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-02 10:25:05 EST`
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
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day     trend_health_status  call_candidate  early_entry_candidate
   APP           89.29               28            2.16              6.45        425.05               118.00         0.743          pass              0.475             11.1                           0.121                4.93              1.014                      ok            True                  False
  QCOM           82.35               17            2.66              3.18        169.31                75.42         0.619          pass              0.183              4.0                           0.210               -0.32              0.710                      ok            True                  False
  NXPI           81.82               11            3.32              6.29        267.57                65.51         0.579          pass              0.113              0.0                           0.183                3.48              0.554                      ok            True                  False
  PANW           85.00               40            0.51              1.43        396.96                74.71         0.578          pass              0.636             81.6                           0.718               27.88              2.116                      ok            True                  False
  TTWO           90.00               30            1.08              1.81        240.00                61.08         0.566          pass              0.569             37.4                           0.348               16.80              1.687                      ok            True                  False
  SNPS           80.00               10            3.60             10.99        431.21                53.96         0.535          pass              0.070              5.6                           0.175               -3.51             -0.110                      ok            True                  False
  SOXL           61.54               13           11.29              3.61         44.12               318.02         0.886          pass              0.115              2.0                           0.171              -17.43             -1.478                      ok           False                  False
  DRAM           55.56               27            1.98              0.60         42.62               137.77         0.795          pass              0.340             49.1                           0.300                7.96              0.951                      ok           False                  False
    MU           66.67               36            0.85              4.35        729.72               141.08         0.790          pass              0.488             78.5                           0.401                1.82              0.221                      ok           False                  False
  NVDA           77.78                9            4.58              5.02        154.27               128.46         0.759          pass              0.076              0.0                           0.177               -3.99              0.308                      ok           False                  False
   STX           70.00               40            0.60              2.51        592.58               126.69         0.744          pass              0.537             87.5                           0.492               16.98              1.546                      ok           False                  False
   ADI           77.78                9            3.56              9.21        365.24               106.65         0.736          pass              0.081              2.3                           0.179               -7.20             -0.779 downtrend_blocked_slope           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                              detail
2026-12-02T10:25:05.884955-05:00 early_entry_1025 early_entry_shadow                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T10:20:04.451306-05:00 early_entry_1020 early_entry_shadow                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T10:15:05.402305-05:00 early_entry_1015 early_entry_shadow                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T10:10:04.309925-05:00 early_entry_1010 early_entry_shadow                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T10:05:05.425570-05:00 early_entry_1005 early_entry_shadow                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T10:00:04.306135-05:00 early_entry_1000 early_entry_shadow                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T09:55:06.384124-05:00      manage_1000               exit {"asset_type": "option", "contract_symbol": "PANW270115C00400000", "fill_price": 27.4725, "pnl": -4884.0, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "PANW"}
2026-12-02T00:00:02.220932-05:00     data_refresh       data_refresh                                                                                                                                                           {'saved': 91, 'empty': 2}
2026-12-01T15:10:06.166605-05:00       entry_1500       slot_skipped                                                                                                                                                     {"reason": "already_processed"}
2026-12-01T15:05:05.584966-05:00       entry_1500       slot_skipped                                                                                                                                                     {"reason": "already_processed"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261202102505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261202102505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261202102505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261202102505)

</details>
