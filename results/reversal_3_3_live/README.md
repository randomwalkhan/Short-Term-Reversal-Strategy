# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-04 15:45:06 EST`
Last processed slot: `manual`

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

- Cash: `$94,654.30`
- Equity: `$94,654.30`
- Realized PnL: `$84,654.30`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-04)

```text
ticker asset_type execution_mode          instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct                  exit_reason
  AMGN     option         option AMGN270115C00480000     23          2026-12-03         2026-12-04        19.25      23.625 10062.5   22.727273 take_profit_day1_hit_at_scan
  QCOM     option         option QCOM270115C00170000     50          2026-12-04         2026-12-04         9.90       8.910 -4950.0  -10.000000        stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
   ADI           90.00               10            3.98             10.20        361.52               108.26         0.684          pass              0.380             15.0                           0.133               -6.92              0.024                  ok            True                  False
    ZS           80.00               35            1.24              2.62        301.62                96.13         0.613          pass              0.429             66.9                           0.689               45.35              4.003                  ok            True                  False
  ABNB           90.62               32            0.91              1.16        181.68                54.05         0.575          pass              0.624             45.6                           0.408                4.48              0.745                  ok            True                  False
  CRWD           84.62               39            0.89              1.69        270.90                87.35         0.569          pass              0.602             76.1                           0.699               10.57              1.727                  ok            True                  False
   APP           88.24               17            3.09              8.68        397.11               117.82         0.513          pass              0.455             45.7                           0.611                2.48              1.234                  ok            True                  False
   BKR           81.48               27            1.09              0.38         49.25                43.55         0.501          pass              0.354             50.2                           0.585                4.71              0.914                  ok            True                  False
    MU           58.33               24            3.94             21.01        752.10               140.27         0.628          pass              0.294             45.9                           0.452                5.89              1.602                  ok           False                  False
   TXN           85.71                7            4.07              8.40        291.03                88.12         0.607          pass              0.247             11.2                           0.163               -1.09              0.580                  ok           False                  False
  DRAM           55.00               20            5.06              1.58         43.89               138.07         0.585          pass              0.231             35.4                           0.455               10.11              2.120                  ok           False                  False
  UPRO           75.00                8            4.56              4.08        125.95                93.65         0.576          pass              0.109             17.1                           0.408                3.38              1.226                  ok           False                  False
  CSCO           80.00               40            0.06              0.05        109.04                63.07         0.563          pass              0.547             96.9                           0.734               15.09              1.619                  ok           False                  False
   AEP           93.75               16            0.48              0.43        130.11                17.24         0.563          pass              0.542             26.2                           0.394                3.77              0.386                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                                                                                                                                                                              detail
2026-12-04T15:40:05.105749-05:00      manage_1530                    exit                                                                                                                                                                                                                                                    {"asset_type": "option", "contract_symbol": "QCOM270115C00170000", "fill_price": 8.91, "pnl": -4950.0, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "QCOM"}
2026-12-04T15:10:05.191380-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-04T15:05:03.200501-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-04T15:00:06.261216-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-04T14:55:06.069193-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-04T14:50:05.000683-05:00       entry_1500                   entry {"allocated_cash": 49500.0, "asset_type": "option", "contract_symbol": "QCOM270115C00170000", "contracts": 50, "early_entry_score": 0.39, "entry_mode": "regular", "entry_option_price": 9.9, "execution_mode": "option", "matched_signals": 19, "option_liquidity_status": "ok", "option_open_interest": 4664.0, "option_spread_pct": 2.02, "option_volume": 106.0, "success_rate": 84.21, "ticker": "QCOM", "timing_score": 0.58}
2026-12-04T14:50:05.000683-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                                          {"early_entry_score": 0.157, "option_liquidity_status": "low_volume", "option_open_interest": 266.0, "option_spread_pct": 10.67, "option_volume": 12.0, "reason": "no_trade_low_option_liquidity", "ticker": "TXN", "timing_score": 0.636}
2026-12-04T14:50:05.000683-05:00       entry_1500          timing_overlay                                                                                                                                                                                                                                                                                                                        {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-04", "training_samples": 6187, "window": 5}
2026-12-04T12:00:06.182518-05:00 early_entry_1200      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T11:55:06.970204-05:00 early_entry_1155      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261204154506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261204154506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261204154506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261204154506)

</details>
