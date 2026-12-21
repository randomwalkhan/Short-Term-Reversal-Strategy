# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-21 10:10:05 EST`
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

- Cash: `$69,879.90`
- Equity: `$69,879.90`
- Realized PnL: `$59,879.90`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-21)

```text
ticker asset_type execution_mode        instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price      pnl  return_pct           exit_reason
    MU     option         option MU270129C00800000      5          2026-12-18         2026-12-21       65.425     58.8825 -3271.25       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
   ADI           88.89               18            1.97              5.07        364.98               102.76         0.760          pass              0.396              9.8                           0.203                6.09              0.720                  ok            True                  False
   TXN           85.00               20            2.04              4.28        298.06                85.65         0.670          pass              0.317             16.7                           0.244                7.10              0.638                  ok            True                  False
  NXPI           80.00               15            2.68              5.13        271.39                79.05         0.637          pass              0.145             16.1                           0.202                3.51              0.507                  ok            True                  False
   WDC           80.49               41            1.17              2.98        363.82               109.36         0.615          pass              0.412             45.8                           0.321               20.75              2.416                  ok            True                  False
  AMGN          100.00               25            0.58              1.92        474.72                29.81         0.557          pass              0.703             49.2                           0.449               -1.76             -0.214                  ok            True                  False
  CHTR           96.97               33            1.69              2.17        182.98                65.47         0.537          pass              0.607              0.0                           0.197               12.99              0.494                  ok            True                  False
  PANW           80.00               35            1.20              4.11        485.69                69.75         0.535          pass              0.224              1.2                           0.021                5.81              0.506                  ok            True                  False
  VRSK           91.30               23            1.08              1.57        206.24                28.33         0.502          pass              0.456              5.9                           0.269                1.32             -0.092                  ok            True                  False
  SOXL           57.69               26            7.68              2.43         44.23               284.77         0.786          pass              0.231             15.2                           0.199               25.28              3.017                  ok           False                  False
  DRAM           66.67               33            1.33              0.39         41.79               119.20         0.692          pass              0.296             24.3                           0.268                4.65              0.581                  ok           False                  False
  MPWR           64.00               25            2.47             26.54       1526.30               117.48         0.679          pass              0.224             18.8                           0.223               14.72              1.651                  ok           False                  False
  MCHP           68.42               19            2.42              1.09         64.04                86.35         0.647          pass              0.170             15.2                           0.232                3.95              0.666                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                           detail
2026-12-21T10:10:05.220089-05:00 early_entry_1010 early_entry_shadow                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T10:05:06.402429-05:00 early_entry_1005 early_entry_shadow                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T10:00:05.420634-05:00 early_entry_1000 early_entry_shadow                                                                                                            {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-21T09:50:05.567289-05:00      manage_1000               exit {"asset_type": "option", "contract_symbol": "MU270129C00800000", "fill_price": 58.8825, "pnl": -3271.25, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "MU"}
2026-12-21T03:00:06.114976-05:00     data_refresh       data_refresh                                                                                                                                                        {'saved': 91, 'empty': 2}
2026-12-19T02:55:06.459049-05:00   share_ext_0255      market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:50:06.882605-05:00   share_ext_0250      market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:45:05.958116-05:00   share_ext_0245      market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:40:01.720956-05:00   share_ext_0240      market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:35:06.859276-05:00   share_ext_0235      market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261221101005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261221101005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261221101005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261221101005)

</details>
