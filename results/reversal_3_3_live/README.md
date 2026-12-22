# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-22 09:30:05 EST`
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

- Cash: `$37,569.90`
- Equity: `$65,709.90`
- Realized PnL: `$59,879.90`
- Unrealized PnL: `$-4,170.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode         instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
   TXN     option         option TXN270219C00285000       2026-12-21                   1     12     32310.0                 28140.0        26.92          23.45      295.99        289.73     last_price_stale                        NaN                unavailable                   False         -4170.0                 -12.91          88.0               25               1.3         45.67             0.0                  85.65                 270.0           35.0               0.05                      ok
```

## Today's Closed Trades (2026-12-22)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day      trend_health_status  call_candidate  early_entry_candidate
   ADI           86.67               15            3.10              7.98        364.80                97.60         0.688          pass              0.369             29.8                           0.310                5.51              0.943                       ok            True                  False
  PANW           81.08               37            1.00              3.44        491.79                65.12         0.559          pass              0.386             40.5                           0.386                3.66              0.891                       ok            True                  False
  NXPI           84.62               13            3.80              7.25        269.25                74.39         0.555          pass              0.254             18.6                           0.236                3.12              0.701                       ok            True                  False
   CEG           84.62               39            0.84              1.65        280.02                56.87         0.531          pass              0.545             58.5                           0.599               15.93              2.015                       ok            True                  False
   WDC           82.61               23            4.17             10.69        361.87                96.48         0.512          pass              0.303             31.8                           0.725               17.64              2.348                       ok            True                  False
  FTNT           85.71               42            0.08              0.11        195.08                67.53         0.601          pass              0.692             93.0                           0.713                5.64              1.003                       ok           False                  False
   TXN           78.57               14            3.11              6.51        296.24                79.98         0.600          pass              0.173             28.8                           0.513                4.91              0.823                       ok           False                  False
    ZS           79.49               39            0.89              1.78        285.43                92.53         0.590          pass              0.429             58.7                           0.791               -1.29              0.411                       ok           False                  False
  CRWD           79.41               34            1.44              2.58        255.01                82.90         0.582          pass              0.312             31.4                           0.399               -1.86              0.390 downtrend_blocked_streak           False                  False
  UPRO           73.33               30            1.24              1.07        122.80                77.43         0.580          pass              0.305             37.8                           0.643                1.50              0.533                       ok           False                  False
  MCHP           68.42               19            3.02              1.37         64.34                83.54         0.571          pass              0.207             30.0                           0.309                7.46              1.050                       ok           False                  False
  TTWO           90.00               40            0.17              0.25        209.86                56.87         0.563          pass              0.523              0.0                           0.192              -11.64             -1.512  downtrend_blocked_slope           False                  False
```

## Recent Events

```text
                    timestamp_et         slot              event_type                                                                                                                                                                                                                                                                                                                                                                                                                              detail
2026-12-22T09:30:05.490042-05:00  manage_0930            exit_skipped                                                                                                                                                                                                                  {"contract_symbol": "TXN270219C00285000", "current_ask": 0.0, "current_bid": 0.0, "current_option_price": 23.45, "current_price_source": "last_price_stale", "reason": "unreliable_option_quote", "ticker": "TXN"}
2026-12-22T09:25:05.206264-05:00  manage_0930            exit_skipped                                                                                                                                                                                                                  {"contract_symbol": "TXN270219C00285000", "current_ask": 0.0, "current_bid": 0.0, "current_option_price": 23.45, "current_price_source": "last_price_stale", "reason": "unreliable_option_quote", "ticker": "TXN"}
2026-12-22T09:20:04.427620-05:00  manage_0930            exit_skipped                                                                                                                                                                                                                  {"contract_symbol": "TXN270219C00285000", "current_ask": 0.0, "current_bid": 0.0, "current_option_price": 23.45, "current_price_source": "last_price_stale", "reason": "unreliable_option_quote", "ticker": "TXN"}
2026-12-22T00:00:06.890171-05:00 data_refresh            data_refresh                                                                                                                                                                                                                                                                                                                                                                                                           {'saved': 91, 'empty': 2}
2026-12-21T15:10:06.430244-05:00   entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-21T15:05:06.221187-05:00   entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-21T15:00:05.774240-05:00   entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-21T14:55:04.282944-05:00   entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-21T14:50:06.302815-05:00   entry_1500                   entry {"allocated_cash": 32310.0, "asset_type": "option", "contract_symbol": "TXN270219C00285000", "contracts": 12, "early_entry_score": 0.522, "entry_mode": "regular", "entry_option_price": 26.925, "execution_mode": "option", "matched_signals": 25, "option_liquidity_status": "ok", "option_open_interest": 270.0, "option_spread_pct": 4.64, "option_volume": 35.0, "success_rate": 88.0, "ticker": "TXN", "timing_score": 0.684}
2026-12-21T14:50:06.302815-05:00   entry_1500 entry_candidate_skipped                                                                                                                                                                          {"early_entry_score": 0.823, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 18.0, "option_spread_pct": 10.71, "option_volume": 1.0, "reason": "no_trade_low_option_liquidity", "ticker": "ADI", "timing_score": 0.731}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261222093005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261222093005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261222093005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261222093005)

</details>
