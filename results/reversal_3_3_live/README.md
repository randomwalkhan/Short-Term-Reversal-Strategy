# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-31 09:40:05 EST`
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

- Cash: `$35,520.90`
- Equity: `$72,770.90`
- Realized PnL: `$60,770.90`
- Unrealized PnL: `$2,000.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode           instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
 CMCSA     option         option CMCSA270219C00027000       2026-12-30                   1    250     35250.0                 37250.0         1.41           1.49       27.34         27.21     last_price_stale                        NaN                unavailable                   False          2000.0                   5.67         94.12               34              0.62         30.96             0.0                  40.28                 630.0          257.0               0.04                      ok
```

## Today's Closed Trades (2026-12-31)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  DXCM           88.89               36            0.81              0.47         81.81                68.51         0.640          pass              0.580             35.1                           0.726                4.46              0.460                  ok            True                  False
  MCHP           82.35               34            0.86              0.40         65.73                65.12         0.583          pass              0.353             24.0                           0.329               10.17              0.789                  ok            True                  False
  NXPI           91.67               36            0.76              1.42        265.69                61.18         0.580          pass              0.599             19.0                           0.223                4.60              0.078                  ok            True                  False
   WDC           80.49               41            0.71              1.75        352.07                72.15         0.572          pass              0.421             50.2                           0.491                0.72             -0.365                  ok            True                  False
   APP           94.12               17            2.72              9.42        491.10                59.28         0.567          pass              0.484              1.4                           0.082                7.47              0.712                  ok            True                  False
  QCOM           80.00               35            0.74              0.83        160.02                54.90         0.553          pass              0.354             44.1                           0.475                1.26             -0.198                  ok            True                  False
  TTWO           89.19               37            0.50              0.72        205.47                49.69         0.545          pass              0.535             18.6                           0.223                1.57              0.058                  ok            True                  False
 CMCSA           94.29               35            0.53              0.10         27.33                40.10         0.542          pass              0.690             29.3                           0.289                6.39              0.725                  ok            True                  False
  CHTR          100.00               35            1.22              1.53        178.55                58.31         0.542          pass              0.688             22.3                           0.256                2.71              0.384                  ok            True                  False
   TXN           91.67               36            0.72              1.46        286.46                52.57         0.541          pass              0.669             43.3                           0.424                4.30              0.053                  ok            True                  False
   ADI           95.00               40            0.62              1.55        353.90                52.68         0.523          pass              0.830             59.3                           0.593                3.86              0.002                  ok            True                  False
  ORLY           90.91               22            1.02              0.64         89.50                25.25         0.521          pass              0.444              7.1                           0.097                3.41              0.502                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                                                                                                                                                                                  detail
2026-12-31T00:00:05.261493-05:00     data_refresh            data_refresh                                                                                                                                                                                                                                                                                                                                                                                                               {'saved': 91, 'empty': 2}
2026-12-30T14:54:31.977543-05:00       entry_1500                   entry {"allocated_cash": 35250.0, "asset_type": "option", "contract_symbol": "CMCSA270219C00027000", "contracts": 250, "early_entry_score": 0.737, "entry_mode": "regular", "entry_option_price": 1.41, "execution_mode": "option", "matched_signals": 34, "option_liquidity_status": "ok", "option_open_interest": 630.0, "option_spread_pct": 4.26, "option_volume": 257.0, "success_rate": 94.12, "ticker": "CMCSA", "timing_score": 0.55}
2026-12-30T14:54:31.977543-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                              {"early_entry_score": 0.248, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 17.0, "option_spread_pct": 6.94, "option_volume": 2.0, "reason": "no_trade_low_option_liquidity", "ticker": "TTWO", "timing_score": 0.551}
2026-12-30T14:54:31.977543-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                                         {"early_entry_score": 0.376, "option_liquidity_status": "low_open_interest", "option_open_interest": 68.0, "option_spread_pct": 2.06, "option_volume": 24.0, "reason": "no_trade_low_option_liquidity", "ticker": "WDC", "timing_score": 0.582}
2026-12-30T14:54:31.977543-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                                               {"early_entry_score": 0.685, "option_liquidity_status": "low_volume", "option_open_interest": 218.0, "option_spread_pct": 12.6, "option_volume": 2.0, "reason": "no_trade_low_option_liquidity", "ticker": "CHTR", "timing_score": 0.582}
2026-12-30T14:54:31.977543-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                             {"early_entry_score": 0.561, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 37.0, "option_spread_pct": 11.32, "option_volume": 2.0, "reason": "no_trade_low_option_liquidity", "ticker": "NXPI", "timing_score": 0.587}
2026-12-30T14:54:31.977543-05:00       entry_1500          timing_overlay                                                                                                                                                                                                                                                                                                                            {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-30", "training_samples": 6097, "window": 5}
2026-12-30T13:32:30.160266-05:00      manage_1330                    exit                                                                                                                                                                                                                                                         {"asset_type": "option", "contract_symbol": "TXN270129C00290000", "fill_price": 15.21, "pnl": -3718.0, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "TXN"}
2026-12-30T12:00:06.985993-05:00 early_entry_1200      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T11:55:04.061378-05:00 early_entry_1155      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                   {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261231094005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261231094005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261231094005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261231094005)

</details>
