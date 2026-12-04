# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-04 10:25:06 EST`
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

- Cash: `$99,604.30`
- Equity: `$99,604.30`
- Realized PnL: `$89,604.30`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-04)

```text
ticker asset_type execution_mode          instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct                  exit_reason
  AMGN     option         option AMGN270115C00480000     23          2026-12-03         2026-12-04        19.25      23.625 10062.5   22.727273 take_profit_day1_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day     trend_health_status  call_candidate  early_entry_candidate
   ADI           90.00               10            4.01             10.27        361.49               108.26         0.683          pass              0.378             14.4                           0.173               -6.95              0.023                      ok            True                  False
  CRWD           83.33               30            1.66              3.15        270.27                87.35         0.579          pass              0.447             55.5                           0.353                9.72              1.692                      ok            True                  False
    MU           80.00               10            6.95             37.03        745.23               140.27         0.564          pass              0.070              4.6                           0.115                2.57              1.457                      ok            True                  False
  AMZN           80.00               15            2.13              3.86        257.13                40.37         0.528          pass              0.106              6.5                           0.105               -1.59              0.297                      ok            True                  False
   APP           83.33               12            3.76             10.56        396.30               117.82         0.513          pass              0.183              9.7                           0.134                1.77              1.202                      ok            True                  False
   HON           93.33               30            0.69              1.14        236.83                36.92         0.510          pass              0.571             10.4                           0.165                8.19              1.012                      ok            True                  False
    ZS           76.67               30            1.67              3.55        301.23                96.13         0.621          pass              0.336             46.7                           0.364               44.71              3.983                      ok           False                  False
  DXCM           86.67               30            1.14              0.57         71.30                73.35         0.616          pass              0.510             45.8                           0.319              -11.80             -0.881 downtrend_blocked_slope           False                  False
   TXN           87.50                8            3.95              8.14        291.14                88.12         0.610          pass              0.303             14.0                           0.149               -0.96              0.586                      ok           False                  False
  UPRO           72.73               11            3.85              3.44        126.22                93.65         0.605          pass              0.091              8.0                           0.125                4.15              1.260                      ok           False                  False
  QCOM           72.73               11            2.91              3.45        167.55                73.82         0.575          pass              0.176             37.3                           0.471                1.86              0.632                      ok           False                  False
  CSCO           77.14               35            0.51              0.39        108.89                63.07         0.569          pass              0.450             75.5                           0.754               14.57              1.599                      ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 detail
2026-12-04T10:25:06.970518-05:00 early_entry_1025 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T10:20:04.202040-05:00 early_entry_1020 early_entry_shadow {"contract_symbol": "ODFL270115C00185000", "current_drop_pct": 0.5, "early_entry_score": 0.802, "early_reclaim_pct": 72.9, "entry_ask": 9.5, "entry_bid": 7.0, "entry_mode": "early", "entry_option_price": 8.25, "hypothetical_budget": 49802.15, "hypothetical_contracts": 60, "matched_signals": 34, "option_liquidity_status": "wide_spread", "option_open_interest": 455.0, "option_spread_pct": 30.3, "option_volume": 21.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.595, "shadow_only": true, "success_rate": 94.12, "ticker": "ODFL", "timing_score": 0.468, "top_candidates": [{"current_drop_pct": 0.5, "early_entry_score": 0.802, "early_reclaim_pct": 72.9, "matched_signals": 34, "recovery_stability_score": 0.595, "success_rate": 94.12, "ticker": "ODFL", "timing_score": 0.468, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-04T10:15:06.242091-05:00 early_entry_1015 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T10:10:04.904351-05:00 early_entry_1010 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T10:05:06.049751-05:00 early_entry_1005 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T10:00:04.918854-05:00 early_entry_1000 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T09:50:05.940055-05:00      manage_1000               exit                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              {"asset_type": "option", "contract_symbol": "AMGN270115C00480000", "fill_price": 23.625, "pnl": 10062.5, "reason": "take_profit_day1_hit_at_scan", "return_pct": 22.73, "ticker": "AMGN"}
2026-12-04T00:00:05.804720-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              {'saved': 91, 'empty': 2}
2026-12-03T15:10:04.725813-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        {"reason": "already_processed"}
2026-12-03T15:05:06.512504-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        {"reason": "already_processed"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261204102506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261204102506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261204102506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261204102506)

</details>
