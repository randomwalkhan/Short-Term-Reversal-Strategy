# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-07 09:35:06 EST`
Last processed slot: `manage_0930`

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

## Today's Closed Trades (2026-12-07)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
   TXN           80.00               10            3.10              6.13        279.56                79.57         0.658          pass              0.102             12.0                           0.191                3.67              0.545                  ok            True                  False
  UPRO           82.14               28            1.33              1.13        121.38                80.83         0.657          pass              0.381             46.0                           0.500               14.09              1.081                  ok            True                  False
    ZS           80.95               21            2.31              4.81        294.88                87.88         0.625          pass              0.240             26.4                           0.266               48.89              3.798                  ok            True                  False
  QCOM           83.33               18            2.23              2.53        160.88                66.06         0.593          pass              0.233             10.6                           0.204                6.20              0.232                  ok            True                  False
  NXPI           86.96               23            1.96              3.69        267.02                70.15         0.579          pass              0.411             26.8                           0.232               11.98              1.389                  ok            True                  False
  PANW           84.21               38            0.87              2.85        465.39                75.37         0.571          pass              0.485             43.0                           0.289               34.73              3.404                  ok            True                  False
  CDNS           83.87               31            1.11              2.28        291.64                55.19         0.543          pass              0.424             42.0                           0.397                2.76              0.168                  ok            True                  False
   CEG           88.24               34            1.68              2.92        246.80                67.89         0.537          pass              0.523             29.9                           0.401                2.72              0.515                  ok            True                  False
  ALNY           81.82               33            1.35              1.67        175.97                58.42         0.515          pass              0.310             18.8                           0.257               21.19              1.533                  ok            True                  False
   ADI           76.92               13            2.85              6.97        346.00               100.98         0.732          pass              0.134             13.6                           0.211               -1.99              0.207                  ok           False                  False
  MPWR           63.16               19            3.41             32.02       1326.02               123.35         0.710          pass              0.188             19.0                           0.382               13.31              1.497                  ok           False                  False
  MCHP           75.00               16            2.61              1.14         62.01                86.66         0.621          pass              0.138             11.9                           0.160               10.70              1.189                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                                                                                                                                                                              detail
2026-12-07T09:20:06.480437-05:00     data_refresh            data_refresh                                                                                                                                                                                                                                                                                                                                                                                                           {'saved': 91, 'empty': 2}
2026-12-04T15:40:05.105749-05:00      manage_1530                    exit                                                                                                                                                                                                                                                    {"asset_type": "option", "contract_symbol": "QCOM270115C00170000", "fill_price": 8.91, "pnl": -4950.0, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "QCOM"}
2026-12-04T15:10:05.191380-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-04T15:05:03.200501-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-04T15:00:06.261216-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-04T14:55:06.069193-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-04T14:50:05.000683-05:00       entry_1500                   entry {"allocated_cash": 49500.0, "asset_type": "option", "contract_symbol": "QCOM270115C00170000", "contracts": 50, "early_entry_score": 0.39, "entry_mode": "regular", "entry_option_price": 9.9, "execution_mode": "option", "matched_signals": 19, "option_liquidity_status": "ok", "option_open_interest": 4664.0, "option_spread_pct": 2.02, "option_volume": 106.0, "success_rate": 84.21, "ticker": "QCOM", "timing_score": 0.58}
2026-12-04T14:50:05.000683-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                                          {"early_entry_score": 0.157, "option_liquidity_status": "low_volume", "option_open_interest": 266.0, "option_spread_pct": 10.67, "option_volume": 12.0, "reason": "no_trade_low_option_liquidity", "ticker": "TXN", "timing_score": 0.636}
2026-12-04T14:50:05.000683-05:00       entry_1500          timing_overlay                                                                                                                                                                                                                                                                                                                        {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-04", "training_samples": 6187, "window": 5}
2026-12-04T12:00:06.182518-05:00 early_entry_1200      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261207093506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261207093506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261207093506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261207093506)

</details>
