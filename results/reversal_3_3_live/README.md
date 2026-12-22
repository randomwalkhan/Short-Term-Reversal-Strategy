# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-22 09:35:05 EST`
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
   TXN     option         option TXN270219C00285000       2026-12-21                   1     12     32310.0                 28140.0        26.92          23.45      295.99        289.12     last_price_stale                        NaN                unavailable                   False         -4170.0                 -12.91          88.0               25               1.3         45.67             0.0                  85.65                 270.0           35.0               0.05                      ok
```

## Today's Closed Trades (2026-12-22)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day      trend_health_status  call_candidate  early_entry_candidate
   ADI           81.82               11            3.76              9.69        364.07                97.60         0.670          pass              0.166             14.7                           0.202                4.78              0.912                       ok            True                  False
  PANW           80.00               35            1.25              4.32        491.41                65.12         0.554          pass              0.319             32.3                           0.370                3.39              0.880                       ok            True                  False
  NXPI           84.62               13            3.84              7.32        269.21                74.39         0.553          pass              0.252             17.7                           0.333                3.08              0.699                       ok            True                  False
   CEG           84.62               39            0.89              1.75        279.98                56.87         0.528          pass              0.537             56.0                           0.637               15.87              2.013                       ok            True                  False
  ODFL           87.50               32            0.68              0.81        169.11                34.20         0.510          pass              0.398              0.0                           0.250               -3.54             -0.358                       ok            True                  False
  MCHP           76.00               25            1.42              0.64         64.65                83.54         0.635          pass              0.365             67.1                           0.750                9.23              1.124                       ok           False                  False
   TXN           76.92               13            3.31              6.94        296.06                79.98         0.593          pass              0.152             24.2                           0.431                4.69              0.813                       ok           False                  False
  CRWD           75.86               29            1.75              3.14        254.77                82.90         0.591          pass              0.235             16.4                           0.257               -2.18              0.376 downtrend_blocked_streak           False                  False
    ZS           71.43               28            2.04              4.09        284.44                92.53         0.581          pass              0.208             10.0                           0.393               -2.44              0.358 downtrend_blocked_streak           False                  False
  FTNT           85.71               42            0.43              0.58        194.88                67.53         0.580          pass              0.601             63.7                           0.533                5.27              0.988                       ok           False                  False
  UPRO           71.43               28            1.55              1.34        122.69                77.43         0.572          pass              0.244             22.4                           0.388                1.19              0.518                       ok           False                  False
  TTWO           89.74               39            0.28              0.41        209.80                56.87         0.560          pass              0.637             42.6                           0.313              -11.74             -1.517  downtrend_blocked_slope           False                  False
```

## Recent Events

```text
                    timestamp_et         slot   event_type                                                                                                                                                                                                                                                                                                                                                                                                                              detail
2026-12-22T09:35:05.321193-05:00  manage_0930 exit_skipped                                                                                                                                                                                                                  {"contract_symbol": "TXN270219C00285000", "current_ask": 0.0, "current_bid": 0.0, "current_option_price": 23.45, "current_price_source": "last_price_stale", "reason": "unreliable_option_quote", "ticker": "TXN"}
2026-12-22T09:30:05.490042-05:00  manage_0930 exit_skipped                                                                                                                                                                                                                  {"contract_symbol": "TXN270219C00285000", "current_ask": 0.0, "current_bid": 0.0, "current_option_price": 23.45, "current_price_source": "last_price_stale", "reason": "unreliable_option_quote", "ticker": "TXN"}
2026-12-22T09:25:05.206264-05:00  manage_0930 exit_skipped                                                                                                                                                                                                                  {"contract_symbol": "TXN270219C00285000", "current_ask": 0.0, "current_bid": 0.0, "current_option_price": 23.45, "current_price_source": "last_price_stale", "reason": "unreliable_option_quote", "ticker": "TXN"}
2026-12-22T09:20:04.427620-05:00  manage_0930 exit_skipped                                                                                                                                                                                                                  {"contract_symbol": "TXN270219C00285000", "current_ask": 0.0, "current_bid": 0.0, "current_option_price": 23.45, "current_price_source": "last_price_stale", "reason": "unreliable_option_quote", "ticker": "TXN"}
2026-12-22T00:00:06.890171-05:00 data_refresh data_refresh                                                                                                                                                                                                                                                                                                                                                                                                           {'saved': 91, 'empty': 2}
2026-12-21T15:10:06.430244-05:00   entry_1500 slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-21T15:05:06.221187-05:00   entry_1500 slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-21T15:00:05.774240-05:00   entry_1500 slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-21T14:55:04.282944-05:00   entry_1500 slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-21T14:50:06.302815-05:00   entry_1500        entry {"allocated_cash": 32310.0, "asset_type": "option", "contract_symbol": "TXN270219C00285000", "contracts": 12, "early_entry_score": 0.522, "entry_mode": "regular", "entry_option_price": 26.925, "execution_mode": "option", "matched_signals": 25, "option_liquidity_status": "ok", "option_open_interest": 270.0, "option_spread_pct": 4.64, "option_volume": 35.0, "success_rate": 88.0, "ticker": "TXN", "timing_score": 0.684}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261222093505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261222093505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261222093505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261222093505)

</details>
