# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-04 10:00:04 EST`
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
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
   TXN           81.82               11            2.82              5.81        292.14                88.12         0.651          pass              0.236             38.5                           0.471                0.20              0.639                  ok            True                  False
    ZS           80.00               35            1.23              2.61        301.63                96.13         0.622          pass              0.396             55.8                           0.380               45.36              4.003                  ok            True                  False
    MU           83.33               12            6.12             32.63        747.12               140.27         0.607          pass              0.193              9.9                           0.182                3.48              1.497                  ok            True                  False
  ABNB           90.32               31            1.00              1.27        181.63                54.05         0.576          pass              0.579             35.2                           0.242                4.38              0.741                  ok            True                  False
  CRWD           84.62               39            1.03              1.95        270.78                87.35         0.561          pass              0.590             72.5                           0.432               10.42              1.721                  ok            True                  False
  NXPI           83.33               12            3.45              6.92        283.85                72.35         0.534          pass              0.243             29.3                           0.310               10.00              1.508                  ok            True                  False
  AMZN           80.00               20            1.59              2.88        257.55                40.37         0.529          pass              0.210             30.2                           0.257               -1.05              0.322                  ok            True                  False
   APP           86.96               23            2.50              7.03        397.82               117.82         0.525          pass              0.419             31.5                           0.216                3.11              1.262                  ok            True                  False
   WDC           82.35               17            5.65             13.04        324.02               124.44         0.513          pass              0.208             15.8                           0.330                4.78              1.818                  ok            True                  False
  ODFL           95.24               21            1.38              1.78        184.67                37.34         0.500          pass              0.600             25.7                           0.249                5.37              0.947                  ok            True                  False
   ADI           75.00               12            3.13              8.01        362.46               108.26         0.705          pass              0.183             33.2                           0.452               -6.09              0.064                  ok           False                  False
  UPRO           73.33               15            2.87              2.57        126.60                93.65         0.640          pass              0.173             25.3                           0.201                5.21              1.306                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                                                                                                                                                                               detail
2026-12-04T10:00:04.918854-05:00 early_entry_1000      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T09:50:05.940055-05:00      manage_1000                    exit                                                                                                                                                                                                                                            {"asset_type": "option", "contract_symbol": "AMGN270115C00480000", "fill_price": 23.625, "pnl": 10062.5, "reason": "take_profit_day1_hit_at_scan", "return_pct": 22.73, "ticker": "AMGN"}
2026-12-04T00:00:05.804720-05:00     data_refresh            data_refresh                                                                                                                                                                                                                                                                                                                                                                                                            {'saved': 91, 'empty': 2}
2026-12-03T15:10:04.725813-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "already_processed"}
2026-12-03T15:05:06.512504-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "already_processed"}
2026-12-03T15:00:05.002086-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "already_processed"}
2026-12-03T14:55:05.741920-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "already_processed"}
2026-12-03T14:50:04.681630-05:00       entry_1500                   entry {"allocated_cash": 44275.0, "asset_type": "option", "contract_symbol": "AMGN270115C00480000", "contracts": 23, "early_entry_score": 0.61, "entry_mode": "regular", "entry_option_price": 19.25, "execution_mode": "option", "matched_signals": 14, "option_liquidity_status": "ok", "option_open_interest": 927.0, "option_spread_pct": 7.79, "option_volume": 68.0, "success_rate": 100.0, "ticker": "AMGN", "timing_score": 0.611}
2026-12-03T14:50:04.681630-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                               {"early_entry_score": 0.548, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 2.0, "option_spread_pct": 28.17, "option_volume": 1.0, "reason": "no_trade_low_option_liquidity", "ticker": "UPRO", "timing_score": 0.721}
2026-12-03T14:50:04.681630-05:00       entry_1500          timing_overlay                                                                                                                                                                                                                                                                                                                         {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-03", "training_samples": 6196, "window": 5}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261204100004)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261204100004)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261204100004)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261204100004)

</details>
