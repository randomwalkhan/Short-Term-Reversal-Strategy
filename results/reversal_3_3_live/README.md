# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-04 09:50:05 EST`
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
   ADI           81.82               11            3.32              8.51        362.24               108.26         0.706          pass              0.213             29.1                           0.525               -6.28              0.055                      ok            True                  False
   TXN           81.82               11            2.80              5.76        292.16                88.12         0.653          pass              0.238             39.0                           0.596                0.23              0.640                      ok            True                  False
    ZS           82.50               40            0.89              1.88        301.94                96.13         0.613          pass              0.532             68.1                           0.439               45.87              4.019                      ok            True                  False
    MU           80.00               10            6.29             33.53        746.73               140.27         0.606          pass              0.083              7.4                           0.234                3.30              1.489                      ok            True                  False
  ABNB           88.00               25            1.48              1.89        181.37                54.05         0.583          pass              0.382              3.4                           0.197                3.87              0.719                      ok            True                  False
  NXPI           84.62               13            2.98              5.98        284.26                72.35         0.556          pass              0.315             38.9                           0.508               10.53              1.530                      ok            True                  False
  CRWD           84.62               39            1.14              2.17        270.69                87.35         0.554          pass              0.580             69.4                           0.419               10.29              1.716                      ok            True                  False
   APP           87.50               24            2.27              6.36        398.10               117.82         0.533          pass              0.461             38.0                           0.255                3.36              1.273                      ok            True                  False
  AMZN           80.95               21            1.50              2.72        257.61                40.37         0.529          pass              0.253             34.0                           0.291               -0.96              0.326                      ok            True                  False
  UPRO           66.67               12            3.51              3.14        126.47                93.65         0.615          pass              0.107             10.8                           0.137                4.61              1.280                      ok           False                  False
  DRAM           88.89                9            6.39              1.99         43.72               138.07         0.611          pass              0.353             18.3                           0.269                8.56              2.056                      ok           False                  False
  DXCM           87.50               32            1.06              0.53         71.31                73.35         0.609          pass              0.556             49.5                           0.340              -11.73             -0.877 downtrend_blocked_slope           False                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        detail
2026-12-04T09:50:05.940055-05:00      manage_1000                    exit                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {"asset_type": "option", "contract_symbol": "AMGN270115C00480000", "fill_price": 23.625, "pnl": 10062.5, "reason": "take_profit_day1_hit_at_scan", "return_pct": 22.73, "ticker": "AMGN"}
2026-12-04T00:00:05.804720-05:00     data_refresh            data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     {'saved': 91, 'empty': 2}
2026-12-03T15:10:04.725813-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "already_processed"}
2026-12-03T15:05:06.512504-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "already_processed"}
2026-12-03T15:00:05.002086-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "already_processed"}
2026-12-03T14:55:05.741920-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               {"reason": "already_processed"}
2026-12-03T14:50:04.681630-05:00       entry_1500                   entry                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          {"allocated_cash": 44275.0, "asset_type": "option", "contract_symbol": "AMGN270115C00480000", "contracts": 23, "early_entry_score": 0.61, "entry_mode": "regular", "entry_option_price": 19.25, "execution_mode": "option", "matched_signals": 14, "option_liquidity_status": "ok", "option_open_interest": 927.0, "option_spread_pct": 7.79, "option_volume": 68.0, "success_rate": 100.0, "ticker": "AMGN", "timing_score": 0.611}
2026-12-03T14:50:04.681630-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        {"early_entry_score": 0.548, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 2.0, "option_spread_pct": 28.17, "option_volume": 1.0, "reason": "no_trade_low_option_liquidity", "ticker": "UPRO", "timing_score": 0.721}
2026-12-03T14:50:04.681630-05:00       entry_1500          timing_overlay                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-03", "training_samples": 6196, "window": 5}
2026-12-03T12:00:04.593328-05:00 early_entry_1200      early_entry_shadow {"contract_symbol": "GEHC270115C00085000", "current_drop_pct": 0.74, "early_entry_score": 0.787, "early_reclaim_pct": 68.5, "entry_ask": 2.3, "entry_bid": 2.1, "entry_mode": "early", "entry_option_price": 2.2, "hypothetical_budget": 44770.9, "hypothetical_contracts": 203, "matched_signals": 34, "option_liquidity_status": "ok", "option_open_interest": 1066.0, "option_spread_pct": 9.09, "option_volume": 21.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.705, "shadow_only": true, "success_rate": 94.12, "ticker": "GEHC", "timing_score": 0.447, "top_candidates": [{"current_drop_pct": 0.74, "early_entry_score": 0.787, "early_reclaim_pct": 68.5, "matched_signals": 34, "recovery_stability_score": 0.705, "success_rate": 94.12, "ticker": "GEHC", "timing_score": 0.447, "trend_health_status": "ok"}, {"current_drop_pct": 0.8, "early_entry_score": 0.697, "early_reclaim_pct": 72.5, "matched_signals": 44, "recovery_stability_score": 0.637, "success_rate": 88.64, "ticker": "DASH", "timing_score": 0.489, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261204095005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261204095005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261204095005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261204095005)

</details>
