# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-02 10:20:04 EST`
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
  NVDA           80.00               10            3.94              4.32        154.57               128.46         0.786          pass              0.099              6.8                           0.138               -3.35              0.339                  ok            True                  False
   APP           87.50               32            1.76              5.26        425.56               118.00         0.741          pass              0.503             27.5                           0.224                5.35              1.032                  ok            True                  False
  NXPI           85.71               14            2.55              4.83        268.20                65.51         0.614          pass              0.259              6.1                           0.230                4.30              0.590                  ok            True                  False
  QCOM           80.77               26            2.00              2.39        169.64                75.42         0.604          pass              0.222             11.4                           0.182                0.35              0.741                  ok            True                  False
  TTWO           91.18               34            0.85              1.44        240.16                61.08         0.556          pass              0.665             50.5                           0.397               17.06              1.697                  ok            True                  False
  META           80.65               31            0.99              4.48        646.05                49.43         0.539          pass              0.269             19.4                           0.217                3.67              0.738                  ok            True                  False
  SOXL           66.67               18            9.02              2.88         44.43               318.02         0.927          pass              0.200             17.9                           0.187              -15.33             -1.363                  ok           False                  False
  DRAM           62.50               32            1.22              0.37         42.72               137.77         0.810          pass              0.434             68.7                           0.415                8.81              0.987                  ok           False                  False
   ADI           72.73               11            2.91              7.52        365.97               106.65         0.757          pass              0.098              5.3                           0.221               -6.57             -0.748                  ok           False                  False
   WDC           74.42               43            0.41              0.96        336.81               126.23         0.750          pass              0.550             91.5                           0.535               18.54              1.688                  ok           False                  False
  UPRO           81.08               37            0.19              0.17        127.75                95.76         0.741          pass              0.543             86.5                           0.499                0.82              0.502                  ok           False                  False
  MPWR           56.25               16            3.67             36.66       1410.06               126.99         0.718          pass              0.197             28.5                           0.245                4.25              0.622                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                              detail
2026-12-02T10:20:04.451306-05:00 early_entry_1020 early_entry_shadow                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T10:15:05.402305-05:00 early_entry_1015 early_entry_shadow                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T10:10:04.309925-05:00 early_entry_1010 early_entry_shadow                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T10:05:05.425570-05:00 early_entry_1005 early_entry_shadow                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T10:00:04.306135-05:00 early_entry_1000 early_entry_shadow                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-02T09:55:06.384124-05:00      manage_1000               exit {"asset_type": "option", "contract_symbol": "PANW270115C00400000", "fill_price": 27.4725, "pnl": -4884.0, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "PANW"}
2026-12-02T00:00:02.220932-05:00     data_refresh       data_refresh                                                                                                                                                           {'saved': 91, 'empty': 2}
2026-12-01T15:10:06.166605-05:00       entry_1500       slot_skipped                                                                                                                                                     {"reason": "already_processed"}
2026-12-01T15:05:05.584966-05:00       entry_1500       slot_skipped                                                                                                                                                     {"reason": "already_processed"}
2026-12-01T15:00:05.127825-05:00       entry_1500       slot_skipped                                                                                                                                                     {"reason": "already_processed"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261202102004)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261202102004)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261202102004)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261202102004)

</details>
