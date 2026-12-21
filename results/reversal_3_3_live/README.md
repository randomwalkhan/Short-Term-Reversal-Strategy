# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-21 09:50:05 EST`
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
   ADI           94.12               34            0.88              2.27        366.18               102.76         0.743          pass              0.676             21.8                           0.214                7.26              0.771                  ok            True                  False
   TXN           87.50               24            1.31              2.75        298.72                85.65         0.693          pass              0.439             25.3                           0.271                7.89              0.671                  ok            True                  False
  NXPI           88.00               25            1.43              2.73        272.42                79.05         0.665          pass              0.465             28.6                           0.252                4.84              0.565                  ok            True                  False
  CRWD           80.00               40            0.60              1.07        254.68                86.04         0.604          pass              0.280              6.4                           0.211                3.31              0.065                  ok            True                  False
   PEP           91.67               12            1.03              1.00        138.94                20.81         0.559          pass              0.489             36.3                           0.306                0.21              0.118                  ok            True                  False
  SOXL           60.71               28            5.63              1.78         44.51               284.77         0.866          pass              0.220              4.5                           0.238               28.06              3.117                  ok           False                  False
  NVDA           65.85               41            0.03              0.03        141.21               133.93         0.770          pass              0.510             77.8                           0.472                7.88              0.655                  ok           False                  False
  DRAM           66.67               36            0.62              0.18         41.88               119.20         0.716          pass              0.382             45.8                           0.309                5.41              0.613                  ok           False                  False
    MU           68.57               35            0.91              5.12        804.17               127.80         0.705          pass              0.414             58.8                           0.508               17.83              2.064                  ok           False                  False
  MPWR           70.00               30            1.70             18.29       1529.83               117.48         0.703          pass              0.269             21.9                           0.258               15.62              1.687                  ok           False                  False
  MCHP           78.57               28            1.19              0.54         64.28                86.35         0.678          pass              0.319             43.8                           0.331                5.25              0.723                  ok           False                  False
   WDC           81.40               43            0.34              0.86        364.73               109.36         0.650          pass              0.555             84.4                           0.603               21.76              2.454                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et           slot    event_type                                                                                                                                                                           detail
2026-12-21T09:50:05.567289-05:00    manage_1000          exit {"asset_type": "option", "contract_symbol": "MU270129C00800000", "fill_price": 58.8825, "pnl": -3271.25, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "MU"}
2026-12-21T03:00:06.114976-05:00   data_refresh  data_refresh                                                                                                                                                        {'saved': 91, 'empty': 2}
2026-12-19T02:55:06.459049-05:00 share_ext_0255 market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:50:06.882605-05:00 share_ext_0250 market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:45:05.958116-05:00 share_ext_0245 market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:40:01.720956-05:00 share_ext_0240 market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:35:06.859276-05:00 share_ext_0235 market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:30:06.211118-05:00 share_ext_0230 market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:25:06.464340-05:00 share_ext_0225 market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
2026-12-19T02:20:06.654049-05:00 share_ext_0220 market_closed                                                                                                                                      {"holiday_name": null, "reason": "weekend"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261221095005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261221095005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261221095005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261221095005)

</details>
