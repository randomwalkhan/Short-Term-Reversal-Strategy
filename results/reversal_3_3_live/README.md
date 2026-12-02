# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-02 09:55:06 EST`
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
   ADI           88.89               27            1.39              3.58        367.65               106.65         0.767          pass              0.546             39.6                           0.438               -5.11             -0.678                  ok            True                  False
   TXN           90.91               22            1.42              2.93        293.74                87.32         0.726          pass              0.569             42.0                           0.335               -1.71             -0.006                  ok            True                  False
  NXPI           88.89               27            1.61              3.04        268.97                65.51         0.592          pass              0.530             40.1                           0.499                5.31              0.634                  ok            True                  False
  PANW           82.35               34            1.37              3.81        395.94                74.71         0.572          pass              0.433             51.0                           0.472               26.78              2.076                  ok            True                  False
  TTWO           90.00               30            1.05              1.78        240.02                61.08         0.569          pass              0.555             32.6                           0.221               16.82              1.688                  ok            True                  False
  META           80.56               36            0.51              2.33        646.97                49.43         0.536          pass              0.407             55.0                           0.318                4.16              0.759                  ok            True                  False
   LIN           91.67               24            0.72              2.63        522.62                20.95         0.510          pass              0.537             27.3                           0.226                0.95              0.348                  ok            True                  False
  SOXL           62.07               29            3.31              1.06         45.22               318.02         0.976          pass              0.434             69.9                           0.801              -10.01             -1.086                  ok           False                  False
  NVDA           70.59               17            2.89              3.16        155.06               128.46         0.795          pass              0.204             26.0                           0.388               -2.29              0.388                  ok           False                  False
  MRVL           80.49               41            0.36              0.39        153.50               131.74         0.765          pass              0.577             95.9                           0.965                2.94              0.616                  ok           False                  False
  MPWR           71.88               32            1.35             13.46       1420.00               126.99         0.761          pass              0.444             73.7                           0.719                6.77              0.731                  ok           False                  False
   APP           90.00               50            0.01              0.02        427.81               118.00         0.736          pass              0.839             99.7                           0.651                7.23              1.113                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et         slot              event_type                                                                                                                                                                                                                                                                                                                                                                                                                                   detail
2026-12-02T09:55:06.384124-05:00  manage_1000                    exit                                                                                                                                                                                                                                                      {"asset_type": "option", "contract_symbol": "PANW270115C00400000", "fill_price": 27.4725, "pnl": -4884.0, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "PANW"}
2026-12-02T00:00:02.220932-05:00 data_refresh            data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                {'saved': 91, 'empty': 2}
2026-12-01T15:10:06.166605-05:00   entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                          {"reason": "already_processed"}
2026-12-01T15:05:05.584966-05:00   entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                          {"reason": "already_processed"}
2026-12-01T15:00:05.127825-05:00   entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                          {"reason": "already_processed"}
2026-12-01T14:55:06.108772-05:00   entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                          {"reason": "already_processed"}
2026-12-01T14:50:06.640159-05:00   entry_1500                   entry {"allocated_cash": 48840.0, "asset_type": "option", "contract_symbol": "PANW270115C00400000", "contracts": 16, "early_entry_score": 0.484, "entry_mode": "regular", "entry_option_price": 30.525, "execution_mode": "option", "matched_signals": 34, "option_liquidity_status": "ok", "option_open_interest": 3064.0, "option_spread_pct": 3.11, "option_volume": 252.0, "success_rate": 82.35, "ticker": "PANW", "timing_score": 0.546}
2026-12-01T14:50:06.640159-05:00   entry_1500 entry_candidate_skipped                                                                                                                                                                                               {"early_entry_score": 0.305, "option_liquidity_status": "low_volume", "option_open_interest": 191.0, "option_spread_pct": 13.59, "option_volume": 1.0, "reason": "no_trade_low_option_liquidity", "ticker": "ROST", "timing_score": 0.571}
2026-12-01T14:50:06.640159-05:00   entry_1500 entry_candidate_skipped                                                                                                                                                                   {"early_entry_score": 0.199, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 12.0, "option_spread_pct": 17.39, "option_volume": 1.0, "reason": "no_trade_low_option_liquidity", "ticker": "TRI", "timing_score": 0.618}
2026-12-01T14:50:06.640159-05:00   entry_1500          timing_overlay                                                                                                                                                                                                                                                                                                                             {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-01", "training_samples": 6208, "window": 5}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261202095506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261202095506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261202095506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261202095506)

</details>
