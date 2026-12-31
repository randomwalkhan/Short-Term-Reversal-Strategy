# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-31 10:30:05 EST`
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

- Cash: `$35,520.90`
- Equity: `$70,270.90`
- Realized PnL: `$60,770.90`
- Unrealized PnL: `$-500.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode           instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
 CMCSA     option         option CMCSA270219C00027000       2026-12-30                   1    250     35250.0                 34750.0         1.41           1.39       27.34         27.16          bid_ask_mid                       1.39                bid_ask_mid                    True          -500.0                  -1.42         94.12               34              0.62         30.96           34.42                  40.28                 630.0          257.0               0.04                      ok
```

## Today's Closed Trades (2026-12-31)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  DXCM           89.74               39            0.66              0.38         81.85                68.51         0.634          pass              0.659             47.3                           0.338                4.62              0.467                  ok            True                  False
  FTNT           85.00               40            0.61              0.92        214.42                66.74         0.588          pass              0.456             21.4                           0.126               22.61              1.924                  ok            True                  False
  NXPI           91.43               35            0.79              1.47        265.67                61.18         0.585          pass              0.650             40.0                           0.416                4.57              0.077                  ok            True                  False
  MCHP           81.82               33            0.91              0.42         65.72                65.12         0.585          pass              0.346             28.6                           0.320               10.12              0.786                  ok            True                  False
   APP           92.31               26            1.71              5.91        492.61                59.28         0.575          pass              0.607             38.1                           0.472                8.59              0.759                  ok            True                  False
  PANW           82.05               39            0.55              2.02        522.05                57.18         0.551          pass              0.303              0.0                           0.150               14.23              1.175                  ok            True                  False
   TXN           91.18               34            0.81              1.63        286.38                52.57         0.548          pass              0.623             36.6                           0.311                4.21              0.049                  ok            True                  False
  CHTR          100.00               26            2.07              2.60        178.09                58.31         0.540          pass              0.609             16.1                           0.176                1.82              0.344                  ok            True                  False
 CMCSA           94.12               34            0.71              0.14         27.31                40.10         0.533          pass              0.624             11.4                           0.171                6.19              0.717                  ok            True                  False
  ORLY           88.89               18            1.17              0.73         89.47                25.25         0.533          pass              0.403             19.8                           0.303                3.26              0.496                  ok            True                  False
   AEP           83.33               18            0.74              0.65        124.58                20.78         0.532          pass              0.214              6.1                           0.143                1.97              0.235                  ok            True                  False
  PYPL          100.00               10            2.05              0.80         55.50                24.88         0.525          pass              0.461              3.0                           0.168                1.91              0.316                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               detail
2026-12-31T10:30:05.897354-05:00 early_entry_1030      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T10:25:06.436800-05:00 early_entry_1025      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T10:20:05.455002-05:00 early_entry_1020      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T10:15:06.168575-05:00 early_entry_1015      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T10:10:04.400485-05:00 early_entry_1010      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T10:05:06.255999-05:00 early_entry_1005      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T10:00:06.373812-05:00 early_entry_1000      early_entry_shadow {"contract_symbol": "CHTR270219C00180000", "current_drop_pct": 0.52, "early_entry_score": 0.866, "early_reclaim_pct": 72.2, "entry_ask": 17.8, "entry_bid": 14.2, "entry_mode": "early", "entry_option_price": 16.0, "hypothetical_budget": 17760.45, "hypothetical_contracts": 11, "matched_signals": 39, "option_liquidity_status": "low_volume,wide_spread", "option_open_interest": 218.0, "option_spread_pct": 22.5, "option_volume": 2.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.551, "shadow_only": true, "success_rate": 100.0, "ticker": "CHTR", "timing_score": 0.562, "top_candidates": [{"current_drop_pct": 0.52, "early_entry_score": 0.866, "early_reclaim_pct": 72.2, "matched_signals": 39, "recovery_stability_score": 0.551, "success_rate": 100.0, "ticker": "CHTR", "timing_score": 0.562, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-31T00:00:05.261493-05:00     data_refresh            data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            {'saved': 91, 'empty': 2}
2026-12-30T14:54:31.977543-05:00       entry_1500                   entry                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              {"allocated_cash": 35250.0, "asset_type": "option", "contract_symbol": "CMCSA270219C00027000", "contracts": 250, "early_entry_score": 0.737, "entry_mode": "regular", "entry_option_price": 1.41, "execution_mode": "option", "matched_signals": 34, "option_liquidity_status": "ok", "option_open_interest": 630.0, "option_spread_pct": 4.26, "option_volume": 257.0, "success_rate": 94.12, "ticker": "CMCSA", "timing_score": 0.55}
2026-12-30T14:54:31.977543-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           {"early_entry_score": 0.248, "option_liquidity_status": "low_open_interest,low_volume", "option_open_interest": 17.0, "option_spread_pct": 6.94, "option_volume": 2.0, "reason": "no_trade_low_option_liquidity", "ticker": "TTWO", "timing_score": 0.551}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261231103005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261231103005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261231103005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261231103005)

</details>
