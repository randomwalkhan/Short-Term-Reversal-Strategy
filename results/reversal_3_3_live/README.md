# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-11-30 10:05:06 EST`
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

- Cash: `$103,969.80`
- Equity: `$103,969.80`
- Realized PnL: `$93,969.80`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-11-30)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  IDXX           95.83               24            1.24              6.26        716.55                78.75         0.706          pass              0.591              9.1                           0.156                0.86              0.241                  ok            True                  False
  AMGN           86.67               15            1.03              3.40        472.62                33.46         0.585          pass              0.346             25.5                           0.186                1.34              0.411                  ok            True                  False
  QCOM           81.82               33            1.10              1.38        178.68                85.22         0.582          pass              0.418             52.6                           0.392                2.80              0.459                  ok            True                  False
  MDLZ          100.00               10            1.51              0.72         67.46                23.81         0.564          pass              0.489             10.9                           0.207               -1.18              0.021                  ok            True                  False
   PEP           80.00               10            1.75              1.77        143.84                27.17         0.556          pass              0.066              3.6                           0.167               -2.31             -0.097                  ok            True                  False
   HON           88.46               26            0.80              1.27        227.93                37.97         0.547          pass              0.387              0.0                           0.177                1.89              0.366                  ok            True                  False
  ROST           90.32               31            0.87              1.37        223.62                44.03         0.545          pass              0.575             35.0                           0.351               -4.07             -0.158                  ok            True                  False
  AAPL           96.43               28            0.56              1.41        357.93                28.22         0.538          pass              0.598              8.2                           0.115                0.07              0.098                  ok            True                  False
  GEHC           80.00               25            1.19              0.71         84.32                33.91         0.519          pass              0.232             26.5                           0.225                0.71              0.122                  ok            True                  False
  REGN           83.87               31            0.90              6.26        989.46                56.74         0.507          pass              0.351             19.0                           0.195                3.01              0.457                  ok            True                  False
   EXC           82.35               17            1.16              0.38         46.50                15.86         0.507          pass              0.168              2.7                           0.160               -0.28              0.062                  ok            True                  False
   ROP           84.00               25            1.07              3.62        482.90                31.22         0.503          pass              0.373             38.7                           0.495               -0.15              0.075                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                detail
2026-11-30T10:05:06.635246-05:00 early_entry_1005      early_entry_shadow                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-11-30T10:00:04.632985-05:00 early_entry_1000      early_entry_shadow                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-11-30T09:20:05.805510-05:00     data_refresh            data_refresh                                                                                                                                                                                                                                             {'saved': 91, 'empty': 2}
2026-11-27T15:10:05.760522-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                       {"reason": "already_processed"}
2026-11-27T15:05:06.271487-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                       {"reason": "already_processed"}
2026-11-27T15:00:04.764303-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                       {"reason": "already_processed"}
2026-11-27T14:55:06.245500-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                       {"reason": "already_processed"}
2026-11-27T14:50:03.601572-05:00       entry_1500           entry_skipped                                                                                                                                                                                                                {"reason": "no_trade_after_option_and_timing_filters"}
2026-11-27T14:50:03.601572-05:00       entry_1500 entry_candidate_skipped                            {"early_entry_score": 0.554, "option_liquidity_status": "low_volume", "option_open_interest": 1396.0, "option_spread_pct": 6.74, "option_volume": 2.0, "reason": "no_trade_low_option_liquidity", "ticker": "MDLZ", "timing_score": 0.557}
2026-11-27T14:50:03.601572-05:00       entry_1500 entry_candidate_skipped {"early_entry_score": 0.552, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 0.0, "option_spread_pct": 17.65, "option_volume": 1.0, "reason": "no_trade_low_option_liquidity", "ticker": "KDP", "timing_score": 0.578}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261130100506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261130100506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261130100506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261130100506)

</details>
