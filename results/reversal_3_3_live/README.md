# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-31 15:40:04 EST`
Last processed slot: `manage_1530`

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

- Cash: `$1,080.90`
- Equity: `$70,020.90`
- Realized PnL: `$60,770.90`
- Unrealized PnL: `$-750.00`
- Open positions: `2`

## Open Positions

```text
ticker asset_type execution_mode           instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  DXCM     option         option  DXCM270219C00085000       2026-12-31                   0     82     34440.0                 34440.0         4.20           4.20       81.36         81.71          bid_ask_mid                       4.20                bid_ask_mid                    True             0.0                   0.00         88.89               36              0.79         47.99           46.70                  68.51                 328.0           31.0               0.05                      ok
 CMCSA     option         option CMCSA270219C00027000       2026-12-30                   1    250     35250.0                 34500.0         1.41           1.38       27.34         27.30          bid_ask_mid                       1.38                bid_ask_mid                    True          -750.0                  -2.13         94.12               34              0.62         30.96           31.25                  40.28                 630.0          257.0               0.04                      ok
```

## Today's Closed Trades (2026-12-31)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  NXPI           85.00               20            2.16              4.02        264.58                61.18         0.578          pass              0.318             20.2                           0.425                3.13              0.014                  ok            True                  False
  CTAS          100.00               10            1.41              2.26        227.98                22.72         0.566          pass              0.521             21.4                           0.445                3.74              0.379                  ok            True                  False
    ZS           80.00               40            0.82              1.75        303.64                70.44         0.566          pass              0.464             69.1                           0.776               15.16              1.224                  ok            True                  False
  CHTR          100.00               35            1.04              1.30        178.64                58.31         0.549          pass              0.818             65.4                           0.787                2.90              0.392                  ok            True                   True
   ADI           92.59               27            1.45              3.60        353.02                52.68         0.545          pass              0.599             31.9                           0.434                3.00             -0.036                  ok            True                  False
   ADP           88.89               18            0.82              1.84        320.72                18.84         0.543          pass              0.450             35.3                           0.577                4.59              0.549                  ok            True                  False
  ORLY           85.71               14            1.39              0.88         89.40                25.25         0.540          pass              0.313             26.7                           0.632                3.03              0.485                  ok            True                  False
   TXN           89.29               28            1.49              3.00        285.80                52.57         0.535          pass              0.522             33.5                           0.466                3.49              0.018                  ok            True                  False
   AEP           80.00               15            0.96              0.84        124.50                20.78         0.533          pass              0.164             25.9                           0.432                1.75              0.225                  ok            True                  False
  MSFT           82.76               29            1.03              3.35        460.74                37.14         0.514          pass              0.396             48.0                           0.700                8.31              0.641                  ok            True                  False
   TRI           80.77               26            0.71              0.51        101.94                32.97         0.511          pass              0.333             51.7                           0.727                2.51              0.340                  ok            True                  False
  SBUX           80.00               15            1.61              1.21        106.85                23.48         0.503          pass              0.204             40.1                           0.684                5.00              0.549                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               detail
2026-12-31T15:10:05.917920-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "already_processed"}
2026-12-31T15:05:05.424626-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "already_processed"}
2026-12-31T15:00:05.321291-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "already_processed"}
2026-12-31T14:55:04.321715-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      {"reason": "already_processed"}
2026-12-31T14:50:05.431626-05:00       entry_1500              entry                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  {"allocated_cash": 34440.0, "asset_type": "option", "contract_symbol": "DXCM270219C00085000", "contracts": 82, "early_entry_score": 0.591, "entry_mode": "regular", "entry_option_price": 4.2, "execution_mode": "option", "matched_signals": 36, "option_liquidity_status": "ok", "option_open_interest": 328.0, "option_spread_pct": 4.76, "option_volume": 31.0, "success_rate": 88.89, "ticker": "DXCM", "timing_score": 0.641}
2026-12-31T14:50:05.431626-05:00       entry_1500     timing_overlay                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-31", "training_samples": 6104, "window": 5}
2026-12-31T12:00:06.489359-05:00 early_entry_1200 early_entry_shadow {"contract_symbol": "CHTR270219C00175000", "current_drop_pct": 1.1, "early_entry_score": 0.811, "early_reclaim_pct": 63.3, "entry_ask": 18.2, "entry_bid": 15.6, "entry_mode": "early", "entry_option_price": 16.9, "hypothetical_budget": 17760.45, "hypothetical_contracts": 10, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 56.0, "option_spread_pct": 15.38, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.688, "shadow_only": true, "success_rate": 100.0, "ticker": "CHTR", "timing_score": 0.545, "top_candidates": [{"current_drop_pct": 1.1, "early_entry_score": 0.811, "early_reclaim_pct": 63.3, "matched_signals": 35, "recovery_stability_score": 0.688, "success_rate": 100.0, "ticker": "CHTR", "timing_score": 0.545, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-31T11:55:06.476569-05:00 early_entry_1155 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:50:06.738700-05:00 early_entry_1150 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-31T11:45:06.142611-05:00 early_entry_1145 early_entry_shadow {"contract_symbol": "CHTR270219C00175000", "current_drop_pct": 1.14, "early_entry_score": 0.807, "early_reclaim_pct": 62.0, "entry_ask": 18.2, "entry_bid": 15.6, "entry_mode": "early", "entry_option_price": 16.9, "hypothetical_budget": 17760.45, "hypothetical_contracts": 10, "matched_signals": 35, "option_liquidity_status": "low_open_interest,low_volume,wide_spread", "option_open_interest": 56.0, "option_spread_pct": 15.38, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.71, "shadow_only": true, "success_rate": 100.0, "ticker": "CHTR", "timing_score": 0.542, "top_candidates": [{"current_drop_pct": 1.14, "early_entry_score": 0.807, "early_reclaim_pct": 62.0, "matched_signals": 35, "recovery_stability_score": 0.71, "success_rate": 100.0, "ticker": "CHTR", "timing_score": 0.542, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261231154004)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261231154004)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261231154004)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261231154004)

</details>
