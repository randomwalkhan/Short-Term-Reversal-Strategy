# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-11-30 10:00:04 EST`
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
  IDXX           95.65               23            1.36              6.84        716.30                78.75         0.706          pass              0.557              0.0                           0.198                0.74              0.235                  ok            True                  False
  AMGN           83.33               12            1.23              4.08        472.33                33.46         0.588          pass              0.193             10.7                           0.185                1.14              0.402                  ok            True                  False
   MAR          100.00               22            0.57              1.68        420.29                25.65         0.565          pass              0.705             56.3                           0.445               -0.90             -0.151                  ok            True                  False
   PEP           81.82               11            1.60              1.62        143.91                27.17         0.562          pass              0.124              4.1                           0.166               -2.17             -0.091                  ok            True                  False
  TMUS           84.21               19            0.92              1.09        169.72                35.00         0.556          pass              0.378             50.0                           0.482               -0.08              0.075                  ok            True                  False
  ROST           90.62               32            0.77              1.22        223.69                44.03         0.545          pass              0.611             42.1                           0.467               -3.97             -0.153                  ok            True                  False
 CMCSA           90.00               10            1.90              0.35         25.93                29.45         0.542          pass              0.423             34.0                           0.469                1.69              0.193                  ok            True                  False
  AAPL           96.43               28            0.55              1.37        357.95                28.22         0.540          pass              0.578              1.3                           0.111                0.09              0.099                  ok            True                  False
  DASH           80.65               31            2.07              2.43        166.86                65.61         0.525          pass              0.255             14.9                           0.180               -4.13             -0.258                  ok            True                  False
   HON           90.91               33            0.52              0.84        228.12                37.97         0.524          pass              0.565             22.9                           0.274                2.17              0.379                  ok            True                  False
  PCAR           80.00               20            1.43              1.10        109.50                30.33         0.515          pass              0.157             13.0                           0.191                1.63              0.346                  ok            True                  False
  REGN           83.33               30            0.92              6.41        989.39                56.74         0.512          pass              0.325             17.2                           0.232                2.99              0.456                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                detail
2026-11-30T10:00:04.632985-05:00 early_entry_1000      early_entry_shadow                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-11-30T09:20:05.805510-05:00     data_refresh            data_refresh                                                                                                                                                                                                                                             {'saved': 91, 'empty': 2}
2026-11-27T15:10:05.760522-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                       {"reason": "already_processed"}
2026-11-27T15:05:06.271487-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                       {"reason": "already_processed"}
2026-11-27T15:00:04.764303-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                       {"reason": "already_processed"}
2026-11-27T14:55:06.245500-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                       {"reason": "already_processed"}
2026-11-27T14:50:03.601572-05:00       entry_1500           entry_skipped                                                                                                                                                                                                                {"reason": "no_trade_after_option_and_timing_filters"}
2026-11-27T14:50:03.601572-05:00       entry_1500 entry_candidate_skipped                            {"early_entry_score": 0.554, "option_liquidity_status": "low_volume", "option_open_interest": 1396.0, "option_spread_pct": 6.74, "option_volume": 2.0, "reason": "no_trade_low_option_liquidity", "ticker": "MDLZ", "timing_score": 0.557}
2026-11-27T14:50:03.601572-05:00       entry_1500 entry_candidate_skipped {"early_entry_score": 0.552, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 0.0, "option_spread_pct": 17.65, "option_volume": 1.0, "reason": "no_trade_low_option_liquidity", "ticker": "KDP", "timing_score": 0.578}
2026-11-27T14:50:03.601572-05:00       entry_1500          timing_overlay                                                                                                                                                          {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-11-27", "training_samples": 6212, "window": 5}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261130100004)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261130100004)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261130100004)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261130100004)

</details>
